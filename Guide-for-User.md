## Data Type Support Platform

| DataType |     Platform     |                           |           Compile option            |
| :------: | :--------------: | :-----------------------: | :---------------------------------: |
|   FP16   |    Sky Lake+     |     Need to recompile     | -DAVX512_FP32_WEIGHT_ONLY_FP16=true |
|          | Sapphire Rapids+ | &#10004; Default support  | -DAVX512_FP16_WEIGHT_ONLY_FP16=true |
|   BF16   | Sapphire Rapids+ | &#10004; Default support  | -DAVX512_BF16_WEIGHT_ONLY_BF16=true |
|   INT8   |  Cascade Lake+   |     Need to recompile     | -DAVX512_BF16_WEIGHT_ONLY_BF16=true |
|          | Sapphire Rapids+ | &#10004; Default  support | -DAVX512_FP16_WEIGHT_ONLY_INT8=true |

For mixed data types, please refer to each data type.

The compile option for the same data type is conflict.

# Step by Step Tutorial

1) Need to buy an aliyun c8i instances, like:

```
付费类型: 按量付费  
地域: 华北2(北京)
可用区: 华北2可用区1  
网络类型: 专有网络  
专有网络: [默认]vpc-2zebggnduq9w11p1tinv1
交换机: [默认]vsw-2zehknv6936um0619a8e4
实例规格: 计算型c8i / ecs.c8i.12xlarge (48vCPU 96GiB)
镜像: Ubuntu 22.04 64位(安全加固)  
系统盘: ESSD云盘 40GiB  随实例释放 PLO(单盘IOPS性能上限1万)
公网带宽: 按使用流量5Mbps  
安全组: sg-2zeh6hcxz3fdh52h93ww  
弹性网卡:eth0/[默认]vsw-2zehknv6936um0619a8e4
```

2) Download and convert LLM model, Run LLM in xFT

```bash
# Pull xFT docker image
$ docker pull cesg-prc-registry.cn-beijing.cr.aliyuncs.com/xfastertransformer/xfastertransformer:dev-ubuntu22.04
$ docker images
    REPOSITORY                                                                          TAG              IMAGE ID      CREATED       SIZE
    cesg-prc-registry.cn-beijing.cr.aliyuncs.com/xfastertransformer/xfastertransformer  dev-ubuntu22.04  de1ed7e11500  2 weeks ago   2.4 GB

# Download LLM model
$ mkdir /data
$ git clone https://gitee.com/hf-models/opt-1.3b /data/opt-1.3b-hf
$ cd /data/opt-1.3b-hf
$ apt install git-lfs
$ git lfs pull
$ git lfs install

# Download xFT
$ git clone https://github.com/intel/xFasterTransformer.git
$ cd xFasterTransformer/
$ git apply ./patch-gitee.diff
$ mv /data ./data

# Run model
$ docker run -it \
    --name xfastertransformer-dev \
    --privileged \
    --shm-size=16g \
    -v "${PWD}":/root/xfastertransformer \
    -w /root/xfastertransformer \
    -e "http_proxy=$http_proxy" \
    -e "https_proxy=$https_proxy" \
    cesg-prc-registry.cn-beijing.cr.aliyuncs.com/xfastertransformer/xfastertransformer:dev-ubuntu22.04

# Convert LLM model
$ python ./tools/opt_convert.py -i ./data/opt-1.3b-hf -o ./data/opt-1.3b-cpu 

$ mkdir build && cd build
$ cmake ..
$ make -j
$ OMP_NUM_THREADS=24 mpirun -n 1 numactl -N 0 -m 0 ./example --model ../data/opt-1.3b-cpu/ --token ../data/opt-1.3b-hf/tokenizer_config.json --dtype fp16 --loop 3 --output_len 12

[INFO] First token time: 27.455 ms
[INFO] Second token time: 14.798 ms
[INFO] Finalzie output is:
==============================================
</s> Once upon a time , there existed a little girl who liked to have adventures . Ċ She was a little girl who liked to have adventures .

```

