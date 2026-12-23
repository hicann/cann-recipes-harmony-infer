# Application Scenario Description

Deploying large models at the application layer faces two major bottlenecks: first, the physical size of the model is too large, affecting downloads; second, the memory of different mobile phones varies greatly and is limited overall, constraining model operation. To solve this problem, in the cooperation between CANN and Alipay xNN, a QuantMatmul solution based on AscendC that uses 2-bit quantization on the NPU is proposed. This solution has been applied and verified in Alipay on-device large models to meet the accuracy requirements.

# QuantMatMulCustom Custom Operator Sample Description

This sample implements the QuantMatMulCustom operator through the Ascend C programming language and provides corresponding end-to-end implementations for different operator invocation modes. In the scenario where you deploy self-developed (2bit/3bit/4bit) quantization algorithms (different from the quantization algorithms provided by hardware vendors) on the on-device NPU, the QuantMatMulCustom operator of this sample can be used to implement the dequantization computation and matrix multiplication computation of custom quantization.
Use a framework to invoke the QuantMatMulCustom custom operator.
Operator development is completed according to the process of project creation -> operator implementation -> compilation and deployment > operator invocation. The whole process depends on the operator project: based on the project code framework, the kernel function development and Tiling implementation of the operator are completed, the compilation and deployment of the operator are completed through the project compilation script, and then single-operator invocation or operator invocation in a third-party framework is implemented.

# Operator Description

The mathematical expression of the QuantMatMulCustom operator is:
$$
C = A * ((B  + offset) * scale)
$$
$A$ is the feature map
$B$ is the quantized weight
$offset$ is the quantization offset
$scale$ is the quantization scaling factor
$C$ is the computation output

# Operator Specification Description

The following description assumes that the matmul computation specification is $A_{(M,K)} B_{(K,N)} = C_{(M,N)}$

| Matrix | Data Type | Dimension | Size | Transpose |
| :--- | :---------------- | :-------------------------------- | :--------------- | :--- |
| A    | fp16              | M: only 1/16/32/48/64 supported; K: a multiple of 128 | Total size not exceeding 448KB  | Not supported |
| B    | int4b_t | K: a multiple of 128; N: a multiple of 128          | N/A              | Not supported |
| C    | fp16              | N/A                               | N/A              | Not supported |

# Supported Product Models

This sample supports the following product models:

- Kirin 9030 processor products

# Compilation, Installation, and Execution

Refer to [Ascend C operator project compilation and deployment](../../src/README_en.md).
