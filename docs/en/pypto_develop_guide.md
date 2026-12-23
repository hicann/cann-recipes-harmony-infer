# PyPTO Custom Operator Development Guide

## 1. Environment Preparation

### 1.1 Installing the CANN Package

CANN (Compute Architecture for Neural Networks) is the Ascend AI computing engine. It provides the toolchain and runtime support required for operator development.

- **Package download link**: [cann package link](https://ascend.devcloud.huaweicloud.com/artifactory/cann-run-mirror/software/master/) (select the latest version)

Install the cann-toolkit package:

```bash
# Install the Toolkit package
./Ascend-cann-toolkit_9.3.0~weekly.20261014.01_linux-x86_64.run  --full --install-path=${install_path}
```

### 1.2 Installing the 910b Ops Package

**Mandatory.** Otherwise, the ATC tool reports `E10501: Data op IR not registered` (missing built-in operator IR).

```bash
# Install the 910b ops package (the version must match the toolkit; also select the latest version)
./Ascend-cann-910b-ops_9.3.0~weekly.20261014.01_linux-x86_64.run --install-path=${install_path}
```

### 1.3 Installing PyPTO and Loading the Environment

Install a version matching the CANN environment according to the [PyPTO official installation documentation](https://gitcode.com/cann/pypto/blob/master/docs/zh/install/build_and_install.md). Before exporting and building, load the CANN environment according to the actual installation directory:

```bash
export CANN_INSTALL_PATH=/xxx/Ascend  # Replace with the actual installation path
source "${CANN_INSTALL_PATH}/cann/set_env.sh"
```

## 2. Registering and Installing a PyPTO Custom Operator

The source code of the following example is located in `examples/03_advanced/exported_custom_op_litenpu/onnx/add` of the PyPTO repository. First clone PyPTO and enter the sample directory:

```bash
git clone https://gitcode.com/cann/pypto.git
cd pypto/examples/03_advanced/exported_custom_op_litenpu
```

### 2.1 kernel.py

The pypto kernel function:

```python
import pypto


# the pypto compute a kernel author writes; JIT-built at deploy, run by the backend.
@pypto.frontend.jit(runtime_options={"run_mode": pypto.RunMode.SIM})
def add_kernel(
    input0: pypto.Tensor([...]),
    input1: pypto.Tensor([...]),
    output: pypto.Tensor([...]),
):
    pypto.set_vec_tile_shapes(1, 4, 1, 64)
    output.move(input0 + input1)
```

### 2.2 export_demo.py

Modify the original torch-based Python script, replace the ordinary operators with the pypto custom operator, and export the ONNX file.

**Define the pypto custom operator function:**

```python
import argparse
import os
import pathlib as _pl
import sys as _sys
import tempfile

import torch

import pypto

# The exported_custom_op_litenpu helper library lives under the repo-root tools/ directory.
_sys.path.insert(0, str(_pl.Path(__file__).resolve().parents[5] / "tools"))  # <repo root>/tools
from exported_custom_op_litenpu.export.onnx_export import onnx_export_session, resolve_pypto_export_opset
from model import SHAPE, CustomModel


# trace the model and run torch.onnx.export inside the session.
def export_demo(model, path: str):
    pypto.set_codegen_options(support_dynamic_aligned=True)
    input_data0 = torch.rand(SHAPE, dtype=torch.float16)
    input_data1 = torch.rand(SHAPE, dtype=torch.float16)

    out_dir = os.path.dirname(path)
    if out_dir:
        os.makedirs(out_dir, exist_ok=True)
    # base ai.onnx opset to export with
    opset = resolve_pypto_export_opset(model=model, example_inputs=(input_data0, input_data1))
    # register the custom ops (safe to call more than once), then
    # validate/save the model on exit.
    with onnx_export_session(path):
        torch.onnx.export(
            model, (input_data0, input_data1), path,
            input_names=["x0", "x1"], output_names=["y"],
            opset_version=opset, do_constant_folding=False, dynamo=False, report=True,
        )


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("path", type=str, nargs="?", help="onnx model path (default: a temp dir)")
    args = parser.parse_args()
    # Optional so the repo examples sweep can run this bare (a fresh temp dir when omitted).
    path = args.path or os.path.join(tempfile.mkdtemp(prefix="pypto_add_"), "add.onnx")
    export_demo(CustomModel(), path=path)
```

### 2.3 build_so_and_setup.py

For the code, see the [link](https://gitcode.com/cann/pypto/blob/master/tools/exported_custom_op_litenpu/deploy/build_so_and_setup.py).

## 3. ATC Conversion

After registering and installing the pypto custom operator, you can use the [ATC](atc_tools_guide.md) tool to compile the ONNX model into an omc file (the offline model format of the Kirin platform) for on-device verification.

```bash
export CANN_INSTALL_PATH=/xxx/Ascend   # Installation path of the CANN package
source ${CANN_INSTALL_PATH}/cann/set_env.sh

# Export ONNX (run in the pypto/examples/03_advanced/exported_custom_op_litenpu directory)
python3 onnx/add/export_demo.py tmp/model.onnx

# Construct the custom operator project
python3 ../../../tools/exported_custom_op_litenpu/deploy/build_so_and_setup.py tmp/model.onnx

export ASCEND_CUSTOM_OPP_PATH=/xxx/tmp/build_op_kernel_lib/build

# Convert ONNX to omc
atc --model=tmp/model.onnx \
    --framework=5 \
    --output=tmp/model_pto \
    --soc_version=KirinX90 > atc.log 2>&1
```

> Note: No suffix needs to be added to `--output`; the tool automatically generates `model_pto.omc`.
