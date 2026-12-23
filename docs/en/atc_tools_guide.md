# ATC Model Conversion Guide

ATC is a model conversion tool in the CANN ecosystem under the heterogeneous computing architecture. It converts network models from open-source frameworks and single-operator description files (JSON format) defined by Ascend IR into offline model formats supported by Ascend and Kirin AI processors.

## Environment Preparation

1. Refer to [Environment Preparation](./quick_install.md) to set up the environment and ensure the development kit Ascend-cann-toolkit is installed. In this scenario, the ATC tool is installed in the `${install_path}/cann/bin` directory; replace `${install_path}` with the CANN software installation directory. For root installation, the installation directory is `/usr/local/Ascend`.

2. After installing the CANN software, when compiling and running as the CANN running user, log in as the CANN running user and execute the following environment variables:

```bash
# Default path installation, taking the root user as an example (for non-root users, replace /usr/local with ${HOME})
source /usr/local/Ascend/cann-${cann_version}/set_env.sh
# Specified path installation
# source ${install_path}/cann-${cann_version}/set_env.sh
```

## Model Conversion

**Constraints and Limitations**

- When converting a network model from an open-source framework, `--model` and `--framework` are required parameters; when converting a single-operator description file, use `--singleop` instead of `--model` and `--framework`.
- `--output` and `--soc_version` are required parameters in all scenarios. Other parameters can be configured as needed. For details, see the [Appendix](#appendix).
- `--soc_version` must match the chip model of the target device; otherwise, the generated offline model cannot be loaded on the target device.
- No file suffix needs to be added to `--output`; the ATC tool automatically generates the corresponding offline model file.

The following commands take KirinX90 as an example. If the target device uses another chip, replace the value of `--soc_version` with the corresponding model, for example `Kirin9030`.

### Converting an ONNX Network Model to an Offline Model

```bash
atc --model="$HOME/module/resnet50_official.onnx" --framework=5 --output=$HOME/module/out/onnx_resnet50 --soc_version=KirinX90
```

   - --model: the path of the ResNet50 ONNX model file. Replace `resnet50_official.onnx` in the example with the actual file name.
   - --framework: the original framework type. 5 indicates ONNX.
   - --output: the path of the generated offline model.
   - --soc_version: the model of the Kirin AI processor, such as KirinX90 and Kirin9030.

### Converting a Model File in *.air Format to an Offline Model

```bash
atc --model=$HOME/module/ResNet50.air --framework=1 --output=$HOME/module/out/ResNet50_air --soc_version=KirinX90
```

   - --model: the path of the *.air model file.
   - --framework: the original framework type. 1 indicates a *.air model file.
   - --output: the path of the generated offline model.
   - --soc_version: the model of the Kirin AI processor, such as KirinX90 and Kirin9030.

### Converting a Single-Operator Description File to an Offline Model

A single-operator description file is a definition file of a single operator based on Ascend IR. It contains information such as the operator inputs, outputs, and attributes. After converting the file into an offline model suitable for Ascend and Kirin AI processors, you can verify the function of the single operator. For detailed configuration, refer to [Single-operator Description File Configuration](https://www.hiascend.com/document/detail/zh/canncommercial/83RC1/devaids/atctool/atlasatc_16_0034.html).

```bash
atc --singleop=$HOME/singleop/add.json --output=$HOME/singleop/out/op_model --soc_version=KirinX90
```

   - --singleop: specifies the add.json single-operator description file.
   - --output: the directory where the converted offline model is stored.
   - --soc_version: the model of the Kirin AI processor, such as KirinX90 and Kirin9030.

## Appendix

| ATC Parameter | Description | Required | Default Value |
| ------------- | ----------- | -------- | ------------- |
| `--help` or `--h` | Displays help information. | No | Not applicable |
| `--model` | The path and file name of the original model file. | Yes | Not applicable |
| `--framework` | The original framework type. | Yes | Not applicable |
| `--input_format` | The format of the input data. | No | NCHW by default for Caffe, MindSpore, and ONNX; NHWC by default for TensorFlow |
| `--input_shape` | The shape of the model input data. | No | Not applicable |
| `--singleop` | A single-operator definition file used to convert a single-operator JSON file into an offline model suitable for Ascend AI processors. | No | Not applicable |
| `--output` | ● For a network model from an open-source framework, the path and file name of the converted offline model.<br>● For a single-operator description file, the path of the converted single-operator model. | Yes | Not applicable |
| `--output_type` | Specifies the output data type of the network or the output type of a specific output node. | No | Not applicable |
| `--soc_version` | Specifies the chip version during model conversion. | Yes | Not applicable |
| `--core_type` | Sets the Core type used by the network model. If the network model contains Cube operators, only AiCore can be used. | No | AiCore |
| `--out_nodes` | Specifies the output nodes. | No | Not applicable |
| `--external_weight` | When generating an om offline model, specifies whether to save the weights of Const/Constant nodes in the original network to separate files and convert the node type to FileConstant. | No | 0 |
| `--precision_mode` | Sets the precision mode of the network model. | No | force_fp16 |
| `--precision_mode_v2` | Sets the precision mode of the network model. It cannot be used together with `--precision_mode`; `--precision_mode_v2` is recommended. | No | fp16 |
| `--log` | Sets the log level displayed during ATC model conversion. | No | null |
