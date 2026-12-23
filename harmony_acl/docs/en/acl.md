# Basic API Design

## 1. Initialization/De-initialization

| Function Prototype | aclError aclInit(const char *configPath) |
|---------| ------------------------------------------|
| Function Description | Initialization API that obtains configuration information |
| Input Description | configPath: the path of the configuration file (only empty is supported on the device side) |
| Output Description | NA |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | When developing with the Ascendcl APIs, you must call the aclInit API first |
| Notes | On the device side, configPath only supports empty. A process can call it only once |

| Function Prototype | aclError aclFinalize() |
|---------| ------------------------------------------|
| Function Description | De-initialization API that releases resources |
| Input Description | NA |
| Output Description | NA |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | Before the application exits, ensure that AscendCL has been de-initialized |
| Notes | NA |

## 2. Model Compilation (Model Saving, Optional; Model Deletion)

| Function Prototype | graphStatus aclgrphBuildModelFromFile(const char *graph_file, const std::map<AscendString, AscendString> &build_options, aclmdlModel** model) |
|---------| ------------------------------------------|
| Function Description | Compiles the model file and obtains the pointer of the compiled object |
| Input Description | const char_t *graph_file: the model file; const std::map<AscendString, AscendString> &build_options: compilation parameters |
| Output Description | aclmdlModel **model: the compiled object |
| Return Value Description | graphStatus. Returns GRAPH_SUCCESS on success; returns GRAPH_FAILED on failure |
| Usage Notes | The obtained compiled object can be used directly during loading |
| Notes | The input parameter is an om model |

| Function Prototype | graphStatus aclgrphBuildModelFromData(const void *graph_data, size_t graph_size, const std::map<AscendString, AscendString> &build_options, aclmdlModel **model) |
|---------| ------------------------------------------|
| Function Description | Compiles the model buffer and obtains the pointer of the compiled object |
| Input Description | const char_t *graph_data: the model buffer; const std::map<AscendString, AscendString> &build_options: compilation parameters |
| Output Description | aclmdlModel **model: the compiled object |
| Return Value Description | graphStatus. Returns GRAPH_SUCCESS on success; returns GRAPH_FAILED on failure |
| Usage Notes | The obtained compiled object can be used directly during loading |
| Notes | The input parameter is an om model |

| Function Prototype | graphStatus aclgrphSaveModel(const char_t *output_file, const aclmdlModel* model) |
|---------| ------------------------------------------|
| Function Description | Saves the compiled model |
| Input Description | const char_t *output_file: the model file to save; aclmdlModel*model: the compiled object |
| Output Description | NA |
| Return Value Description | graphStatus. Returns GRAPH_SUCCESS on success; returns GRAPH_FAILED on failure |
| Usage Notes | Saves the obtained compiled object to the model file |
| Notes | NA |

| Function Prototype | graphStatus aclgrphSaveModelToBuffer(ModelBufferData &model_buffer, const aclmdlModel *model) |
|---------| ------------------------------------------|
| Function Description | Saves the compiled model |
| Input Description | ModelBufferData &model_buffer: the memory block provided by the external user; aclmdlModel *model: the compiled object |
| Output Description | NA |
| Return Value Description | graphStatus. Returns GRAPH_SUCCESS on success; returns GRAPH_FAILED on failure |
| Usage Notes | Saves the obtained compiled object to the model buffer |
| Notes | NA |

Parameters supported by build options

| Parameter | Value |
|---------| -------------|
| INPUT_SHAPE | Static shape. Example: {ge::ir_option::INPUT_SHAPE, "input_0_0:16,32,208,208;input_1_0:16,64,208,208"}. Dynamic shapes are not supported for now |
| PRECISION_MODE_V2 | Precision mode. Example: PRECISION_MODE_V2 {ge::ir_option::PRECISION_MODE_V2, "fp16"}. On the device side, only fp16 (default value) and origin are supported |
| EXEC_DISABLE_REUSED_MEMORY | Memory reuse mode. Example: EXEC_DISABLE_REUSED_MEMORY {ge::ir_option::EXEC_DISABLE_REUSED_MEMORY, "0" } |

## 3. Model Loading

| Function Prototype | aclError aclmdlLoadFromModel(const aclmdlModel *model, const aclmdlConfigHandle*handle, uint32_t *modelId) |
|---------| ------------------------------------------|
| Function Description | Model loading |
| Input Description | const aclmdlModel *model: the compiled object; const aclmdlConfigHandle*handle: configuration parameters |
| Output Description | unint32_t *modelld: model ID |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | Loads the compiled model directly without serialization |
| Notes | NA |

