---
name: csharp-unit-test
description: You MUST use this skill when writing unit tests in C#. This skill explains how to write and style C# unit tests. Use when requested to write unit tests.
---

# Write C# Unit Tests

Generate clear, maintainable C# unit tests using xUnit v3. Tests must follow the Arrange-Act-Assert (AAA) pattern, use descriptive naming, and optionally leverage NSubstitute for mocking dependencies.

The code should be written using the latest version of C# and .NET.

# Rules & Conventions

## 1. Testing Framework

Import `using Xunit;` (xUnit v3 conventions assumed)
Test classes and methods should be public.

## 2. Naming Convention

Test method names must follow:

`MethodName_InputOrCondition_ExpectedOutput`

Examples:

- `CalculateTotal_ValidItems_ReturnsCorrectSum`
- `GetUser_NullId_ThrowsArgumentNullException`

Test method names should consist of exactly those three underscore-separated segments. No more, no less.

The middle `InputOrCondition` segment should represent what is unique about that one particular test method.

## 3. Structure (AAA pattern)

Each test must be clearly divided into sections, delineated with the following comments:

```csharp
// Arrange

// Act

// Assert
```

The "Arrange" stage should setup the objects to be ready, so that the method being tested can be invoked.

The "Act" stage should invoke the method being tested.

The "Assert" stage should perform assertions to validate whether or not the test passed.

If one or more stages are not relevant for a test, they should not be included. For example, a test which requires no setup does not need an "Arrange" stage.

## 4. Mocking with NSubstitute

Use NSubstitute when dependencies need to be mocked
Only introduce substitutes when necessary.

Example:

```csharp
IMyDependency dependency = Substitute.For<IMyDependency>();
```

## 5. Assertions

Use xUnit assertions (`Assert.Equal`, `Assert.True`, `Assert.Throws`, etc.).

Prefer precise assertions over vague ones.

Test methods may contain multiple assert method calls, so long as they all contribute to a shared assertion of state. The assertions should only have one focus, but may for example validate multiple connected values if they both relate to the test at hand.

## 6. Readability

Keep tests concise and focused on one behavior.

Avoid unnecessary steps in the "Arrange" state.

If a number of tests in the same test class contain the same arrange code, consider consolidating it in the test class' constructor, and expose them as private fields so that the test methods can access them.

Use meaningful variable names. Do not use abbreviations.

## 7. Project structure

For project structure, refer to the `csharp-coding` skill.

In addition to that, the `.csproj` file should include the following:

```xml
<Project Sdk="Microsoft.NET.Sdk">

    <!-- General -->
    <PropertyGroup>
        <OutputType>Exe</OutputType>
        <UseMicrosoftTestingPlatformRunner>true</UseMicrosoftTestingPlatformRunner>
        <TestingPlatformDotnetTestSupport>true</TestingPlatformDotnetTestSupport>
        <TestingPlatformCommandLineArguments>--ignore-exit-code 8</TestingPlatformCommandLineArguments>
    </PropertyGroup>

    <!-- Code quality -->
    <PropertyGroup>
        <NoWarn>CA1859,IDE0039</NoWarn>
    </PropertyGroup>

    <!-- Package references -->
    <ItemGroup>
        <PackageReference Include="Microsoft.NET.Test.Sdk" />
        <PackageReference Include="NSubstitute" />
        <PackageReference Include="xunit.v3" />
        <PackageReference Include="xunit.runner.visualstudio">
            <PrivateAssets>all</PrivateAssets>
            <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
        </PackageReference>
    </ItemGroup>
    
</Project>
```

## 8. Code style

For code style, refer to the `csharp-coding` skill.

## 9. Global using directives

Using directories referring to `Xunit` and `NSubstitute` should always be placed in `GlobalUsings.cs`.

# Template

Example template:

```csharp
namespace MyProject.Tests;

public class ClassNameTests
{
    [Fact]
    public void MethodName_InputOrCondition_ExpectedOutput()
    {
        // Arrange
        IMyDependency dependency = Substitute.For<IMyDependency>();
        ClassName implementation = new ClassName(dependency);

        // Act
        ResultType result = implementation.MethodName(input);

        // Assert
        Assert.Equal(expectedValue, result);
    }
}
```

Example of template in use:

```csharp
namespace MyProject.Tests;

public class OrderServiceTests
{
    [Fact]
    public void CalculateTotal_ValidItems_ReturnsCorrectSum()
    {
        // Arrange
        IPricingService pricingService = Substitute.For<IPricingService>();
        pricingService.GetPrice(Arg.Any<string>()).Returns(10);

        OrderService implementation = new OrderService(pricingService);
        string[] items = ["item1", "item2"];

        // Act
        int total = implementation.CalculateTotal(items);

        // Assert
        Assert.Equal(20, total);
    }
}
```

Example of `[Theory]` with `[InlineData]`:

```csharp
namespace MyProject.Tests;

public class MathHelperTests
{
    [Theory]
    [InlineData(2, 3, 5)]
    [InlineData(0, 0, 0)]
    [InlineData(-1, 1, 0)]
    public void Add_TwoNumbers_ReturnsSum(int a, int b, int expected)
    {
        // Act
        int result = MathHelper.Add(a, b);

        // Assert
        Assert.Equal(expected, result);
    }
}
```

Optional Enhancements the AI Should Apply:

- Generate multiple tests for edge cases (nulls, empty inputs, exceptions).
- Prefer `[Theory]` with `[InlineData]` when testing multiple inputs.
- Test both success and failure paths.
- Avoid over-mocking (only mock true dependencies).

## Checklists

After generating code, verify that the new/changed code adheres to the following checklists:

**Test methods**

- [ ] Test method bodies adhere to the AAA pattern.
- [ ] Test method names follow the `MethodName_InputOrCondition_ExpectedOutput` naming pattern.
