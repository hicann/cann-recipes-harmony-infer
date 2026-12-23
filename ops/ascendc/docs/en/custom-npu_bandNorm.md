# Application Scenario Description

The audio field is very sensitive to accuracy. float16 cannot meet the business accuracy requirements, so the computation needs to be upgraded to float32, while the pre-made operators on the NPU compute in float16. To implement float32 audio computation on the NPU, a BandNorm solution for float32 computation on the NPU based on Ascend C is proposed. This solution has been applied and verified in the QQ vocal/accompaniment separation business to meet the accuracy requirements.

# BandNormCustom Custom Operator Sample Description

This sample invokes the basic APIs through the Ascend C programming language to implement the bandNorm operator.
Operator development is completed according to the process of project creation -> operator implementation -> compilation and deployment > operator invocation. The whole process depends on the operator project: based on the project code framework, the kernel function development and Tiling implementation of the operator are completed, the compilation and deployment of the operator are completed through the project compilation script, and then single-operator invocation or operator invocation in a third-party framework is implemented.

# Operator Description

Inputs: both x1 and x2 are FP16 Tensors of [B, H, W].
Output: magnitude is an FP16 Tensor of [B, W].
Computation process: in FP32 precision, compute the square sum of x1 and x2 followed by a square root, and then sum along the H axis.

# Operator Specification Description

Supports the input specification of 2 *121* 47
(Dimension 1 ≤ 121, dimension 2 ≤ 62; corresponding to MAX_BAND_WIDE=121 and MAX_T=62)

# Supported Product Models

This sample supports the following product models:

- Kirin 9030 processor products

# Compilation, Installation, and Execution

Refer to [Ascend C operator project compilation and deployment](../../src/README_en.md).