| Function Prototype | aclError aclmdlLoadFromFile(const char *modelPath, uint32_t*modelId) |
|---------| ------------------------------------------|
| Function Description | Model loading |
| Input Description | const char *modelPath: the model path |
| Output Description | unint32_t *modelld: model ID |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | Loads the model from a file |
| Notes | NA |

| Function Prototype | aclError aclmdlLoadFromMem(const void *model, size_t modelSize, uint32_t*modelId) |
|---------| ------------------------------------------|
| Function Description | Model loading |
| Input Description | const void *model: the memory address of the model data; size_t modelSize: the memory size of the model data |
| Output Description | unint32_t *modelld: model ID |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | Loads the compiled model directly without serialization |
| Notes | NA |

| Function Prototype | aclError aclmdlLoadWithConfig(const aclmdlConfigHandle *handle, uint32_t*modelId)) |
|---------| ------------------------------------------|
| Function Description | Model loading |
| Input Description | const aclmdlConfigHandle *handle: configuration parameters |
| Output Description | unint32_t *modelld: model ID |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | Performs loading according to the configuration information |
| Notes | NA |

## 4. Dynamic Configuration

| Function Prototype | aclmdlConfigHandle *aclmdlCreateConfigHandle()  |
|---------| ------------------------------------------|
| Function Description | Creates configuration information |
| Input Description | NA |
| Output Description | NA |
| Return Value Description | aclmdlConfigHandle *handle: configuration parameters |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetConfigOpt(aclmdlConfigHandle *handle, aclmdlConfigAttr attr, const void*attrValue, size_t valueSize)  |
|---------| ------------------------------------------|
| Function Description | Dynamically sets configuration information |
| Input Description | const aclmdlConfigHandle *handle: configuration parameters; aclmdlConfigAttr attr: the attribute to set; const void*attrValue: the pointer to the attribute; size_t valueSize: the data length of the value part |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | Adds the configuration information to the object |
| Notes | NA |

| Function Prototype | void aclmdlSetConfigs (uint32_t modelld, const aclmdlConfigHandle *handle)   |
|---------| ------------------------------------------|
| Function Description | Dynamically sets configuration information |
| Input Description | uint32_t *modelld: model ID; const aclmdlConfigHandle*handle: configuration parameters |
| Output Description | NA  |
| Return Value Description | NA   |
| Usage Notes | Specifies the configuration information used by the model |
| Notes | NA |

On the device side, only the following configurations are supported for aclmdlConfigHandle:

| Parameter | Value |
|---------| ------------------------------------------|
| ACL_MDL_PRIORITY_INT32  | The execution priority of the model. The smaller the number, the higher the priority. Value range: [0,7]. Optional. Default value: 0 |
| ACL_MDL_LOAD_TYPE_SIZET | The model loading mode. On the device side, ACL_MDL_LOAD_FROM_FILE (load from a file) and ACL_MDL_LOAD_FROM_MEM (load from memory) are supported |
| ACL_MDL_PATH_PTR | The pointer to the path of the offline model file. If you choose to load the model from a file, this option is mandatory |
| ACL_MDL_MEM_ADDR_PTR | The start address of the model in memory. If you choose to load the model from memory, this option is mandatory |
| ACL_MDL_MEM_SIZET | The size of the model in memory. If you choose to load the model from memory, this option is mandatory and is used together with the ACL_MDL_MEM_ADDR_PTR option |

## 5. Input/Output Memory Allocation and Construction

