# Application Scenario Description

In the inference of the Kugou Music audio super-resolution model, LogAddExp is used to perform element-wise computation on two tensors. To avoid numerical overflow when directly computing `log(exp(A) + exp(B))`, this sample implements a numerically stable FP16 LogAddExp operator based on Ascend C. This solution has been applied and verified in the Kugou Music audio super-resolution business to meet the accuracy requirements.

# LogAddExp Custom Operator Sample Description

This sample provides the Host-side operator registration, Shape/DType inference and Tiling implementation, AI Core Kernel, ONNX framework adaptation plugin, and concise test scripts for LogAddExp. It can be used for the conversion of ONNX models containing the custom LogAddExp node and for HarmonyOS on-device deployment.

# Operator Description

The mathematical expression of LogAddExp is:

```text
LogAddExp(A, B) = log(exp(A) + exp(B))
                = max(A, B) + log(1 + exp(-abs(A - B)))
```

The second form avoids overflow when directly computing the exponential. This operator is an element-wise operation and supports broadcasting aligned from the trailing dimension.

# Operator Specification Description

| Name | Role | Data Type | Shape | Description |
| :--- | :--- | :--- | :--- | :--- |
| A | Input | fp16 | rank 0～4 | Non-empty Tensor |
| B | Input | fp16 | rank 0～4 | Non-empty Tensor; its shape satisfies the broadcast rules with A |
| C | Output | fp16 | Broadcast result of A and B | `LogAddExp(A, B)` |

- `shape=[]` indicates a scalar containing one element.
- Empty Tensors containing a zero dimension, unknown dimensions, or inputs with rank greater than 4 are not supported.
- Special value handling is controlled by the
  `LOGADDEXP_STRICT_SPECIAL` macro at the top of `op_kernel/log_add_exp.cpp`. The default value is `0`, in which case the inputs must be finite values;
  setting it to `1` enables NaN propagation and positive/negative Inf correction, with special value classification semantics consistent with
  PyTorch/NumPy LogAddExp, but it reduces operator performance. You can choose based on the model situation.

# Supported Product Models

- Kirin 9020 processor products

# Compilation, Installation, and Execution

Refer to [LogAddExp operator project description](../../src/log_add_exp_custom/README_en.md).
