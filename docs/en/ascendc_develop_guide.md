# Ascend C Custom Operator Development Guide

[toc]

# Ascend C Introduction

## Overview

Ascend C is a programming language launched by CANN for the operator development scenario. It follows the C and C++ standards, matching your development habits. Through key technologies such as multi-layer API abstraction, automatic parallel computing, and twin debugging, it improves operator development efficiency and helps you complete operator development and model tuning and deployment at low cost.

![Ascend C overview diagram](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251215183850.71020205189028050355819483523473:50001231000000:2800:432F5A5CCC99834545DCA96EFDB558262A0EC3089D478D90FC6A71E3C3DA852B.png)

The prominent advantages of custom operator development with AscendC are as follows:

- Follows the C/C++ programming standards and matches your development habits

- Automatic parallel scheduling for optimal execution performance

- Structured kernel programming that simplifies operator development logic

- NPU simulation debugging that improves operator debugging efficiency

You can learn more from the [Ascend C home page](https://www.hiascend.com/zh/ascend-c).

## Usage Notes

AscendC currently supports the following product models: KirinX90/Kirin9020/Kirin9030/Kirin9050 series processors.

# Environment Preparation

Before preparing the environment, you need to understand the following basic concepts for a better understanding of subsequent operations.

- Development environment: the environment for compiling and developing code.

- Runtime environment: the Linux environment for running operators, inference programs, and so on. The runtime environment must be connected to a device with a Kirin AI processor, such as a mobile phone or tablet.

- Collocated development and runtime environment scenario: the development environment and runtime environment are on the same machine. You use a machine connected to a Kirin AI processor as the runtime environment and perform code development and compilation in that environment as well.

- Separate development and runtime environment scenario: the development environment and runtime environment are on different machines. You use a machine connected to a Kirin AI processor as the runtime environment and use another independent machine for code development and compilation as the development environment.

Before custom operator development, you need to complete the installation of the CANN software package. See [Environment Preparation](./quick_install.md).

# Quick Start

This section takes a simple operator as an example to guide you through the entire development process from operator project creation, code writing, compilation and deployment, to running and verification, giving you a macro-level understanding of operator development projects. Here, we take the implementation of an Add operator with dynamic input shapes as an example. To distinguish it from the built-in Add operator, the operator type is defined as AddCustom.

## Project Creation

Directly refer to the ops/ascendc/src/add_custom project.

```text
│──build_and_install.sh
│──CMakeLists.txt
│──CMakePresets.json
│
├─framework
│  │──CMakeLists.txt
│  │
│  └─onnx_plugin
│          │──CMakeLists.txt
│          │──add_custom_plugin.cpp
│
├─op_host
│      │──CMakeLists.txt
│      │──add_custom.cpp
│      │──add_custom_tiling.h
│
├─op_kernel
│      │──CMakeLists.txt
│      │──add_custom.cpp
│
└─test
    │──create_onnx.py
    │──gen_data.py

```

## Operator Kernel Function Implementation

Implement the kernel function of the operator in the `"AddCustom/op_kernel/add_custom.cpp"` file in the project storage directory. The complete sample code can be viewed in [add_custom.cpp](../../ops/ascendc/src/add_custom/op_kernel/add_custom.cpp). The key implementation code is introduced below.

The internal call relationships of the operator kernel function implementation code are shown in the following figure.

**Figure 1** Kernel call relationship diagram  
![Kernel call relationship diagram](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251215183857.20013491577714889222610497743724:50001231000000:2800:16CAFA7B2C254E688B316520F2E79EC6B8A2CD3E8D46CF4E3165A1A28842DDE4.png)

It can be seen that, in addition to the Init function for initialization, Process invokes the pipeline tasks (data copy-in, compute, and data copy-out). You can focus on the implementation of the three pipeline tasks.

1. **Define the kernel** and invoke the Init and Process functions of the operator class in the kernel.

    ```cpp
    extern "C" __global__ __aicore__ void add_custom(GM_ADDR x, GM_ADDR y, GM_ADDR z, GM_ADDR workspace, GM_ADDR tiling) 
    { 
        // Obtain the Tiling parameters passed from the Host side 
        GET_TILING_DATA(tiling_data, tiling); 
        // Initialize the operator class 
        KernelAdd op; 
        // Initialization function of the operator class, which completes memory initialization 
        op.Init(x, y, z, tiling_data.totalLength, tiling_data.tileNum); 
        // Complete the core logic of the operator implementation 
        op.Process(); 
    }
    ```

2. Define the KernelAdd operator class, whose specific members and member functions are implemented as follows.

    ```cpp
    #include "kernel_operator.h" 
    constexpr int32_t BUFFER_NUM = 2; 
    class KernelAdd { 
    public: 
        __aicore__ inline KernelAdd() {} 
        // Initialization function, which completes operations related to memory initialization 
        __aicore__ inline void Init(GM_ADDR x, GM_ADDR y, GM_ADDR z, uint32_t totalLength, uint32_t tileNum) 
        { 
            // Use the obtained TilingData to compute variables such as singleCoreSize (total data size computed on each core), tileNum (number of tiles on each core), and singleTileLength (size of each tile) 
            this->blockLength = totalLength / AscendC::GetBlockNum(); 
            this->tileNum = tileNum; 
            this->tileLength = this->blockLength / tileNum / BUFFER_NUM; 
            
            // Obtain the start index of the current core 
            xGm.SetGlobalBuffer((__gm__ DTYPE_X*)x + this->blockLength * AscendC::GetBlockIdx(), this->blockLength); 
            yGm.SetGlobalBuffer((__gm__ DTYPE_Y*)y + this->blockLength * AscendC::GetBlockIdx(), this->blockLength); 
            zGm.SetGlobalBuffer((__gm__ DTYPE_Z*)z + this->blockLength * AscendC::GetBlockIdx(), this->blockLength); 
            // Allocate memory for the input and output Queues through the Pipe memory management object 
            pipe.InitBuffer(inQueueX, BUFFER_NUM, this->tileLength * sizeof(DTYPE_X)); 
            pipe.InitBuffer(inQueueY, BUFFER_NUM, this->tileLength * sizeof(DTYPE_Y)); 
            pipe.InitBuffer(outQueueZ, BUFFER_NUM, this->tileLength * sizeof(DTYPE_Z)); 
        } 
        // Core processing function that implements the operator logic and invokes the private member functions CopyIn, Compute, and CopyOut to complete the three-stage pipeline of the vector operator 
        __aicore__ inline void Process() 
        { 
            int32_t loopCount = this->tileNum * BUFFER_NUM; 
            for (int32_t i = 0; i < loopCount; i++) { 
                CopyIn(i); 
                Compute(i); 
                CopyOut(i); 
            } 
        } 
    
    
    private: 
        // Copy-in function that completes the processing of the CopyIn stage and is invoked by the core Process function 
        __aicore__ inline void CopyIn(int32_t progress) 
        { 
            // Allocate input Tensors from the Queue 
            AscendC::LocalTensor<DTYPE_X> xLocal = inQueueX.AllocTensor<DTYPE_X>(); 
            AscendC::LocalTensor<DTYPE_Y> yLocal = inQueueY.AllocTensor<DTYPE_Y>(); 
            // Copy GlobalTensor data to LocalTensor 
            AscendC::DataCopy(xLocal, xGm[progress * this->tileLength], this->tileLength); 
            AscendC::DataCopy(yLocal, yGm[progress * this->tileLength], this->tileLength); 
            // Put the LocalTensor into the VECIN (the logical storage location of copy-in data in vector programming) Queue 
            inQueueX.EnQue(xLocal); 
            inQueueY.EnQue(yLocal); 
        } 
        // Compute function that completes the processing of the Compute stage and is invoked by the core Process function 
        __aicore__ inline void Compute(int32_t progress) 
        { 
            // Take the Tensors out of the Queue for subsequent computation 
            AscendC::LocalTensor<DTYPE_X> xLocal = inQueueX.DeQue<DTYPE_X>(); 
            AscendC::LocalTensor<DTYPE_Y> yLocal = inQueueY.DeQue<DTYPE_Y>(); 
            // Allocate the output Tensor from the Queue 
            AscendC::LocalTensor<DTYPE_Z> zLocal = outQueueZ.AllocTensor<DTYPE_Z>(); 
            // Invoke the Add interface for computation 
            AscendC::Add(zLocal, xLocal, yLocal, this->tileLength); 
            // Put the computed LocalTensor into the VecOut Queue 
            outQueueZ.EnQue<DTYPE_Z>(zLocal); 
            // Release the input Tensors 
            inQueueX.FreeTensor(xLocal); 
            inQueueY.FreeTensor(yLocal); 
        } 
        // Copy-out function that completes the processing of the CopyOut stage and is invoked by the core Process function 
        __aicore__ inline void CopyOut(int32_t progress) 
        { 
            // Take the output Tensor out of the VecOut Queue 
            AscendC::LocalTensor<DTYPE_Z> zLocal = outQueueZ.DeQue<DTYPE_Z>(); 
            // Copy the output Tensor to the GlobalTensor 
            AscendC::DataCopy(zGm[progress * this->tileLength], zLocal, this->tileLength); 
            // Release the LocalTensor that is no longer used 
            outQueueZ.FreeTensor(zLocal); 
        } 
    
    
    private: 
        //Pipe memory management object 
        AscendC::TPipe pipe; 
        //Input data Queue management objects with QuePosition VECIN 
        AscendC::TQue<AscendC::QuePosition::VECIN, 1> inQueueX, inQueueY;  
        //Output data Queue management object with QuePosition VECOUT 
        AscendC::TQue<AscendC::QuePosition::VECOUT, 1> outQueueZ; 
        //Objects that manage the Global Memory addresses of the input and output, where xGm and yGm are inputs and zGm is the output 
        AscendC::GlobalTensor<DTYPE_X> xGm; 
        AscendC::GlobalTensor<DTYPE_Y> yGm; 
        AscendC::GlobalTensor<DTYPE_Z> zGm; 
        // Total data size computed on each core 
        uint32_t blockLength; 
        // Number of data tiles on each core 
        uint32_t tileNum; 
        // Size of each tile 
        uint32_t tileLength; 
    };
    ```

## Host-side Operator Implementation

After the kernel function is developed and verified, the next step is the Host-side implementation, corresponding to the add_custom_tiling.h and add_custom.cpp files in the "AddCustom/op_host" directory. The key implementations of the two files are briefly introduced below. The complete sample code can be found in [add_custom_tiling.h](https://gitcode.com/HarmonyOS_Samples/cannkit_samplecode_add_custom_cpp/blob/master/FrameworkLaunch/AddCustom/op_host/add_custom_tiling.h) and [add_custom.cpp](https://gitcode.com/HarmonyOS_Samples/cannkit_samplecode_add_custom_cpp/blob/master/FrameworkLaunch/AddCustom/op_host/add_custom.cpp).

1. Modify the "add_custom_tiling.h" file and add the code in the bold part to define the Tiling parameters.

    ```cpp
    #ifndef ADD_CUSTOM_TILING_H 
    #define ADD_CUSTOM_TILING_H 
    #include "register/tilingdata_base.h" 
    namespace optiling { 
    BEGIN_TILING_DATA_DEF(AddCustomTilingData) 
    // The AddCustom operator uses two tiling parameters: totalLength and tileNum 
    TILING_DATA_FIELD_DEF(uint32_t, totalLength);     // Total amount of data to be computed 
    TILING_DATA_FIELD_DEF(uint32_t, tileNum);         // Number of data tiles on each core 
    END_TILING_DATA_DEF; 
    
    // Register the tiling data for the corresponding operator 
    REGISTER_TILING_DATA_CLASS(AddCustom, AddCustomTilingData) 
    } 
    #endif // ADD_CUSTOM_TILING_H
    ```

2. Modify the "add_custom.cpp" file to implement Tiling.
   Modify the "TilingFunc" function to obtain the Tiling context, get the input and output shape information through the context, set TilingData based on the shape information, serialize and save TilingData, and set TilingKey.

    ```cpp
    namespace optiling { 
    const uint32_t BLOCK_DIM = 1; 
    const uint32_t TILE_NUM = 8; 
    static ge::graphStatus TilingFunc(gert::TilingContext* context) 
    { 
        AddCustomTilingData tiling; 
        uint32_t totalLength = context->GetInputShape(0)->GetOriginShape().GetShapeSize(); 
        context->SetBlockDim(BLOCK_DIM); 
        tiling.set_totalLength(totalLength); 
        tiling.set_tileNum(TILE_NUM); 
        tiling.SaveToBuffer(context->GetRawTilingData()->GetData(), context->GetRawTilingData()->GetCapacity()); 
        context->GetRawTilingData()->SetDataSize(tiling.GetDataSize()); 
        size_t *currentWorkspace = context->GetWorkspaceSizes(1); 
        currentWorkspace[0] = 0; 
        return ge::GRAPH_SUCCESS; 
    } 
    } // namespace optiling
    ```

3. Implement the shape inference of the AddCustom operator in the "add_custom.cpp" file.
   The output shape of the Add operator is equal to the input shape, so directly assign the input shape to the output shape.

4. Modify the operator prototype registration in the "add_custom.cpp" file. This function is the entry function.

    ```cpp
    namespace ops { 
    class AddCustom : public OpDef { 
    public: 
        explicit AddCustom(const char* name) : OpDef(name) 
        {  
            // First input of the Add operator 
            this->Input("x") 
                .ParamType(REQUIRED)    // The input is required 
                .DataType({ ge::DT_FLOAT16, ge::DT_FLOAT, ge::DT_INT32 })   // Data types supported by the input 
                .Format({ ge::FORMAT_ND, ge::FORMAT_ND, ge::FORMAT_ND });   // Data formats supported by the input 
            // Second input of the Add operator 
            this->Input("y") 
                .ParamType(REQUIRED) 
                .DataType({ ge::DT_FLOAT16, ge::DT_FLOAT, ge::DT_INT32 }) 
                .Format({ ge::FORMAT_ND, ge::FORMAT_ND, ge::FORMAT_ND }); 
            this->Output("z") 
                .ParamType(REQUIRED) 
                .DataType({ ge::DT_FLOAT16, ge::DT_FLOAT, ge::DT_INT32 }) 
                .Format({ ge::FORMAT_ND, ge::FORMAT_ND, ge::FORMAT_ND }); 
            // Associate the InferShape function 
            this->SetInferShape(ge::InferShape); 
            // Associate the Tiling function 
            this->AICore() 
                .SetTiling(optiling::TilingFunc); 
            // Register the AI processor models supported by the operator; replace with the actually supported AI processor models, such as kirinx90 
            this->AICore().AddConfig("kirinxxx"); 
        } 
    }; 
    // End of operator registration 
    OP_ADD(AddCustom); 
    } // namespace ops
    ```

## Operator Graph-Embedding (GE Graph) Development

### Overview of Operator Graph-Embedding

Graph mode is a running mode of neural network models. In graph mode, you first construct the model computation process into a graph, and then GE delivers the graph to Kirin hardware for execution. Compared with the mode of delivering single operators one by one, in graph mode GE can accelerate model execution efficiency and reduce model memory usage through technical means such as computation graph optimization, multi-stream parallelism, memory reuse, and model sinking.

The development process of operator graph-embedding is shown in the following figure. After the operator project is created, complete the operator prototype definition, Kernel-side operator implementation, and Host-side Tiling implementation based on the project code framework, complete the operator graph-embedding development, and complete the operator compilation and deployment through the project compilation script. After that, the operator can be executed based on the graph IR, for example, invoking the custom operator through single-operator model execution or IR graph construction. This development process is based on engineering-style operator development. In addition to the operator implementation files, extra code files for operator graph-embedding must also be delivered.

![Operator graph-embedding process](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251216162819.62019094373656597380607052696226:50001231000000:2800:433BE5510DC2A8ADABC6096E85BE450A11D902F335E7B2ACAFCB6056EC2F543D.png)

### Development Process

Assume the figure below is the network model we need to use. You may want to invoke operators one by one and complete the network running by obtaining the output tensors from the input tensors. However, in graph mode, during the actual network model generation, tensor shape and datatype inference is performed first. This allows us to know the data types and shapes of all tensors before graph execution and verify their correctness in advance. It also infers the output tensor descriptions of operators in advance, including information such as tensor shape, data type, and data layout format, so that memory can be statically allocated for all tensors during the operator graph construction preparation phase, avoiding the overhead of dynamic memory allocation.

After the network model below undergoes shape and datatype inference, the inferred information in the gray-shaded box can be obtained.

**Figure 2** Shape and datatype inference diagram

![Shape and datatype inference diagram](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251216162821.86298633453980218262584402283711:50001231000000:2800:644E52123009928645EE2D191D3E6EDDA4518A4EA98C023878FA6A89030CCBBB.png)

In addition to the tiling implementation, the implementation code that must be additionally provided for operator graph-embedding is as follows:

- datatype inference: infers the output tensor datatype of the operator based on the input datatype, operator logic, operator attributes, and other information.
- shape inference: infers the output tensor shape of the operator based on the input shape, operator logic, operator attributes, and other information.
- Declaring data dependencies: some operators require the specific value of an input to perform InferShape. Such operators are called "data-dependent operators", and the corresponding inputs are called "data-dependent inputs". Such operators must declare their data-dependent inputs during registration.

The following table lists the requirements of different types of operators for the above implementation code.

**Table 1** Requirements of different types of operators for graph-embedding implementation code

| Category | Requirements for graph-embedding implementation code |
| ---- | ---- |
| The output shape can be inferred from the input shape. | - shape inference <br> - datatype inference |
| The output shape can only be inferred from the input value, that is, data-dependent operators. For example, the Reshape operator relies on the value of the shape input to infer the output shape. | - shape inference <br> - datatype inference <br> - declaring data dependencies |

In actual development, implement the inference functions through the fixed datatype and shape inference prototypes, and then associate the corresponding shape inference functions through the SetInferShape and SetInferDataType APIs. A sample is as follows.

```cpp
namespace ge { 
static graphStatus InferShape(gert::InferShapeContext *context) 
{ 
    // ... 
    return GRAPH_SUCCESS; 
} 
  
static graphStatus InferDataType(gert::InferDataTypeContext *context) 
{ 
    // ... 
    return ge::GRAPH_SUCCESS; 
} 
} // namespace ge 
  
  
namespace ops { 
class AddCustom : public OpDef { 
public: 
    AddCustom(const char* name) : OpDef(name) 
    { 
        this->Input("x") 
            .ParamType(REQUIRED) 
            .DataType({ge::DT_FLOAT16, ge::DT_FLOAT, ge::DT_INT32}) 
            .Format({ge::FORMAT_ND, ge::FORMAT_ND, ge::FORMAT_ND}); 
        this->Input("y") 
            .ParamType(REQUIRED) 
            .DataType({ge::DT_FLOAT16, ge::DT_FLOAT, ge::DT_INT32}) 
            .Format({ge::FORMAT_ND, ge::FORMAT_ND, ge::FORMAT_ND}); 
        this->Output("z") 
            .ParamType(REQUIRED) 
            .DataType({ge::DT_FLOAT16, ge::DT_FLOAT, ge::DT_INT32}) 
            .Format({ge::FORMAT_ND, ge::FORMAT_ND, ge::FORMAT_ND}); 
        // Whether registration is required depends on how the developer invokes the operator; it is required in graph mode invocation 
        this->SetInferShape(ge::InferShape); 
       this->SetInferDataType(ge::InferDataType);   
        this->AICore() 
            .SetTiling(optiling::TilingFunc); 
        // Replace with the actual Kirin AI processor model 
        this->AICore().AddConfig("kirinx90"); 
    } 
}; 
OP_ADD(AddCustom); 
} // namespace ops
```

#### datatype Inference

Taking the AddCustom operator as an example, the implementation of InferDataType is as follows. In this sample, the data type of the output tensor is the same as that of the input tensor, so you can directly assign the data type of any input tensor to the output tensor.

```cpp
namespace ge { 
static graphStatus InferDataType(gert::InferDataTypeContext* context) 
{ 
    const auto inputDataType = context->GetInputDataType(0); 
    context->SetOutputDataType(0, inputDataType); 
    return ge::GRAPH_SUCCESS; 
} 
} // namespace ge
```

The following example provides a more flexible datatype inference sample. When the input data type is DT_INT4, the output data type is DT_INT32.

```cpp
ge::graphStatus InferDataTypeForFoo(gert::InferDataTypeContext* context) { 
 
    if (context->GetInputDataType(0) == DT_INT4) { 
        context->SetOutputDataType(0, DT_INT32); 
    } 
}
```

#### shape Inference

Simple shape inference logic can be expressed using the Follow API, for example, when the output shape is the same as the input shape. A sample is as follows.

In the scenario where output "y1" follows input "x1", set the Follow mode to SHAPE. In this case, the shape of "y1" will remain the same as that of "x1".

```cpp
this->Input("x1") 
    .ParamType(REQUIRED) 
    .DataType({ge::DT_FLOAT, ge::DT_FLOAT}) 
    .Format({ge::FORMAT_ND, ge::FORMAT_ND}); 
this->Input("x2") 
    .ParamType(REQUIRED) 
    .DataType({ge::DT_FLOAT, ge::DT_FLOAT}) 
    .Format({ge::FORMAT_ND, ge::FORMAT_ND}); 
this->Output("y1") 
    .ParamType(REQUIRED) 
    .DataType({ge::DT_FLOAT, ge::DT_FLOAT}) 
    .Format({ge::FORMAT_ND, ge::FORMAT_ND}) 
    .Follow("x1", FollowType::SHAPE);
```

For cases that cannot be expressed through Follow in the prototype definition, you need to write an InferShape function. Its prototype is fixed and accepts an InferShapeContext as input. From this context, you can obtain content such as the shape pointers of inputs and outputs. The input shape is of the const type, so during InferShape, the input shape is read-only and cannot be modified. If InferShape succeeds, ge::GRAPH_SUCCESS is returned; other return values are considered inference failures. After a failed inference, the execution process ends and exits.

Taking the Reshape operator as an example, the implementation of InferShape is as follows. According to the value of the first input (shape input), the Reshape operator transforms the shape of the 0th input (x input) and outputs it to the 0th output (y output). The InferShape implementation of Reshape is:

```cpp
ge::graphStatus InferShapeForReshape(InferShapeContext *context) { 
const gert::Shape *x_shape = context->GetInputShape(0);        // Obtain the shape of the 0th input 
const gert::Tensor *shape_tensor = context->GetInputTensor(1); // Obtain the tensor of the 1st input 
gert::Shape *output_shape = context->GetOutputShape(0); 
if (x_shape == nullptr || shape_tensor == nullptr || output_shape == nullptr) { 
    // Defensive programming for scenarios that should not occur; print an error and return failure 
    return ge::GRAPH_FAILED; 
} 
 
auto reshape_size = static_cast<int32_t>(shape_tensor->GetShapeSize()); 
if (reshape_size < 1) { 
    // Defensive programming for scenarios that should not occur; print an error and return failure 
    return ge::GRAPH_FAILED; 
} 
 
// According to the prototype information, the shape input of Reshape supports INT32 and INT64. Enter the corresponding template function based on the different types to perform the actual shape transformation 
if (shape_tensor->GetDataType() == ge::DT_INT32) { 
    int32_t *reshape_data = shape_tensor->GetData<int32_t>(); 
    return ReshapeInferShapeImpl<int32_t>(reshape_data, *x_shape, *output_shape, reshape_size); 
} else { 
    int64_t *reshape_data = shape_tensor->GetData<int64_t>(); 
    return ReshapeInferShapeImpl<int64_t>(reshape_data, *x_shape, *output_shape, reshape_size); 
} 
}
```

InferShapeContext publicly inherits from ExtendedKernelContext. Therefore, the methods provided by ExtendedKernelContext, such as APIs for obtaining the operator type, name, attributes, and so on, can all be invoked on an InferShapeContext instance.

Note:

- The InferShape inference function and the Follow API for shape following cannot be mixed, that is, the case where some outputs use InferShape inference and some outputs use Follow inference is not supported. If you use both the InferShape function and the Follow API, your InferShape function prevails, and all output shapes must be inferable in the InferShape function.
- For efficiency, the framework does not initialize the output shapes when invoking the InferShape function. Therefore, in the InferShape function, outputs can be considered uninitialized. If you want to manipulate the output shapes through the Append mode during InferShape, you need to clear the DimNum of the output shape first to prevent undefined behavior.

#### Obtaining Attributes and Inputs During InferShape

During InferShape and Tiling, operator IR attribute values can be obtained through the context instance. The so-called IR attributes are the attributes defined during IR registration. Take the TransData operator as an example:

```cpp
namespace ops { 
class TransData : public OpDef { 
public: 
    explicit TransData(const char *name) : OpDef(name) 
    { 
        this->Input("src") 
             // ... 
        this->Output("dst") 
             // ... 
        this->Attr("src_format") 
            .AttrType(REQUIRED) 
            .String(); 
        this->Attr("dst_format") 
            .AttrType(REQUIRED) 
            .String(); 
        this->Attr("group") 
            .AttrType(OPTIONAL)            
           .Int(1); 
        // ... 
    } 
}; 
OP_ADD(TransData); 
} // namespace ops
```

Three attributes, src_format, dst_format, and group, are declared in its prototype definition and can be obtained as follows:

```cpp
ge::graphStatus ExampleGetTransDataAttr(TilingContext *context) { 
  // Obtain all attributes 
  const RuntimeAttrs *attrs = context->GetAttrs(); 
  ASSERT_NOT_NULL(attrs); 
   
  // Obtain attributes by index according to the order in the prototype definition; the index starts from 0 
  const char *src_format = attrs->GetAttrPointer<char>(0);  // Obtain src_format; src_format is the first attribute, so the index is 0 
  const char *dst_format = attrs->GetAttrPointer<char>(1);  // Obtain dst_format; dst_format is the second attribute, so the index is 1 
  const int64_t group = attrs->GetAttrPointer<int64_t>(2);  // Obtain group; group is the third attribute, so the index is 2 
   
  return ge::GRAPH_SUCCESS; 
}
```

#### Data Dependencies

In general, with the input shapes, operators can infer the output shapes through InferShape. However, some operators require the specific value of an input to perform InferShape. Such operators are called "data-dependent operators", and the corresponding inputs are called "data-dependent inputs". Taking the Reshape operator as an example, it adjusts the input shape according to the description of the shape input, so the Reshape operator depends on the value of the shape input. Such operators need to declare the corresponding input as a data-dependent input through the ValueDepend API during prototype definition.

```cpp
namespace ops { 
class Reshape : public OpDef { 
public: 
    explicit Reshape(const char *name) : OpDef(name) 
    { 
        // ... 
        this->Input("shape") 
             .ParamType(REQUIRED) 
             // ... 
             .ValueDepend(REQUIRED) // Declare the shape input of the Reshape operator as a data-dependent input 
        // ... 
    } 
}; 
OP_ADD(Reshape); 
} // namespace ops
```

According to the value of the first input (shape input), the Reshape operator transforms the shape of the 0th input (x input) and outputs it to the 0th output (y output). The InferShape implementation of Reshape is:

```cpp
ge::graphStatus InferShapeForReshape(InferShapeContext *context) { 
const gert::Shape *x_shape = context->GetInputShape(0);        // Obtain the shape of the 0th input 
const gert::Tensor *shape_tensor = context->GetInputTensor(1); // Obtain the tensor of the 1st input 
gert::Shape *output_shape = context->GetOutputShape(0); 
if (x_shape == nullptr || shape_tensor == nullptr || output_shape == nullptr) { 
    // Defensive programming for scenarios that should not occur; print an error and return failure 
    return ge::GRAPH_FAILED; 
} 
 
auto reshape_size = static_cast<int32_t>(shape_tensor->GetShapeSize()); 
if (reshape_size < 1) { 
    // Defensive programming for scenarios that should not occur; print an error and return failure 
    return ge::GRAPH_FAILED; 
} 
 
// According to the prototype information, the shape input of Reshape supports INT32 and INT64. Enter the corresponding template function based on the different types to perform the actual shape transformation 
if (shape_tensor->GetDataType() == ge::DT_INT32) { 
    int32_t *reshape_data = shape_tensor->GetData<int32_t>(); 
    return ReshapeInferShapeImpl<int32_t>(reshape_data, *x_shape, *output_shape, reshape_size); 
} else { 
    int64_t *reshape_data = shape_tensor->GetData<int64_t>(); 
    return ReshapeInferShapeImpl<int64_t>(reshape_data, *x_shape, *output_shape, reshape_size); 
} 
}
```

Note

- Only for inputs whose data dependency has been declared can APIs such as GetInputTensor for obtaining tensors be invoked during InferShape to obtain the corresponding tensor data. If you invoke APIs such as GetInputTensor for an input whose data dependency has not been declared, you can only obtain correct shape, format, and datatype information from the tensor, but not the real tensor data address (the obtained address is nullptr).
- When obtaining tensor_data from a tensor (`GetData<int32_t>` or `GetData<int64_t>`), the user must ensure that the obtained data type is correct; otherwise, the behavior is undefined.

## Operator Project Compilation and Deployment

Compile the AddCustom project, generate the custom operator installation package, and install it into the operator library.

1. Compile the custom operator project to build and generate the custom operator package. Run the following command in the AddCustom directory of the operator project to compile the operator project.

    ```shell
    ./build_and_install.sh
    ```

    After a successful compilation, the build_out directory contains:
    - autogen: custom operator deliverables.
    - custom_opp_${os_id}_${arch}.run: custom operator installation package. `${os_id}` is the OS ID of the machine that runs the script (obtained from the ID field of /etc/os-release, such as ubuntu and openEuler), and `${arch}` is the CPU architecture of the machine (obtained from uname -m, such as x86_64 and aarch64).

2. Install the custom operator run package.
   build_and_install.sh has completed the installation automatically. To install, reinstall, or upgrade the run package separately, run the following command:

   ```shell
   cd build_out
   chmod +x custom_opp_${os_id}_${arch}.run
   ./custom_opp_${os_id}_${arch}.run --quiet
   ```

   --quiet indicates silent installation. The installation script releases the operator implementation, operator information library, operator prototype library, aclnn APIs, and other content in the run package to the `$ASCEND_HOME_PATH/opp/vendors/${vendor_name}/` directory, where `${vendor_name}` is the vendor name configured during compilation and defaults to customize if not configured.

   Notes:
   - The run package is related to the CANN version, operating system, and CPU architecture and must be installed in the corresponding runtime environment.
   - The installation directory must have write permission. If the development and runtime environments are separated, the installation must be performed in the runtime environment.
   - To uninstall, run `./custom_opp_${os_id}_${arch}.run --uninstall`.

3. Deploy the custom operator installation package.
   During compilation, the deliverables are installed into the following directory structure.

   The deployed directory structure is as follows:

```text
├── opp    //Operator library directory
│   ├── vendors     //Directory of custom operators
│       ├── config.ini
│       └── vendor_name1   // Stores the custom operators deployed by the corresponding vendor; the name is the vendor_name configured when compiling the custom operator installation package, and the default value is customize if not configured
│           ├── framework     //Custom operator plugin library
│           ├── op_api
│           │   ├── include
│           │   │  └── aclnn_xx.h      //Operator invocation API declaration file
│           │   └── lib
│           │       └── libcust_opapi.so
│           ├── op_impl
│           │   └── ai_core
│           │       └── tbe
│           │           ├── config
│           │           ├── vendor_name1_impl    //Custom operator implementation code files
│           │           │   └── dynamic
│           │           │       ├── xx.cpp
│           │           │       └── xx.py
│           │           ├── kernel     //Custom operator binary files
│           │           │   └── ${soc_version}     //Ascend AI processor type
│           │           │   └── config
│           │           └── op_tiling
│           │               ├── lib
│           │               └── liboptiling.so 
│           └── op_proto     //Directory of the custom operator prototype library
│                ├── inc
│                │   └── op_proto.h
│                └── lib
│       ├── vendor_name2   // Stores the custom operators deployed by vendor_name2
```

# Operator Debugging and Tuning

## Operator Debugging Overview

### Tool Introduction

#### Usage Description

Introduces the debugging process and functions of the AscendC operator debugging tool and provides a command-line mode to guide you in launching Tiling, accuracy, and performance debugging of AscendC operators in different scenarios.

**Table 2** Tool Guide

| Usage Scenario | Operation Guide | Description |
| -------- | -------- | -------- |
| What is the AscendC operator debugging tool | [Tool introduction](#tool-introduction) | Describes the basic concepts, key debugging functions, debugging modes, and process of the tool, helping you understand and use the tool quickly. |
| What configurations and debugging functions are involved in operator debugging | [Data preparation and configuration description](#data-preparation-and-configuration-description) | Describes the **input/ground truth data** and **operator information json file configuration** required for operator debugging in command-line mode. |

#### Usage Constraints

Only static-shape operator debugging is supported; dynamic-shape operator debugging is not supported for now.

### Basic Concepts

**Table 3** Basic Concepts

| Concept | Description |
| -------- | -------- |
| Standard custom operator project scenario (customize) | In this scenario, you need to complete operator development and invocation according to the "project creation→operator implementation→compilation and deployment→operator invocation" process. Based on the project code framework, you complete the kernel function development and Tiling implementation of the operator and complete operator compilation and deployment through the project compilation script. Tiling development is based on the programming framework provided by CANN, making it easier to implement single-operator API invocation and graph-mode operator invocation with the framework functions later. |
| Input data and ground truth data | When using the AscendC debugging tool, operator input data and ground truth data (Golden data) must be provided.<br/>- Input data: input data of the operator with fixed shapes during running, in bin format.<br/>- Ground truth data: true value data computed from the input data, used for accuracy comparison with the output data, in bin format. |
| Operator json configuration file | Describes the inputs, outputs, and attributes of the operator and is stored in json format. The number, order, data types, and other information of parameters in the file must match the operator prototype.<br/>The tool supports operator json configuration with a fixed input/output order: the input and output parameter information is set separately in the inputs, outputs, and attrs configuration items, and cross setting of input and output parameters is not supported. |
| Tiling | Describes the input/output data splitting, block-based computation, multi-core parallel, and other strategies of operators on Kirin AI processors, mainly to meet the on-chip storage constraints and computing pipeline requirements, maximize computational parallelism and data locality (data locality or data reuse), thereby unleashing the extreme performance of the hardware. |
| CAModel | The CAModel (Cycle Accurate Model) simulator is mainly used to generate operator performance simulation pipeline data. |
| CCEC | The CCEC (Cube-based Computing Engine Compiler) tool is a compilation mode built on the Bisheng compiler by automatically concatenating compilation options. The Bisheng compiler is a compiler designed specifically for the DaVinci SOC. It supports heterogeneous programming extensions and can compile operator code you write into binary executables, dynamic libraries, and other forms. For details, refer to the *[Bisheng Compiler Usage Guide](https://www.hiascend.com/en-sg/document/detail/en/canncommercial/latest/index/index.html)*. |
| CCEprint/Intrilog | intrilog: writes the CCE instruction stream during operator running to a file. |
| In-place operator (in-place op) | Generally refers to operators that update data in place, that is, the input and output of the operator use the same address. After the computation is complete, the operator directly overwrites the original output result at the input address to reduce unnecessary memory usage. |

Input data and ground truth data can be generated through numpy. A sample is as follows.

```python
import numpy as np
def gen_data_simple(): 
    input_x = np.random.uniform(-100, 100, [8, 2048]).astype(np.float16)
    input_y = np.random.uniform(-100, 100, [8, 2048]).astype(np.float16)
    golden = (input_x + input_y).astype(np.float16)
    input_x.tofile("./input/input_x.bin")     # Random input data x generated by numpy
    input_y.tofile("./input/input_y.bin")     # Random input data y generated by numpy
    golden.tofile("./output/golden.bin")      # True value data computed from the input, that is, ground truth data
```

### Running Process

If the command-line mode is used to debug a single operator, the running process is shown in Figure 3.

**Figure 3** Command-line-based tool running process
![Command-line-based tool running process](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251215183900.85214262072511646947492832791648:50001231000000:2800:F636DDAA4EA2BED5A4C6C9FBA236953F8EAA2AF4681797F38A0113B32B51417C.png)

1. Prepare the environment: before using this tool for operator debugging, complete the basic environment setup first. For details, see [Environment Preparation](#environment-preparation).

2. Prepare the data: prepare the input data and ground truth data files in bin format. The data is a required input of the debugging tool.

3. Launch operator debugging through the command line.
    The operator debugging capabilities currently supported by the tool are as follows. Select as needed:

    - Tiling debugging: debugs the Tiling function, generates Tiling results, and verifies the function of the Tiling function.
    - Accuracy debugging: debugs the kernel function accuracy through NPU simulation, supporting functions such as automatic accuracy comparison and printf/PRINTF/DumpTensor/assert printing.
    - Performance tuning: obtains the number of execution circles of the operator through NPU simulation to evaluate operator performance.

## Data Preparation and Configuration Description

### Preparing Input Data and Ground Truth Data

Before using the AscendC debugging tool for operator debugging, you must provide the [input data and ground truth data](#preparing-input-data-and-ground-truth-data) of the operator.

- Input data: input data of the operator with fixed shapes during running, in bin format.

- Ground truth data (golden data): true value data computed from the input data, used for accuracy comparison with the output data, in bin format.

This chapter provides multiple ways to prepare data. You can choose the appropriate way based on the actual situation.

- **Method: Use a script to generate input/golden data.**
    You prepare a data generation script (usually a .py file),
    and can refer to [gen_data.py](../../ops/ascendc/AddKernelInvocation/scripts/gen_data.py).

## Accuracy Verification and Performance Collection Analysis in NPU Simulation Mode

Operator programs written based on the invocation APIs of NPU-domain operators are compiled by the Bisheng compiler to generate executable programs. Running the executable programs can complete the running verification of operators in the NPU domain. Use the operator tuning tool to run the executable files generated in NPU mode to collect the performance data of Ascend C operators executed on AI processors for fine-grained performance tuning.
Currently, the chip models supported by Kirin are KirinX90, Kirin9020, Kirin9030, and Kirin9050. The supported analysis type is the simulator, and the supported scenario is the Kernel direct invocation scenario. For details about the Kernel direct invocation scenario, refer to [Kernel Direct Invocation Description](https://www.hiascend.com/document/detail/zh/canncommercial/83RC1/opdevg/Ascendcopdevg/atlas_ascendc_10_0056.html).

### Accuracy Verification

Refer to the ops/ascendc/AddKernelInvocation/ directory of this repository for the sample.
For the compilation and execution of the project, refer to [README of the sample project](../../ops/ascendc/AddKernelInvocation/README.md)
The run script of the sample project automatically compiles the binary of the operator direct-invocation program and performs accuracy verification in combination with gen_data.py and verify_result.py in the ops/ascendc/AddKernelInvocation/scripts directory.

### Simulated Performance Pipeline Diagram

After compiling the add_sim binary in the above steps, run the following command to use the msopprof tool to generate the operator performance pipeline diagram in simulation mode.

```shell
msopprof simulator --soc-version=KirinX90 --output=XXX ./add_sim
```

Optional parameter description of msopprof simulator

|Field name|Field description |Required   |
|------|------|------|
|--application|It is recommended to run `msopprof simulator --soc-version=Kirinxxyy [msopprof simulator parameters] ./app` for collection, where app is the executable file specified by the user. If no path is specified for app, the current path is used by default.|Yes; one of --application and --export|
|--export|(Not recommended) Specifies the folder containing the single-operator simulation performance results, directly parses the simulation results, and generates the instruction pipeline diagram of the single operator on a single core or multiple cores. It cannot coexist with ./app; ./app is recommended.|Yes; one of --application and --export|
|--soc-version|KirinX90, Kirin9020, Kirin9030, Kirin9050|Yes|
|--output|The output directory of the performance analysis results. The write permission of this directory and its parent directories must not be granted to other users|No; if not specified, output to the current working directory|
|--launch-count|Sets the maximum number of operators that can be collected. The default value is 1, and the value range is an integer from 1 to 100.|Users need not pay attention; not applicable|
|--aic-metrics|Enables operator performance metric collection.|Users need not pay attention; not applicable|
|--core-id|When operators are evenly distributed, the --core-id parameter can be used to specify the IDs of some logical cores to parse the simulation data of some cores.|Users need not pay attention; not applicable|
|--timeout|For operators with a large amount of data and repeated computation, running such operators completely will take a long time, and partial pipeline diagrams can provide the necessary information. The --timeout parameter can be set to shorten the operator running time and obtain the necessary pipeline information|Users need not pay attention; not applicable|
|--mstx|Determines whether the operator tuning tool enables the mstx API used in user code programs.|Users need not pay attention; not applicable|
|--mstx-include|Supports enabling the user-specified mstx API in the msopprof tool.|Users need not pay attention; not applicable|
|--dump|Controls whether the simulator dump file is generated.<br>Options include on and off. By default, it is set to off, that is, the simulator dump file is not generated.|Users need not pay attention; not applicable|
|-h, --help|Help information|No|

**Note 1**: If you want to use the --export option, delete the cleanup step in the last line of ops/ascendc/AddKernelInvocation/run_sim.sh and use the generated ./sim_log folder.

After the msopprof command is executed, there will be a log of **Profiling results saved in XXXX**. Switch to the prompted directory, where **simulator/trace.json** is the instruction pipeline diagram.

Enter chrome://tracing in the Chrome browser and drag the generated trace.json file to the page to open it. The page will present the trace diagram. Use the keyboard shortcuts (w: zoom in, s: zoom out, a: move left, d: move right) to view the fields as follows:

|Field name|Field description|
|------|------|
|SCALAR|Scalar computing unit|
|VECTOR|Vector computing unit|
|CUBE|Matrix multiplication computing unit|
|MTE1|Data movement pipeline, with data movement directions: L1 ->{L0A/L0B, UBUF}|
|MTE2|Data movement pipeline, with data movement directions: {GM} ->{L1, L0A/B, UBUF}|
|MTE3|Data movement pipeline, with data movement directions: UBUF -> {GM, L1}|
|FIXP|Data movement pipeline, with data movement directions: FIXPIPE L0C -> OUT/L1|
|FLOWCTRL|Control flow instructions|
|CACHEMISS|icache miss|
|PUSHQ|Instructions related to the vector computing unit|
|RVECEX|Instructions related to the vector computing unit|
|RVECLD|Instructions related to the vector computing unit|
|RVECST|Instructions related to the vector computing unit|

# Compatibility Guide

Compatibility is the key to ensuring that you can migrate operators efficiently. To ensure that the semantics and functions of Ascend C operators remain consistent during migration between different AI processors, you need to adapt and optimize the code based on the architecture of the target platform. If you want to run Ascend C operator programs developed on other platforms on a new platform, they need to recompile and run them on the new platform. Refer to the [Migration Guide](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/cannkit-ascend-kirin-compatibility) to learn how to migrate operators developed on the Ascend platform to the Kirin platform.

Notes

- To ensure compatibility, you are advised to avoid using the following APIs or programming methods during development; otherwise, you must ensure compatibility yourself.
    - Non-public Ascend C APIs and structures, such as APIs and structures under the impl directory;
    - Hard-coding of chip specifications; for example:

      ```cpp
      uint32_t MAX_UB_SIZE = 256 * 1024;
      // Recommended way to obtain: ascendcPlatform.GetCoreMemSize(platform_ascendc::CoreMemType::UB, MAX_UB_SIZE);
      // ...
      ```

    - Compiler BuiltIn APIs; for example:

      ```cpp
      copy_gm_to_ubuf(input_1_local_ub, input_1, 0, 1, 8, 0, 0);
      ```

    - TilingKey programming.

- You are advised to use the following APIs or programming methods.
    - Compatible APIs;
    - If domain-specific extension features are involved, use the [NPU_ARCH compilation macro](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/cannkit-ascend910b-kirinx90) for isolation on the Device side and [SocVersion](https://gitcode.com/cann/asc-devkit/blob/master/docs/zh/api/Utils-API/platform_info/PlatformAscendC/GetSocVersion.md) for isolation on the Host side;
    - Use [Tiling template programming](https://www.hiascend.com/document/detail/zh/canncommercial/83RC1/opdevg/Ascendcopdevg/atlas_ascendc_10_00025.html).

# Appendix: Ascend C API List

For details, see the [*Ascend C API List*](https://gitcode.com/cann/asc-devkit/blob/master/docs/en/api/README.md).
