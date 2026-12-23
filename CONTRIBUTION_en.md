# Contribution Guide

This project welcomes you to try it out and participate in contributions. Before contributing to the community, refer to [cann-community](https://gitcode.com/cann/community) to learn about the code of conduct, sign the CLA agreement, and become familiar with the contribution process of the source repository.

When preparing local code and submitting a PR, please pay attention to the following:

1. **PR description**: When submitting a PR, please carefully fill in the business background, purpose, solution, and other information according to the template.
2. **Discussion of major changes**: If the change involves new features, new APIs, new configuration parameters, or modifying code flows, be sure to discuss the solution through an Issue first to avoid your code being rejected. If you are not sure whether your change can be classified as a "simple bug fix", you can also submit an Issue for solution discussion.

Contribution scenarios mainly include: reporting bugs, suggesting features, improving documentation, fixing issues, and adding samples.

## Process for Adding Samples

Thank you for participating in sample construction! To ensure smooth contributions, it is recommended to follow the **"RFC discussion -> code development -> submit PR"** process:

### 1. Submit an RFC and Reach a Consensus on the Solution

Before formal development, it is recommended to submit an Issue for an RFC (request for comments), including:

- **Background and motivation**: What scenario requirement is addressed and what reference value is provided.
- **Core design**: Technical approach and key modules (model selection, process architecture, and so on).
- **Expected goals**: Core functions, accuracy metrics, or performance.
- **Schedule**: Expected completion time.

### 2. Development Specifications (Key Points)

Before coding, be sure to follow the following directory structure and code style requirements.

#### 2.1 Sample Directory Structure Specification

Operator sample code is **organized by operator** (for example, `slice_gelu_custom`). When uploading code, upload the entire operator project to the src directory. Do not upload `build_out`.

**Directory structure example:**

```text

├── docs
├── ops
│   ├── ascendc
│   │   ├── AddKernelInvocation
│   │   ├── docs
│   │   │   ├── zh
│   │   │   │   ├── custom-npu_slice_gelu.md                     # Documentation of the slice_gelu operator
│   │   │   ├── en
│   │   │   │   ├── custom-npu_slice_gelu.md                     # English documentation of the slice_gelu operator
│   │   ├── src
│   │   │   ├── slice_gelu_custom                                # Source project directory of the operator
│   │   │   │   ├── cmake
│   │   │   │   ├── framework
│   │   │   │   │   ├── onnx_plugin
│   │   │   │   ├── op_host
│   │   │   │   ├── op_kernel
│   │   │   │   ├── test
│   │   │   │   ├── build_and_install.sh
│   │   │   │   ├── CMakeLists.txt
│   │   │   │   ├── CMakePresets.json
│   │   │   ├── README.md                                       # Operator compile-and-run documentation
```

### 3. Submit a PR and Finalize the Deliverables

After the solution reaches consensus and code development is complete, submit a PR and associate it with the RFC Issue. The PR must include:

- **Sample code**: complying with the above directory specification and passing pipeline code check.
- **Optimization documentation**: describing the key points of functional adaptation and performance optimization (reason, method, benefit).
- **README documentation**:
  - **Summary**: core content (model, device, accuracy/performance data).
  - **Steps**: detailed reproduction flow (from environment preparation to execution).

## Contribution Notes

To avoid setbacks during merge, please check the following details:

- **No binary files**: Except for necessary documentation images, the codebase must not contain binary files.
- **Public code verification**: If the change involves public code, ensure it passes CI verification.
- **License compliance**: Check whether the License used is compliant (Apache 2.0 or MIT is recommended) and correctly mark the copyright.

---

If you have any questions, you are welcome to discuss them in the community. Thank you again for your support!