| Function Prototype | aclmdlDesc* aclmdlCreateDesc()  |
|---------| ------------------------------------------|
| Function Description | Creates data of the aclmdlDesc type, which represents model description information |
| Input Description | NA  |
| Output Description | NA  |
| Return Value Description | Returns a pointer of the aclmdlDesc type |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlGetDesc(aclmdlDesc *modelDesc, uint32_t modelId)   |
|---------| ------------------------------------------|
| Function Description | Obtains data of the aclmdlDesc type, which represents model description information |
| Input Description | Pointer of the aclmdlDesc type |
| Output Description | uint32_t *modelld: model ID |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | size_t aclmdlGetNumlnputs(aclmdlDesc *modelDesc)   |
|---------| ------------------------------------------|
| Function Description | Obtains the number of inputs according to the description information |
| Input Description | Pointer of the aclmdlDesc type |
| Output Description | NA  |
| Return Value Description | The number of inputs of the model |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | size_t aclmdlGetNumOutputs(aclmdlDesc *modelDesc)   |
|---------| ------------------------------------------|
| Function Description | Obtains the number of outputs according to the description information |
| Input Description | Pointer of the aclmdlDesc type |
| Output Description | NA  |
| Return Value Description | The number of outputs of the model |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | size_t aclmdlGetlnputSizeBylndex(aclmdlDesc *modelDesc, size_t index)    |
|---------| ------------------------------------------|
| Function Description | Obtains the size of the specified input according to the model description information |
| Input Description | aclmdlDesc *modelDesc: pointer of the aclmdlDesc type; size_t index: specifies the index of the input whose size is to be obtained, starting from 0 |
| Output Description | NA  |
| Return Value Description | Returns the size of the input |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | size_t aclmdlGetOutputSizeBylndex(aclmdlDesc *modelDesc, size_t index)    |
|---------| ------------------------------------------|
| Function Description | Obtains the size of the specified output according to the model description information |
| Input Description | aclmdlDesc *modelDesc: pointer of the aclmdlDesc type; size_t index: specifies the index of the output whose size is to be obtained, starting from 0 |
| Output Description | NA  |
| Return Value Description | Returns the size of the output |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclrtMemset(void *devPtr, size_t maxCount, int32_t value, size_t count)    |
|---------| ------------------------------------------|
| Function Description | Initializes memory by setting the content in memory to the specified value |
| Input Description | void *devPtr: the target memory address; size_t maxCount: the maximum number of bytes to set; int32_t value: the value to set; size_t count: the actual number of bytes to set |
| Output Description |  NA |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclrtfree(void *devPtr)  |
|---------| ------------------------------------------|
| Function Description | Releases memory on the Device |
| Input Description | void *devPtr: the pointer of the memory to be released |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclDataBuffer*aclCreateDataBuffer(void*data, size_t size)  |
|---------| ------------------------------------------|
| Function Description | Creates data of the aclDataBuffer type, which is used to describe memory information such as the memory address and size |
| Input Description | void *data: the pointer of the memory address storing data. The memory needs to be allocated by calling aclrtMalloc. On the device side, data being empty is not supported. size_t size: the memory size, in bytes |
| Output Description | NA  |
| Return Value Description | Returns a pointer of the aclDataBuffer type |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclDestroyDataBuffer(const aclDataBuffer* dataBuffer) |
|---------| ------------------------------------------|
| Function Description | Destroys data of the aclDataBuffer type created through the aclCreateDataBuffer API |
| Input Description | const aclDataBuffer *dataBuffer: the pointer of the aclDataBuffer type to be destroyed |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclmdlDataset *aclmdlCreateDataset()   |
|---------| ------------------------------------------|
| Function Description | Creates data of the aclmdlDataset type |
| Input Description | NA |
| Output Description | NA  |
| Return Value Description | Returns a pointer of the aclmdlDataset type |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlDestroyDataset(const aclmdlDataset *dataset)   |
|---------| ------------------------------------------|
| Function Description | Destroys data of the aclmdlDataset type created through the aclmdlCreateDataset API |
| Input Description | const aclmdlDataset *dataset: the pointer of the aclmdlDataset type to be destroyed |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlAddDatasetBuffer(aclmdlDataset *dataset, aclDataBuffer*dataBuffer)   |
|---------| ------------------------------------------|
| Function Description | Adds an aclDataBuffer to aclmdlDataset |
| Input Description | aclmdlDataset *dataset: the dataset container to which the buffer is added; aclDataBuffer*dataBuffer: the address pointer of the dataBuffer to be added |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

## 6. Synchronous Inference and Model Unloading

| Function Prototype | aclError aclmdlExecute(uint32_t modelId, const aclmdlDataset *input, aclmdlDataset*output)  |
|---------| ------------------------------------------|
| Function Description | Synchronous inference |
| Input Description | uint32_t modelld: model ID; const aclmdlDataset *input: pointer of the input data for model inference; aclmdlDataset*output: pointer of the output data for model inference |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetInputDynamicDims(uint32_t modelId, aclmdlDataset *dataset, size_t index, const aclmdlIODims*dims)   |
|---------| ------------------------------------------|
| Function Description | Dynamically modifies the input data during inference |
| Input Description | uint32_t modelld: model ID; aclmdlDataset *dataset: pointer of the input data; size_t index: the input index that identifies the dynamic dimension; const aclmdlIODims*dims: pointer of all dimension information on a specific gear |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

