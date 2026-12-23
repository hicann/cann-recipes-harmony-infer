# LogAddExp Custom Operator

## Overview

`LogAddExp` is an FP16 element-wise operator implemented based on Ascend C, targeting the Kirin 9020 processor. The operator supports broadcasting according to PyTorch/NumPy rules and uses a numerically stable formula:

```text
LogAddExp(A, B) = max(A, B) + log(1 + exp(-abs(A - B)))
```

This sample is derived from the Kugou Music audio super-resolution business practice.

## Operator Specification

| Name | Role | Data Type | Shape | Description |
| :--- | :--- | :--- | :--- | :--- |
| A | Input | fp16 | rank 0～4 | Non-empty Tensor |
| B | Input | fp16 | rank 0～4 | Non-empty Tensor; its shape satisfies the broadcast rules with A |
| C | Output | fp16 | Broadcast result of A and B | `LogAddExp(A, B)` |

- Broadcasting is aligned starting from the trailing dimension, and each aligned dimension must be equal or one of them must be `1`.
- `shape=[]` indicates a scalar containing one element; empty Tensors containing a zero dimension are not supported.
- NaN propagation and the `+Inf`/`-Inf` LogAddExp semantics can optionally be supported, controlled by the
  `LOGADDEXP_STRICT_SPECIAL` macro at the top of `op_kernel/log_add_exp.cpp`.
  The default value is `0`, in which case the inputs must be finite values; setting it to `1` enables special value correction, with
  special value classification semantics consistent with PyTorch/NumPy LogAddExp, but it reduces operator performance. You can choose based on the model situation.
- Inputs A and B must both be fp16.

## Supported Product Models

- Kirin 9020 processor products

## Directory Structure

```text
log_add_exp_custom
├── build_and_install.sh
├── CMakeLists.txt
├── CMakePresets.json
├── framework
│   ├── CMakeLists.txt
│   └── onnx_plugin
│       ├── CMakeLists.txt
│       └── log_add_exp_plugin.cpp
├── op_host
│   ├── CMakeLists.txt
│   ├── log_add_exp.cpp
│   ├── log_add_exp_broadcast.h
│   └── log_add_exp_tiling.h
├── op_kernel
│   ├── CMakeLists.txt
│   └── log_add_exp.cpp
└── test
    ├── create_onnx.py
    ├── gen_data.py
    └── test_broadcast_utils.cpp
```

## Operation Steps

### 1. Environment Preparation

Refer to [Environment Preparation](../../../../docs/en/quick_install.md) to set up the environment and ensure Ascend-cann-toolkit is installed. Before compiling, confirm that `ASCEND_CANN_PACKAGE_PATH` in `CMakePresets.json` points to the correct toolkit installation path.

### 2. Compilation and Installation

```bash
chmod +x build_and_install.sh
./build_and_install.sh
```

### 3. Generating the Single-Operator Model and Test Data

```bash
cd test
python3 create_onnx.py
python3 gen_data.py --strict-special 0
```

The value of `--strict-special` should be consistent with the value of the `LOGADDEXP_STRICT_SPECIAL` macro in the Kernel:
when the value is `0`, finite random inputs are generated; when the value is `1`, special value inputs including positive/negative Inf and
positive/negative qNaN/sNaN are generated. The strict-mode test data can be generated with the following command:

```bash
python3 gen_data.py --strict-special 1
```

The script generates two input files and `golden.bin`, and `create_onnx.py` generates
`LogAddExp.onnx`. The generated artifacts are for local verification only and should not be committed to the code repository.

Then the test model can be converted with the ATC tool and the HarmonyOS maintenance and testing APIs can be invoked to complete accuracy verification. For the detailed process, refer to [Operator Project Compilation and Installation Guide](../README_en.md).

### 4. Broadcast Metadata Unit Test

This test does not depend on CANN and can be executed in an environment supporting C++11:

```bash
c++ -std=c++11 -Wall -Wextra -Werror \
  test/test_broadcast_utils.cpp \
  -o /tmp/test_broadcast_utils
/tmp/test_broadcast_utils
```
