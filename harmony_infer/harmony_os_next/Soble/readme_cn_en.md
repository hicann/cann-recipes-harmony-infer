# HDC_Sobel_Demo  -- Model Inference

English | [简体中文](readme_cn.md)

## Introduction

This sample demonstrates the model inference capability provided by the CANN API.

This sample demonstrates the capability of filtering and recognizing objects in images.

It needs to link against the CANN dynamic library libhiai_foundation.so and the common AI domain dynamic library libneural_network_core.so.

## Effect Preview

|             **Main Interface**             |              **Result**              | **Next Image**                    |   |
|:-------------------------------:|:--------------------------------:|------------------------------|---|
| ![Main interface](screenshots/sobel_pre.jpeg) | ![Result](screenshots/sobel_finished.jpeg) |![Next image](screenshots/sobel_next.jpeg) |   |

Usage:

1. Before building the application with DevEco, place the omc model file converted by ATC into the application entry/src/main/resources/rawfile directory, and then build and install the application.
2. On the main screen of the phone, tap "npu inference" to start the application. The model is automatically loaded for model processing, and the processed image and model processing time are displayed.
3. Tap "cpu inference" to have the image processed by the CPU, and the processed image and CPU processing time are displayed.
4. Tap "Click for next image" to display the next image.
5. When exiting the application, the model is automatically unloaded.

## Project Directory

```text
└── entry/src/main                            // Code area
    ├── cpp
    │    ├── types/libentry
    │    │     └── Index.d.ts                 // Interface registration file of the native layer
    │    ├── SobelCustom.cpp                  // Concrete implementation functions of the native api layer interfaces
    │    ├── CMakeLists.txt                   // Compilation configuration of the native layer
    │    ├── HIAIModelManager.cpp             // Implementation of the model management class
    │    ├── HIAIModelManager.h               // Definition of the model management class
    ├── ets
    │    ├── entryability 
    │    │     └── EntryAbility.ets           // Program entry class
    │    ├── entrybackupability
    │    │     └── EntryBackupAbility.ets     // Backup file
    │    ├── pages 
    │    │     └── Index.ets                  // Main interface display class
    └── resources
    │    ├── base/media                       // Image resources
    │    │   ├── cup.jpg
    │    │   └── guitar.jpg
    │    ├── rawfile 
    │    │    ├── SobelCustom.omc             // Model file
```

## Concrete Implementation

The functions demonstrated in this sample use the following APIs defined in HiAI Foundation and NNCore:

* OH_NN_ReturnCode HMS_HiAIOptions_SetBandMode(OH_NNCompilation* compilation, HiAI_BandMode bandMode)
* HiAI_BandMode HMS_HiAIOptions_GetBandMode(const OH_NNCompilation* compilation)
* OH_NN_ReturnCode HMS_HiAIOptions_SetModelDeviceOrder(OH_NNCompilation*compilation, HiAI_ExecuteDevice* executeDevices, size_t deviceCount);
* HiAI_Compatibility HMS_HiAICompatibility_CheckFromBuffer(const void* data, size_t size);
* OH_NN_ReturnCode OH_NNDevice_GetAllDevicesID(const size_t **allDevicesID, uint32_t *deviceCount);
* OH_NN_ReturnCode OH_NNDevice_GetName(size_t deviceID, const char **name);
* void *OH_NNTensor_GetDataBuffer(const NN_Tensor*tensor);
* OH_NN_ReturnCode OH_NNTensor_GetSize(const NN_Tensor *tensor, size_t*size);
* OH_NN_ReturnCode OH_NNTensor_Destroy(NN_Tensor **tensor);
* OH_NNCompilation *OH_NNCompilation_ConstructWithOfflineModelBuffer(const void*modelBuffer, size_t modelSize);
* void OH_NNCompilation_Destroy(OH_NNCompilation **compilation);
* OH_NN_ReturnCode OH_NNCompilation_SetDevice(OH_NNCompilation *compilation, size_t deviceID);
* void OH_NNCompilation_Destroy(OH_NNCompilation **compilation);
* OH_NN_ReturnCode OH_NNCompilation_Build(OH_NNCompilation *compilation);
* OH_NNExecutor *OH_NNExecutor_Construct(OH_NNCompilation*compilation);
* OH_NN_ReturnCode OH_NNExecutor_GetInputCount(const OH_NNExecutor *executor, size_t*inputCount);
* NN_TensorDesc *OH_NNExecutor_CreateInputTensorDesc(const OH_NNExecutor*executor, size_t index);
* NN_Tensor *OH_NNTensor_Create(size_t deviceID, NN_TensorDesc*tensorDesc);
* OH_NN_ReturnCode OH_NNTensorDesc_Destroy(NN_TensorDesc **tensorDesc);
* OH_NN_ReturnCode OH_NNExecutor_GetOutputCount(const OH_NNExecutor *executor, size_t*outputCount);
* NN_TensorDesc *OH_NNExecutor_CreateOutputTensorDesc(const OH_NNExecutor*executor, size_t index);
* OH_NN_ReturnCode OH_NNExecutor_RunSync(OH_NNExecutor *executor, NN_Tensor*inputTensor[], size_t inputCount, NN_Tensor *outputTensor[], size_t outputCount);
* void OH_NNExecutor_Destroy(OH_NNExecutor **executor);

Invoke APIs such as OH_NNExecutor_RunSync, pass the image to be classified, obtain the recognition result, and check the logs. Refer to entry/src/main/ets/pages/Index.ets.

## Related Permissions

None.

## Dependencies

None.

## Constraints and Limitations

1. This sample runs only on standard systems. Supported devices: Huawei mobile phones, tablets, and 2-in-1 devices.
2. HarmonyOS system: HarmonyOS 5.0.1 Release or later.
3. DevEco Studio version: DevEco Studio 6.0.0 Release or later.
4. HarmonyOS SDK version: HarmonyOS 6.0.0 Release SDK or later.
