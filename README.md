# AutoFakes

Automatically initialize fake fields for unit tests using NUnit and FakeItEasy.

## Architecture & Design

### Component Diagram

```mermaid
classDiagram
    class AutoFakeAttributeBase {
        <<abstract>>
        -IFakeHelper _fakeHelper
        -IEnumerable~FieldInfo~ _testFields
        +BeforeTest(TestDetails details)
        +AfterTest(TestDetails details)
        -DiscoverFieldsToFake(TestDetails details)
        +ActionTargets Targets
    }

    class AutoFakeItEasyAttribute {
        +AutoFakeItEasyAttribute()
    }

    class IFakeHelper {
        <<interface>>
        +DynamicallyCreateFakeObject(Type type) object
    }

    class FakeItEasyHelper {
        +DynamicallyCreateFakeObject(Type type) object
    }

    class FakeItAttribute {
        <<attribute>>
    }

    class ITestAction {
        <<interface, NUnit>>
    }

    AutoFakeAttributeBase ..|> ITestAction : implements
    AutoFakeItEasyAttribute --|> AutoFakeAttributeBase : extends
    AutoFakeAttributeBase --> IFakeHelper : uses
    FakeItEasyHelper ..|> IFakeHelper : implements
    AutoFakeItEasyAttribute ..> FakeItEasyHelper : creates
    AutoFakeAttributeBase ..> FakeItAttribute : discovers fields marked with
```

### Workflow Sequence

```mermaid
sequenceDiagram
    participant NUnit as NUnit Test Runner
    participant Attr as AutoFakeItEasyAttribute
    participant Base as AutoFakeAttributeBase
    participant Helper as FakeItEasyHelper
    participant Test as Test Fixture

    NUnit->>Attr: BeforeTest (Suite level)
    Attr->>Base: DiscoverFieldsToFake()
    Base->>Test: Reflect on fields with [FakeIt]
    Base-->>NUnit: Fields discovered

    NUnit->>Attr: BeforeTest (Test level)
    loop For each [FakeIt] field
        Attr->>Helper: DynamicallyCreateFakeObject(fieldType)
        Helper-->>Attr: fake object
        Attr->>Test: SetValue(field, fake)
    end

    NUnit->>Test: Execute Test
    NUnit->>Attr: AfterTest
```

### Design Patterns Used

- **Strategy Pattern**: `IFakeHelper` interface allows swapping fake creation strategies (e.g., FakeItEasy, Moq, NSubstitute)
- **Template Method**: `AutoFakeAttributeBase` defines the algorithm; subclasses provide the `IFakeHelper` implementation
- **Marker Attribute**: `[FakeIt]` marks which fields should be auto-initialized

## Usage

The following code uses FakeItEasy to create a fake object for every field marked with `[FakeIt]` before each test run:

```csharp
[TestFixture, AutoFakeItEasy]
public class UsingSimpleClassTests
{
    [FakeIt]
    private IDependency _fakeDependency;

    private IDependency _uninitializedDependency;

    [Test]
    public void FakesCreatedAutomatically()
    {
        Assert.That(_fakeDependency, Is.Not.Null);
    }

    [Test]
    public void FieldsWithoutAttributesAreNotInitialized()
    {
        Assert.That(_uninitializedDependency, Is.Null);
    }
}
```

## Project Structure

```
AutoFakes/
├── AutoFakes/                    # Main library
│   ├── AutoFakeItEasyAttribute.cs   # NUnit fixture attribute
│   ├── FakeItAttribute.cs           # Field marker attribute
│   ├── FakeItEasyHelper.cs          # FakeItEasy integration
│   └── Internal/
│       ├── AutoFakeAttributeBase.cs # Core logic (abstract)
│       └── IFakeHelper.cs           # Strategy interface
└── AutoFakesTests/               # Unit tests
    ├── UsingSimpleClassTests.cs
    ├── UsingInterfaceTests.cs
    └── UsingBaseClassTests.cs
```