## 7. AIPP Image Preprocessing

For the detailed parameter specifications, refer to <https://developer.huawei.com/consumer/en/doc/hiai-Guides/aipp-parameters-0000001053445646>

| Function Prototype | aclmdlAIPP* aclmdlCreateAIPP(uint64_t batchSize)  |
|---------| ------------------------------------------|
| Function Description | Creates aipp parameters |
| Input Description | batchSize: the number of aipp batches |
| Output Description | NA  |
| Return Value Description | Returns the parameter address on success; returns a null pointer on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlDestroyAIPP(const aclmdlAIPP *aippParmsSet)   |
|---------| ------------------------------------------|
| Function Description | Destroys aipp parameters |
| Input Description | aippParmsSet: the address of the aipp parameters to be destroyed |
| Output Description | NA  |
| Return Value Description | Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlGetAippDataSize(uint64_t batchSize, size_t *size)   |
|---------| ------------------------------------------|
| Function Description | Obtains the size of the aipp parameter space |
| Input Description | batchSize: the batch size input; size: the aipp parameter data size corresponding to this batch size |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPInputFormat(aclmdlAIPP *aippParmsSet, aclAippInputFormat inputFormat)   |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of the input image format |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; inputFormat: the input image format |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPSrcImageSize(aclmdlAIPP *aippParmsSet, int32_t srcimageSizeW, int32_t srcimageSizeH)   |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of the input source image size |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; srcimageSizeW: the image width; srcimageSizeH: the image height |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPCscParams(aclmdlAIPP *aippParmsSet, int8_t cscSwitch, int16_t cscMatrixROCO, int16_t cscMatrixROC1, int16_t cscMatrixR0C2, int16_t cscMatrixR1CO, int16_t cscMatrixR1C1, int16_t cscMatrixR1C2, int16_t cscMatrixR2C0, int16_t cscMatrixR2C1, int16_t cscMatrixR2C2, uint8_t cscOutputBiasRO, uint8_t cscOutputBiasR1, uint8_t cscOutputBiasR2, uint8_t cscinputBiasRO, uint8_t cscInputBiasR1, uint8_t cscInputBiasR2)   |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of color space conversion |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; cscSwitch: the conversion switch; parameters such as cscMatrix refer to the link above |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPRbuvSwapSwitch(aclmdlAIPP *aippParmsSet, int8_t rbuvSwapSwitch)   |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of the RB/UV channel swap |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; rbuvSwapSwitch: the conversion switch |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPAxSwapSwitch(aclmdlAIPP *aippParmsSet, int8_t axSwapSwitch)   |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of the AX channel swap |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; axSwapSwitch: the conversion switch |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPScfParams(aclmdlAIPP *aippParmsSet, int8_t scfSwitch, int32_t scfInputSizeW, int32_t scfInputSizeH, int32_t scfOutputSizeW, int32_t scfOutputSizeH, uint64_t batchIndex)   |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of image scaling |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; scfSwitch: the function switch; batchIndex: the aipp output index; other parameters refer to the link |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPCropParams(aclmdlAIPP *aippParmsSet, int8_t cropSwitch, int32_t cropStartPosW, int32_t cropStartPosH, int32_t cropSizeW, int32_t cropSizeH, uint64_t batchIndex)   |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of image cropping |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; cropSwitch: the function switch; batchIndex: the aipp output index; other parameters refer to the link |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPPaddingParams(aclmdlAIPP *aippParmsSet, int8_t paddingSwitch, int32_t paddingSizeTop, int32_t paddingSizeBottom, int32_t paddingSizeLeft, int32_t paddingSizeRight, uint64_t batchIndex)  |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of image padding |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; paddingSwitch: the function switch; batchIndex: the aipp output index; other parameters refer to the link |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPDtcPixelMean(aclmdlAIPP *aippParmsSet, int16_t dtcPixelMeanChn0, int16_t dtcPixelMeanChn1, int16_t dtcPixelMeanChn2, int16_t dtcPixelMeanChn3, uint64_t batchIndex)  |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of image data type conversion |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; batchIndex: the aipp output index; other parameters refer to the link |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPDtcPixelMin(aclmdlAIPP *aippParmsSet, float dtcPixelMinChn0, float dtcPixelMinChn1, float dtcPixelMinChn2, float dtcPixelMinChn3, uint64_t batchIndex)  |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of image data type conversion |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; batchIndex: the aipp output index; other parameters refer to the link |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPPixelVarReci(aclmdlAIPP *aippParmsSet, float dtcPixelVarReciChn0, float dtcPixelVarReciChn1, float dtcPixelVarReciChn2, float dtcPixelVarReciChn3, uint64_t batchIndex)  |
|---------| ------------------------------------------|
| Function Description | Sets the aipp parameter of image data type conversion |
| Input Description | aippParmsSet: the address of the aipp parameters to be set; batchIndex: the aipp output index; other parameters refer to the link |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

