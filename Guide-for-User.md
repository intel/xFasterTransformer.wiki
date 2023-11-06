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
$ OMP_NUM_THREADS=24 mpirun -n 1 numactl -N 0 -m 0 ./example --model ../data/opt-1.3b-cpu/ --token ../data/opt-1.3b-hf/tokenizer_config.json --dtype fp16 --loop 3
```