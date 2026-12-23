# Hamock

## Introduction

Hamock is a mock framework on OpenHarmony that provides mocking capabilities for the preview scenario.

## Installation

```bash
ohpm install @ohos/hamock
```

For more information about the OpenHarmony ohpm environment configuration, see [How to Install OpenHarmony ohpm Packages](https://gitee.com/openharmony-tpc/docs/blob/master/OpenHarmony_har_usage.md).

## Usage Examples

Hamock provides `@MockSetup` to decorate Mock methods, and only components with the declarative paradigm are supported. When you preview the component, the preview runtime executes the methods decorated with `@MockSetup` when the component is initialized. Therefore, you can redefine the methods or reassign the attributes of the component in the decorated method, and the changes take effect during preview.

> Note:
> Methods decorated with `@MockSetup` are triggered automatically only in the preview scenario and are executed before the `aboutToAppear` of the component.

### Methods of UI Components

Import Hamock in the ArkTS page code. Define a method in the target component and decorate it with `@MockSetup`. In this method, use MockKit to mock the target method.

```typescript
import { MockKit, when, MockSetup } from '@ohos/hamock';

@Entry
@Component
struct Index {
  ...
  @MockSetup
  randomName() {
    let mocker: MockKit = new MockKit();
    let mockfunc: Object = mocker.mockFunc(this, this.method1);
    // Mock the return value of the specified method for the specified input parameters
    when(mockfunc)('test').afterReturn(1);
  }
  ...
  // Call the method in the business scenario
  const result: number = this.method1('test'); // in previewer, result = 1
}
```

### Attributes of UI Components

Import Hamock in the ArkTS page code. Define a method in the target component and decorate it with `@MockSetup`. In this method, the attributes to be mocked can be reassigned.

```typescript
import { MockSetup } from '@ohos/hamock';

@Component
struct Person {
  @Prop species: string;
  ...
  // Define the object attribute in the @MockSetup block
  @MockSetup
  randomName() {
    this.species = 'primates';
  }
  ...
  // Access the attribute in the business scenario (if the attribute does not change between initialization and access)
  const result: string = this.species; // in previewer, result = primates
}
```

## Constraints and Limitations

Verified in the following versions:

DevEco Studio: 4.1 (4.1.3.400), SDK: API11 (4.1.0.36)

MockSetup is supported only on API11.

## Contributions

If you find any problems during use, you can submit an [Issue](https://gitee.com/openharmony/testfwk_arkxtest/issues) to us. Of course, you are also welcome to submit a [PR](https://gitee.com/openharmony/testfwk_arkxtest/pulls) to us.

## Open Source License

This project is based on the [Apache License 2.0](https://gitee.com/openharmony/testfwk_arkxtest/blob/master/hamock/LICENSE). Feel free to enjoy and participate in open source.
