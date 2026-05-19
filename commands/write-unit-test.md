---
name: write-unit-test
description: Explains how to write and style C# unit tests. Use when requested to write unit tests for existing code in the repository.
---

# Write C# Unit Tests

Generate clear, maintainable C# unit tests using xUnit v3. Tests must follow the Arrange-Act-Assert (AAA) pattern, use descriptive naming, and optionally leverage NSubstitute for mocking dependencies.

The code should be written using the latest version of C# and .NET.

# Rules & Conventions

## 1. Testing Framework

Use using xUnit; (xUnit v3 conventions assumed)
Test classes and methods should be public.

## 2. Naming Convention

Test method names must follow:

`MethodName_InputOrCondition_ExpectedOutput`

Examples:

- `CalculateTotal_ValidItems_ReturnsCorrectSum`
- `GetUser_NullId_ThrowsArgumentNullException`

Test method names should consist exactly those three underscore-separated segments. No more, no less.

The middle `InputOrCondition` segment should represent what is unique about that one particular test method.

## 3. Structure (AAA Pattern)

Each test must be clearly divided into sections, deliniated with the following comments:

```csharp
// Arrange

// Act

// Assert
```

The "Arrange" stage should setup the objects to be ready, so that the method being tested can be invoked.

The "Act" stage should invoke the method being tested.

The "Assert" state should perform assertions to validate whether or not the test passed.

If one or more stages are not relevant for a test, they should not be included. For example, a test which requires no setup does not need an "Arrange" stage.

## 4. Mocking with NSubstitute

Use NSubstitute when dependencies need to be mocked
Only introduce substitutes when necessary.

Example:

```csharp
var dependency = Substitute.For<IMyDependency>();
```

## 5. Assertions

Use xUnit assertions (`Assert.Equal`, `Assert.True`, `Assert.Throws`, etc.).

Prefer precise assertions over vague ones.

Test methods may contain multiple assert method calls, so long as they all contribute to a shared assertion of state. The assertions should only have one focus, but may for example validate multiple conencted values if they both relate to the test at hand.

## 6. Readability

Keep tests concise and focused on one behavior.

Avoid unnecessary steps in the "Arrange" state.

If a number of tests in the same test class contain the same arrange code, consider consolidating it in the test class' constructor, and expose them as private fields so that the test methods can access them.

Use meaningful variable names. Do not use abbreviations.

# Template

Example template:

```csharp
using Xunit;
using NSubstitute;

public class ClassNameTests
{
    [Fact]
    public void MethodName_InputOrCondition_ExpectedOutput()
    {
        // Arrange
        var dependency = Substitute.For<IMyDependency>();
        var implementation = new ClassName(dependency);

        // Act
        var result = implementation.MethodName(input);

        // Assert
        Assert.Equal(expectedValue, result);
    }
}
```

Example of template in use:

```csharp
using Xunit;
using NSubstitute;

public class OrderServiceTests
{
    [Fact]
    public void CalculateTotal_ValidItems_ReturnsCorrectSum()
    {
        // Arrange
        var pricingService = Substitute.For<IPricingService>();
        pricingService.GetPrice(Arg.Any<string>()).Returns(10);

        var implementation = new OrderService(pricingService);
        var items = new[] { "item1", "item2" };

        // Act
        var total = implementation.CalculateTotal(items);

        // Assert
        Assert.Equal(20, total);
    }
}
```

Optional Enhancements the AI Should Apply:

- Generate multiple tests for edge cases (nulls, empty inputs, exceptions)
- Prefer [Theory] with [InlineData] when testing multiple inputs
- Test both success and failure paths
- Avoid over-mocking (only mock true dependencies)
