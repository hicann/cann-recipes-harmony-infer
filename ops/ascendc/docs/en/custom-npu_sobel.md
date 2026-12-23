# Application Scenario Description

Image CV preprocessing computation is flexible and variable, and is difficult to handle with conventional NN models. It is difficult to compute with conventional NN operators on the NPU. To solve the problem of flexible CV preprocessing computation on the NPU, in the cooperation between CANN and a partner, Ascend C was used to implement sobel computation in the CV field, effectively moving preprocessing to the NPU for computation. This solution has been verified and applied in a customer's edge detection business.

# SobelCustom Custom Operator Sample Description

This sample implements the Sobel operator through the Ascend C programming language.
Operator development is completed according to the process of project creation -> operator implementation -> compilation and deployment > operator invocation. The whole process depends on the operator project: based on the project code framework, the kernel function development and Tiling implementation of the operator are completed, the compilation and deployment of the operator are completed through the project compilation script, and then single-operator invocation or operator invocation in a third-party framework is implemented.

# Operator Description

The horizontal gradient of Sobel requires the weighted product sum over the 3×3 neighborhood:

$$
d_x[i,j] = \sum_{di=-1}^{1} \sum_{dj=-1}^{1} A[i+di,j+dj] \, C_x[di+1,dj+1]
$$

where A is the grayscale image, C_x is the 3×3 horizontal Sobel kernel stored with subscripts 0～2, and di and dj are the offsets of the neighborhood relative to the center.

# Operator Specification Description

Supports the 1*763* 1024 * 3 specification.

# Supported Product Models

This sample supports the following product models:

- Kirin X90 processor products

# Compilation, Installation, and Execution

For operator compilation and installation, refer to [Ascend C operator project compilation and deployment](../../src/README_en.md).

For end-to-end model deployment, refer to [Sobel HarmonyOS application deployment](../../../../harmony_infer/harmony_os_next/Soble/readme_cn_en.md).
