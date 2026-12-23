# Application Scenario Description

The Zhipu GLM on-device model is based on CANN and has completed adaptation to Ascend and Kirin. Zhipu develops Ascend C custom operators in the cloud-side Ascend environment, completes model fine-tuning and quantization, and uses the CANN toolchain to implement "one-step direct conversion" of the model. The operator code is directly reused and efficiently deployed to on-device devices based on Kirin chips, supporting rapid implementation in PC scenarios. This innovative model greatly reduces the workload of end-cloud model and operator adaptation, and also verifies the openness and R&D efficiency of the CANN system. The rmsNorm operator of this solution has been verified and applied in this scenario.

# RmsNormCustom Custom Operator Sample Description

This sample invokes the RmsNorm high-level API through the Ascend C programming language to implement the RmsNorm fused operator.
Operator development is completed according to the process of project creation -> operator implementation -> compilation and deployment > operator invocation. The whole process depends on the operator project: based on the project code framework, the kernel function development and Tiling implementation of the operator are completed, the compilation and deployment of the operator are completed through the project compilation script, and then single-operator invocation or operator invocation in a third-party framework is implemented.

# Operator Description

Implements RmsNorm normalization on input data with a shape of [B, S, H]. The computation formula is as follows:
![RmsNorm formula](../figures/rmsNorm公式.png)
where γ is the scaling factor and ε is the weight coefficient for preventing division by zero.

# Operator Specification Description

Supports an input shape of 1*64* 2048 and γ of 2048.

# Supported Product Models

This sample supports the following product models:

- Kirin X90 processor products

# Compilation, Installation, and Execution

Refer to [Ascend C operator project compilation and deployment](../../src/README_en.md).
