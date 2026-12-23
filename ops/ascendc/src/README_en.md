# Operator Project Compilation and Installation Guide

Before starting this project, refer to [Environment Preparation](../../../docs/en/quick_install.md) to set up the environment and ensure the development kit Ascend-cann-toolkit is installed.
> **Note**: Before compiling, confirm that the `ASCEND_CANN_PACKAGE_PATH` field in the `CMakePresets.json` of each operator directory is set to the correct toolkit installation path, which is generally `${install_path}/cann`.
>
# Compilation and Installation

Switch to the corresponding operator project directory and run the following command to compile and install the corresponding operator:

```bash
 # Add execute permission to the script
 chmod +x build_and_install.sh
 # Run the compilation and installation
 ./build_and_install.sh
```

# Operator Debugging

- Refer to the [AddKernelInvocation](../AddKernelInvocation/README_en.md) sample, copy the kernel implementation and related header file references into add_custom.cpp, and run NPU simulation debugging.

- You can also run create_onnx.py and gen_data.py in the test directory of the corresponding operator to generate the corresponding onnx single-operator test model, input, and golden data, then convert the test model through the [ATC tool](../../../docs/en/atc_tools_guide.md) and call the HarmonyOS maintenance and testing APIs to complete the performance and accuracy verification of the single operator. For the detailed process, refer to [Debugging and Tuning](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/cannkit-debugging-and-optimization).
