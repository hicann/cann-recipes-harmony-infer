# Application Scenario Description

When deploying models with embedding on the device side (such as punctuation restoration, ASR, and so on), to compress the physical size of the model, it is often desired to embed the embedding weights into the computation graph in INT8 form. However, the `data` input of the framework Gather operator (`GatherV2D`) in the Kirin 9020 toolchain only supports fp32/fp16/int32 and **does not support uint8/int8**, so "in-graph INT8 embedding lookup + dequantization" cannot be expressed with standard operator combinations.

`GatherDequantInt8` targets this scenario. Based on Ascend C, it implements a fused operator on the NPU that performs uint8 table lookup plus per-token asymmetric dequantization, enabling the in-graph embedding to be compressed to INT8 (about 1/4 of fp32). In the end-to-end deployment of the punctuation model, it has been verified that the argmax of punctuation prediction is 100% consistent with that of fp32 embedding.

# GatherDequantInt8 Custom Operator Sample Description

This sample implements the `GatherDequantInt8` operator through the Ascend C programming language and provides an ONNX framework adaptation plugin. Through ATC/OMG, an ONNX model containing the custom node can be converted into an on-device offline model.

In the deployment scenario of self-developed INT8-quantized embedding, this sample can be used to implement "in-graph INT8 embedding lookup + dequantization", thereby embedding the embedding weights into the graph in uint8 form and compressing the model size.

Operator development is completed according to the process of project creation -> operator implementation -> compilation and deployment -> operator invocation. The whole process depends on the operator project: based on the project framework, the kernel function and Tiling implementation are completed, the compilation and deployment of the operator are completed through the compilation script, and then single-operator invocation or operator invocation in a third-party framework (ONNX) is implemented.

# Operator Description

The mathematical expression of the `GatherDequantInt8` operator is:

$$
y_{i} = (\mathrm{half}(table_{idx_i}) - zp_{idx_i}) \times scale_{idx_i}, \quad idx_i = indices_i
$$

- $table$ is the per-token asymmetric-quantized uint8 embedding table
- $indices$ are the token ids to be looked up
- $scale$ / $zp$ are the per-token scaling factor and zero point
- $y$ is the dequantized fp16 embedding

The per-token quantization relationship (consistent with `test/gen_data.py` of this sample):

$$
scale_v = \frac{\max(W_v) - \min(W_v)}{255}, \quad zp_v = \frac{-\min(W_v)}{scale_v}, \quad q_{v} = \mathrm{round}(W_v / scale_v + zp_v)
$$

When a row of the embedding is constant, that is, `max(W_v) = min(W_v)`, the scale in the above formula is zero and needs to be handled separately. This sample uses `max(abs(min(W_v)) / 255, np.finfo(np.float16).tiny)` as the scale of the row, and then computes zero_point and q according to the above formula. In this way, the scale written to the fp16 file remains non-zero, zero_point remains finite, and the golden of the constant row does not generate NaN due to `Inf * 0`.

# Operator Specification Description

| Name | Role | Data Type | Dimension | Description |
| :--- | :--- | :-------- | :-------- | :--- |
| table | Input | uint8 | [V, E] | Per-token asymmetric-quantized embedding table |
| indices | Input | int32 | [...] | Token ids, looked up by element, supporting arbitrary shapes |
| scale | Input | fp16 | [V] | Per-token scale |
| zero_point | Input | fp16 | [V] | Per-token zero_point |
| y | Output | fp16 | [..., E] | Dequantized output, shape = indices.shape ++ [E] |

# Supported Product Models

This sample supports the following product models:

- Kirin 9020 processor products

# Compilation, Installation, and Execution

Refer to [Ascend C operator project compilation and deployment](../../src/README_en.md), or the [README](../../src/gather_dequant_int8_custom/README_en.md) under this operator project.
