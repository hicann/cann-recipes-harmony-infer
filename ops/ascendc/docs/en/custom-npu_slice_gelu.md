# Application Scenario Description

To make full use of NPU computing power and improve running performance, a common method is to fuse some small operators into a large operator. In the cooperation between CANN and Wukong Image, the slice-gelu-mul operator that repeatedly appears in the unet model was selected for fusion, effectively improving the running efficiency of the model. This solution has been verified and applied in the local AI flash-rendering function of Wukong Image.

# SliceGeluMul Custom Operator Sample Description

This sample invokes the FasterGelu high-level API through the Ascend C programming language to implement the slice-gelu-mul fused operator.
Operator development is completed according to the process of project creation -> operator implementation -> compilation and deployment > operator invocation. The whole process depends on the operator project: based on the project code framework, the kernel function development and Tiling implementation of the operator are completed, the compilation and deployment of the operator are completed through the project compilation script, and then single-operator invocation or operator invocation in a third-party framework is implemented.

# Operator Description

The fused operator of this sample is `SliceGeluMul`. For the input `x`, it is equally split into the first half `x_left` and the second half `x_right` along the last dimension. FasterGelu is computed on the second half and then multiplied element-wise with the first half:

```text
x_left = x[..., :H]
x_right = x[..., H:2*H]
y = x_left * FasterGelu(x_right)
```

The input shape is `[B, S, 2*H]` and the output shape is `[B, S, H]`. The mathematical expression of the FasterGelu part is:
$FasterGelu(xi) = xi/(1+exp(-1.702*|xi|))*exp(0.851*(xi-|xi|))$
where $xi$ is the element of the input.

# Operator Specification Description

The input specifications and corresponding output shapes are as follows:

| Input Shape | Output Shape |
| --- | --- |
| `[1, 576, 10240]` | `[1, 576, 5120]` |
| `[1, 2304, 5120]` | `[1, 2304, 2560]` |

# Supported Product Models

This sample supports the following product models:

- Kirin X90 processor products

# Compilation, Installation, and Execution

Refer to [Ascend C operator project compilation and deployment](../../src/README_en.md).
