# GatherDequantInt8 Custom Operator

## Overview

`GatherDequantInt8` is a **per-row (per-token) asymmetric INT8 embedding lookup + dequantization** fused operator implemented based on Ascend C, targeting the Kirin 9020 processor.

When deploying models with embedding on the device side (such as punctuation/ASR models and so on), it is desired to embed the embedding weights into the graph in INT8 form to compress the model size. However, the `data` input of the framework Gather (`GatherV2D`) in the 9020 toolchain only supports fp32/fp16/int32 and **does not accept uint8/int8**, so "in-graph INT8 embedding lookup" cannot be expressed with standard operators. This operator directly reads the table as uint8 on the AI Core, casts it to half, and performs per-row dequantization, so that the in-graph embedding can be compressed to INT8 (about 1/4 of fp32), aligning in size with the external dequantized bin and remaining numerically consistent with the fp16 dequantization path.

Mathematical expression:

```text
y[i, :] = (half(table[indices[i], :]) - zero_point[indices[i]]) * scale[indices[i]]
```

## Operator Specification

| Name | Role | Data Type | Shape | Description |
| :--- | :--- | :------- | :---- | :--- |
| table | Input | uint8 | [V, E] | Per-token asymmetric-quantized embedding table |
| indices | Input | int32 | [...] | Token ids (looked up by element, supporting arbitrary shapes) |
| scale | Input | fp16 | [V] | Per-token scale |
| zero_point | Input | fp16 | [V] | Per-token zero_point |
| y | Output | fp16 | [..., E] | Dequantized embedding |

- V: vocabulary size; E: embedding dimension.
- Output shape = `indices.shape ++ [E]`, and the dtype is fixed to fp16.

## Supported Product Models

- Kirin 9020 processor products

> To adapt to Kirin X90 / 9030, also modify the `ASCEND_COMPUTE_UNIT` in `CMakePresets.json` and `AICore().AddConfig(...)` in `op_host/gather_dequant_int8.cpp`.

## Directory Structure

```text
gather_dequant_int8_custom
├── build_and_install.sh                                # Compilation and installation script
├── CMakeLists.txt
├── CMakePresets.json                                   # Compilation configuration (ASCEND_CANN_PACKAGE_PATH / compute unit model)
├── framework
│   ├── CMakeLists.txt
│   └── onnx_plugin
│       ├── CMakeLists.txt
│       └── gather_dequant_int8_plugin.cpp              # ONNX front-end adaptation plugin
├── op_host
│   ├── CMakeLists.txt
│   ├── gather_dequant_int8.cpp                         # Prototype registration / InferShape / InferDataType / Tiling
│   └── gather_dequant_int8_tiling.h                    # TilingData definition
├── op_kernel
│   ├── CMakeLists.txt
│   └── gather_dequant_int8.cpp                         # Kernel function implementation
└── test
    ├── create_onnx.py                                  # Generates the single-operator ONNX test model
    └── gen_data.py                                     # Generates input and golden data
```

## Operation Steps

### 1. Environment Preparation

Refer to [Environment Preparation](../../../../docs/en/quick_install.md) to set up the environment and ensure Ascend-cann-toolkit is installed. Before compiling, confirm that `ASCEND_CANN_PACKAGE_PATH` in `CMakePresets.json` points to the correct toolkit installation path (generally `${install_path}/cann`).

### 2. Compilation and Installation

```bash
chmod +x build_and_install.sh
./build_and_install.sh
```

The compilation output is a custom operator run package that is automatically installed to `packages/vendors/customize/`.

### 3. Single-Operator Testing

```bash
cd test
python3 create_onnx.py   # Generates GatherDequantInt8.onnx
python3 gen_data.py      # Generates table/indices/scale/zero_point.bin and golden output.bin
```

Then the test model can be converted with the ATC tool and the HarmonyOS maintenance and testing APIs can be invoked to complete the accuracy and performance verification of the single operator. For the detailed process, refer to [Ascend C operator project compilation and deployment](../README_en.md).
