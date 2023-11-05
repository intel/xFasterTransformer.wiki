# User Guide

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