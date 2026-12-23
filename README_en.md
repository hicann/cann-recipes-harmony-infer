# cann-recipes-harmony-infer

English | [简体中文](README.md)

## 🔥Latest News

- [2025/12] The cann-recipes-harmony-infer project went live. It contains practices of Ascend C custom operators in Alipay on-device large models, QQ Music vocal and accompaniment separation, Zhipu GLM-Edge-1.5b-Chat, and Wukong image on-device flash rendering.

## 🚀Overview

cann-recipes-harmony-infer is a technical practice library for HarmonyOS development. Based on the CANN platform, it provides typical business practice cases, including Ascend C custom operator development practices, to help you efficiently achieve end-cloud collaborative migration, experience reuse, and on-device inference deployment.

## ✨Sample List

| Practice | Description |
| -------- | ----------- |
| [QuantMatmul](ops/ascendc/docs/en/custom-npu_quantMatmul.md) in Alipay on-device large models | An Ascend C QuantMatmul custom quantization operator, deployed with high performance on the Kirin9030 device. |
| [BandNorm](ops/ascendc/docs/en/custom-npu_bandNorm.md) in QQ Music vocal and accompaniment separation | High-performance inference deployment of BandNorm and other operators of the QQ Music vocal/accompaniment separation model on HarmonyOS devices. |
| [RmsNorm](ops/ascendc/docs/en/custom-npu_rmsNorm.md) in the Zhipu GLM-Edge-1.5b-Chat large model | An Ascend C RmsNorm operator, deployed with high performance on the KirinX90 device. |
| [SliceGelu](ops/ascendc/docs/en/custom-npu_slice_gelu.md) in the Wukong image SDXL large model | An Ascend C SliceGelu fused operator, deployed with high performance on the KirinX90 device. |
| [SobelCustom](ops/ascendc/docs/en/custom-npu_sobel.md) in edge detection CV processing | An Ascend C Sobel custom operator, deployed with high performance on the KirinX90 device. |
| [GatherDequantInt8](ops/ascendc/docs/en/custom-npu_gatherDequantInt8.md) in on-device ASR/punctuation models | An Ascend C GatherDequantInt8 custom operator, deployed on the Kirin9020 device with high performance using INT8 in-graph embedding lookup plus dequantization. |
| [LogAddExp](ops/ascendc/docs/en/custom-npu_logAddExp.md) in Kugou Music audio super-resolution | An Ascend C FP16 LogAddExp custom operator supporting broadcast, deployed and inferred on the Kirin 9020 device. |

## 📖Directory Structure

```text
├── docs                                        # Documentation directory
├── harmony_infer                               # Execution on HarmonyOS devices
|  ├── harmony_os_next                          # HarmonyOS NEXT application project
|  ├── README.md
├── ops                                         # Operator directory
|  ├── ascendc
|  |  ├── AddKernelInvocation                   # Operator kernel execution sample
|  |  ├── docs                                  # Custom operator documentation directory
|  |  |   ├── zh                                # Chinese documentation
|  |  |   │   ├── custom-xxx.md                 # Documentation of the xxx custom operator
|  |  |   ├── en                                # English documentation
|  |  |   │   ├── custom-xxx.md                 # Documentation of the xxx custom operator (English)
|  |  |   ├── ...
|  |  ├── src                                   # Custom operator implementation directory
|  |  |   ├── xxx_custom                        # Implementation of the xxx custom operator
|  |  |   ├── ...
└── CONTRIBUTION.md                             # Contribution guide of this repository
└── README.md                                   # Public README of this repository
└── ...
```

## 📝Related Information

- [Contribution Guide](./CONTRIBUTION_en.md)
- [License](./LICENSE)

    For models involved in the cann-recipes-harmony-infer repository, the License under the model directory prevails if one exists. If no License exists under the model directory, the Apache 2.0 license applies, and the corresponding license text is available in [LICENSE](./LICENSE).

- [Disclaimer](./DISCLAIMER_en.md)