`patch-gitee.diff`
```cmake
diff --git a/cmake/cmdline.cmake b/cmake/cmdline.cmake
index e96d77e..35addf1 100644
--- a/cmake/cmdline.cmake
+++ b/cmake/cmdline.cmake
@@ -26,7 +26,7 @@ include(ExternalProject)
 
 # cmake-format: off
 ExternalProject_Add(cmdline
-  URL               https://github.com/tanakh/cmdline/archive/refs/heads/master.zip
+  URL               https://gitee.com/qccz123456/cmdline/releases/download/master/master.zip
   URL_HASH          MD5=69f98dc95edcae8c423a62ceccf81644
   TIMEOUT           60
   SOURCE_DIR        ${CMAKE_SOURCE_DIR}/3rdparty/cmdline
diff --git a/cmake/jsoncpp.cmake b/cmake/jsoncpp.cmake
index 3334b4c..73b8283 100644
--- a/cmake/jsoncpp.cmake
+++ b/cmake/jsoncpp.cmake
@@ -26,7 +26,7 @@ include(ExternalProject)
 
 # cmake-format: off
 ExternalProject_Add(jsoncpp_lib
-  URL               https://github.com/open-source-parsers/jsoncpp/archive/refs/tags/1.8.4.tar.gz
+  URL               https://gitee.com/qccz123456/jsoncpp/releases/download/v1.8.4/1.8.4.tar.gz
   URL_HASH          MD5=fa47a3ab6b381869b6a5f20811198662
   TIMEOUT           60
   SOURCE_DIR        ./jsoncpp-prefix
diff --git a/cmake/mklml.cmake b/cmake/mklml.cmake
index 4baec46..de9e06c 100644
--- a/cmake/mklml.cmake
+++ b/cmake/mklml.cmake
@@ -26,9 +26,9 @@ include(ExternalProject)
 
 # cmake-format: off
 ExternalProject_Add(mklml
-  URL               https://github.com/oneapi-src/oneDNN/releases/download/v0.21/mklml_lnx_2019.0.5.20190502.tgz
+  URL               https://gitee.com/qccz123456/oneDNN/releases/download/v0.21/mklml_lnx_2019.0.5.20190502.tgz
   URL_HASH          MD5=dfcea335652dbf3518e1d02cab2cea97
-  TIMEOUT           60
+  TIMEOUT           160
   SOURCE_DIR        ${CMAKE_SOURCE_DIR}/3rdparty/mklml
   CONFIGURE_COMMAND ""
   BUILD_COMMAND     ""
diff --git a/cmake/oneccl.cmake b/cmake/oneccl.cmake
index 40951cf..1ced91d 100644
--- a/cmake/oneccl.cmake
+++ b/cmake/oneccl.cmake
@@ -26,7 +26,7 @@ include(ExternalProject)
 
 # cmake-format: off
 ExternalProject_Add(oneccl
-  GIT_REPOSITORY    https://github.com/oneapi-src/oneCCL.git
+  GIT_REPOSITORY    https://gitee.com/qccz123456/oneCCL.git
   GIT_TAG           2021.10
   SOURCE_DIR        ${CMAKE_SOURCE_DIR}/3rdparty/oneccl
   BINARY_DIR        ${CMAKE_SOURCE_DIR}/3rdparty/oneccl
diff --git a/cmake/onednn.cmake b/cmake/onednn.cmake
index 688b217..65c81e6 100644
--- a/cmake/onednn.cmake
+++ b/cmake/onednn.cmake
@@ -26,7 +26,7 @@ include(ExternalProject)
 
 # cmake-format: off
 ExternalProject_Add(onednn
-  GIT_REPOSITORY    https://github.com/oneapi-src/oneDNN.git
+  GIT_REPOSITORY    https://gitee.com/qccz123456/oneDNN.git
   GIT_TAG           v3.2
   SOURCE_DIR        ${CMAKE_SOURCE_DIR}/3rdparty/onednn
   BINARY_DIR        ${CMAKE_SOURCE_DIR}/3rdparty/onednn
diff --git a/cmake/sentencepiece.cmake b/cmake/sentencepiece.cmake
index 6db581d..e2ef220 100644
--- a/cmake/sentencepiece.cmake
+++ b/cmake/sentencepiece.cmake
@@ -26,7 +26,7 @@ include(ExternalProject)
 
 # cmake-format: off
 ExternalProject_Add(sentencepiece_lib
-  URL               https://github.com/google/sentencepiece/releases/download/v0.1.99/sentencepiece-0.1.99.tar.gz
+  URL               https://gitee.com/qccz123456/sentencepiece/releases/download/v0.1.99/sentencepiece-0.1.99.tar.gz
   URL_HASH          MD5=6af04027121d138eb12c458a53df937e
   TIMEOUT           60
   SOURCE_DIR        ./sentencepiece-prefix
diff --git a/cmake/xdnn.cmake b/cmake/xdnn.cmake
index 731a1c1..78c0f71 100644
--- a/cmake/xdnn.cmake
+++ b/cmake/xdnn.cmake
@@ -26,7 +26,7 @@ include(ExternalProject)
 
 # cmake-format: off
 ExternalProject_Add(xdnn_lib
-  URL               https://github.com/intel/xFasterTransformer/releases/download/IntrinsicGemm/xdnn_v1.2.1.tar.gz
+  URL               https://gitee.com/qccz123456/xFasterTransformer/releases/download/IntrinsicGemm/xdnn_v1.2.1.tar.gz
   URL_HASH          MD5=b55b5d58c92339aa088dcc6e1df6ede2
   TIMEOUT           60
   SOURCE_DIR        ${CMAKE_SOURCE_DIR}/3rdparty/xdnn
```