| Function Prototype | aclError aclmdlSetAIPPByInputIndex(uint32_t modelId, aclmdlDataset *dataset, size_t index, const aclmdlAIPP*aippParmSet)  |
|---------| ------------------------------------------|
| Function Description | Sets aipp parameters to the specified model input |
| Input Description | modelId: the specified model; index: the input index; aippParmsSet: the address of the aipp parameters to be set |
| Output Description | NA  |
| Return Value Description | aclError. Returns ACL_SUCCESS on success; returns ACL_ERROR_INVALID_PARAM on failure |
| Usage Notes | NA |
| Notes | NA |

## Code Invocation Example

```C++
#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <cstdint>
#include <thread>
#include <chrono>
#include <unistd.h>
#include <algorithm>
#include <cstdlib>

#include "neural_network_runtime/neural_network_runtime_type.h"
#include "acl_manager.h"
#include "utils/ir_option.h"
#include "graph/ascend_string.h"

struct AscendclParam {
    aclmdlDataset* inputDataSet_ {nullptr};
    aclmdlDataset* outputDataSet_ {nullptr};
    std::vector<std::string> inputDataFile_ {};
    std::vector<std::string> outputDataFile_ {};
    uint32_t modelId_ = 0;
    std::string modelPath_ = "";
};

FILE* OpenFile(const std::string& path)
{
    char pathTemp[PATH_MAX] = {0x00};
    if (realpath(path.c_str(), pathTemp) == nullptr) {
        printf("OpenFile error: realpath return nullptr path=%s.\n", path.c_str());
        return nullptr;
    }
    return fopen(pathTemp, "r+");
}

uint32_t GetFileLength(FILE* fp)
{
    if (fseek(fp, 0, SEEK_END) != 0) {
        printf("fseek SEEK_END error.\n");
        return 0;
    }

    long fileLength = ftell(fp);
    if (fileLength > UINT32_MAX || fileLength < 0) {
        printf("file length error.\n");
        return 0;
    }

    if (fseek(fp, 0, SEEK_SET)) {
        printf("fseek SEEK_SET error.\n");
        return 0;
    }

    return static_cast<uint32_t>(fileLength);
}

bool ReadFile(const std::string& path, void** buffer, size_t* size)
{
    FILE* fp = OpenFile(path);
    if (fp == nullptr) {
        printf("OpenFile failed\n");
        return false;
    }

    uint32_t fileLength = GetFileLength(fp);
    if (fileLength == 0) {
        printf("fileLength is 0\n");
        (void) fclose(fp);
        return false;
    }

    void* data = malloc(fileLength);
    if (data == nullptr) {
        printf("CreateFromPath ERROR: malloc fail!\n");
        (void) fclose(fp);
        return false;
    }

    *size = static_cast<size_t>(fread(data, 1, fileLength, fp));
    if (*size != fileLength) {
        printf("CreateFromPath ERROR: size(%zu) != fileLength(%u)\n", *size, fileLength);
        free(data);
        data = nullptr;
        (void) fclose(fp);
        return false;
    }

    *buffer = data;
    (void) fclose(fp);
    return true;
}

bool WriteFile(const std::string& path, const void* buffer, size_t size)
{
    std::ofstream ofs(path, std::ios::binary);
    if(!ofs) {
        printf("open file failed\n");
        return false;
    }

    ofs.write(reinterpret_cast<char*>(buffer), size);
    ofs.close();
    return true;
}

int main()
{
    AscendclParam ascendclParm;
    ascendclParm.modelPath_ = "./UdunA5.om";
    ascendclParm.inputDataFile_ = {"UdunA5_input.bin"};
    ascendclParm.outputDataFile_ = {"UdunA5_gold.bin"};
    ascendclParm.inputDataSet_ = aclmdlCreateDataset();
    ascendclParm.outputDataSet_ = aclmdlCreateDataset();
    ascendclParm.modelId_ = 0;
    std::string configPath = "";
    auto ret = aclInit(configPath.c_str());
    if (ret != ACL_SUCCESS) {
        printf("init failed.\n");
        return;
    }
    printf("aclInit success.\n");
    for(size_t i = 0; i < ascendclParm.inputDataFile_.size(); i++) {
        void* data = nullptr;
        size_t inputDataSize = 0;
        if (!ReadFile(ascendclParm.inputDataFile_[i].c_str(), &data, &inputDataSize)) {
            return;
        }
        printf("readfile end\n");
        aclDataBuffer* dataBuffer = aclCreateDataBuffer(data, inputDataSize);
        auto ret = aclmdlAddDatasetBuffer(ascendclParm.inputDataSet_, dataBuffer);
        if (ret != ACL_SUCCESS) {
            printf("CreateInputData failed.\n");
            return;
        }
    }
    for(size_t i = 0; i < ascendclParm.outputDataFile_.size(); i++) {
        void* data = nullptr;
        size_t outputDataSize = 0;
        if (!ReadFile(ascendclParm.outputDataFile_[i].c_str(), &data, &outputDataSize)) {
            return;
        }
        printf("readfile end\n");
        aclDataBuffer* dataBuffer = aclCreateDataBuffer(data, outputDataSize);
        auto ret = aclmdlAddDatasetBuffer(ascendclParm.outputDataSet_, dataBuffer);
        if (ret != ACL_SUCCESS) {
            printf("CreateOutputData failed.\n");
            return;
        }
    }
    printf("CreateData success.\n");

    std::string value2 = "0";
    std::string value3 = "fp16";
    std::map<AscendString, AscendString> buildOptions {
        {ge::ir_option::EXEC_DISABLE_REUSED_MEMORY, value2.c_str()},
        {ge::ir_option::PRECISION_MODE_V2, value3.c_str()}
    };
    aclmdlModel model;
    aclmdlModel* p = &model;
    aclmdlModel** ptr = &p;

    ret = aclgrphBuildModel(ascendclParm.modelPath_.c_str(), buildOptions, ptr);
    if (ret != ACL_SUCCESS) {
        printf("build file failed.\n");
        return;
    }
    aclmdlConfigHandle* handle = aclmdlCreateConfigHandle();
    ret = aclmdlLoadFromModel(p, handle, &ascendclParm.modelId_);
    if (ret != ACL_SUCCESS) {
        printf("load from model failed.\n");
        return;
    }
    printf("LoadFromModel success.\n");
    printf("model id: %d\n", ascendclParm.modelId_);

    ret = aclmdlDestroyConfigHandle(handle);
    if (ret != ACL_SUCCESS) {
        printf("destroy config handle failed.\n");
        return;
    }
    ret = aclmdlExecute(ascendclParm.modelId_, ascendclParm.inputDataSet_, ascendclParm.outputDataSet_);
    if (ret != ACL_SUCCESS) {
        printf("Execute failed\n");
        return;
    }
    printf("Execute success\n");

    if ((*(ascendclParm.outputDataSet_)).size() != 1) {
        printf("outputDataSet_ vector size error\n");
        return;
    }
 
    void* outputTensorData = (*(ascendclParm.outputDataSet_))[0]->data;
    size_t outputTensorSize =  (*(ascendclParm.outputDataSet_))[0]->size;
    if (!WriteFile("UdunA5_output.bin", outputTensorData, outputTensorSize)) {
        return;
    }

    auto desc = aclmdlCreateDesc();
    ret = aclmdlGetDesc(desc, ascendclParm.modelId_);
    if (ret != ACL_SUCCESS) {
        printf("CreateDesc failed.\n");
        return;
    }
    printf("CreateDesc success.\n");
    ret = aclmdlDestroyDesc(desc);
    if (ret != ACL_SUCCESS) {
        printf("DestroyDesc failed.\n");
        return;
    }
    printf("DestroyDesc success.\n");
    ret = aclmdlUnload(ascendclParm.modelId_);
    if (ret != ACL_SUCCESS) {
        printf("Unload failed.\n");
        return;
    }
    printf("Unload success.\n");
    ret = aclFinalize();
    if (ret != ACL_SUCCESS) {
        printf("aclFinalize failed.\n");
    }
    printf("aclFinalize success.\n");
}
```
