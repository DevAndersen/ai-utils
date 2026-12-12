---
name: csharp-coding
description: You MUST use this skill when writing C# code, in addition to your pre-existing understanding of C# and .NET best practices.
---

# C# coding skill

Use this skill when writing C# code, in addition to your pre-existing understanding of C# and .NET best practices.

At the bottom of the file exists a checklist of bulletpoints that you must adhere to. Always verify that C# code you write does not violate the checklist.

---

## Code style

- Do not use `var`, always use explicit types.
- Never use `dynamic`.
- Never use the null-forgiving operator (`!`). Nullable reference types are always enabled. In LINQ statements, prefer using `.OfType<T>()`, as this acts as a null check that is recognized by analyzers.
- The names of private fields must begin with an underscore, for example `private readonly IUserService _userService;`. This includes `private const` fields.
- `const` fields must follow the same naming style as their non-`const` variants: private must be camelCase prepended by an underscore (example: `private const int _maxValue`), public must be PascalCase (example: `public const int MaxValue`).
- Always use braces for single-line blocks.
- Always use file-scoped namespaces.
- Namespaces must always reflect the `.cs` file structure, unless there's a specific reason (e.g. using auto-generated model classes).
- Namespaces must be plural (examples: `Models`, `Services`, `Options`).
- `.cs` file names must always match the name of the type which is declared within the file.
- When using dependency injection, always declare the corresponding private field as `readonly`.
- The names of `async` methods must end with `Async`.
- Interface method declarations that return `Task`, `Task<>`, `ValueTask`, or `ValueTask<>`, must end with `Async`.
- Do not use the `Math` or `MathF` classes. Instead, use the corresponding static members on the individual numeric types. For example, `float.Pi`, `double.Sin()`, and `int.IsPow2()`.
- Code comments and documentation must be written without AI-isms. Never use em-dashes, never artificially highlight words of interest with bold.
- Use early returns to avoid deeply nested `if` blocks.
- If a chain of LINQ methods exceeds three methods, each method must be placed onto individual lines.
- Do not use expression bodied members, except for properties.
- Prefer using statements without braces, if it can be avoided without affecting when the implicitly invoked `Dispose` method is invoked.
- The names of `enum` types that are not flag fields (decorated with `[Flags]`) should be singular. Flag field enums should be plural, and always have a `None = 0` field.
- The fields of `enum` types must be written in PascalCase.
- Never use `#region` blocks.
- Each `.cs` file must only include one top-level type. Types are allowed to contain nested types.
- Asynchronous methods (those returning `Task`, `Task<T>`, `ValueTask`, or `ValueTask<T>`) must accept an optional `CancellationToken` as its last parameter (`CancellationToken cancellationToken = default`), unless the method overrides or explicitly implements an external interface.
- Files must end with a blank line.
- Never use `async void`.
- Prefer `string.Empty` over `""`.
- Do not use abbreviations in naming.
- Boolean values should have affirmative names; they should start with `Is`, `Has`, `Can`, `Allows`, or similar.
- Do not use full type names (example: `new System.Collections.Generic.List<int>();`).
- When needing to turn an `IEnumerable<>` into a concrete collection type, prefer `.ToArray()` over `.ToList()` if the type of the concrete collection is not important (i.e. it is not returned or passed).
- Use binary literals to declare the numeric values of flag field enums.
- When using numeric literal type suffixes, always write them in upper-case (example: `2.5F` instead of `2.5f`, `10L` instead of `10l`).

## Code quality

Warnings must be treated as errors. This is enforced with `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`.

The exceptions to this are diagnostics `NU1901`, `NU1902`, and `NU1903` (NuGet package vulnerability of low/moderate/high severity) , which must be specified via `<WarningsNotAsErrors>NU1901,NU1902,NU1903</WarningsNotAsErrors>`.

Otherwise, you must always ask the user for consent before adding additional diagnostics to `<WarningsNotAsErrors>` or `<NoWarn>`.

## Order of code

In `.cs` files, the code must be in the following order:

- `using` directives
- `namespace` declaration
- `const` fields
- Non-`const` fields that are `readonly`
- Non-`const` fields that are not `readonly`
- Properties
- Constructors
- Methods
- `Dispose()` method, if the type implements `IDisposable`

The above items should only be included when necessary.

Example:

```csharp
using System;

namespace MyNamespace;

public class NumberService
{
    private const int _minValue = 2;
    private const int _maxValue = 8;

    private readonly string _username;
    private readonly int _userGuess;

    private int _currentValue;

    public int NumberA { get; set; }

    public int NumberB { get; set; }

    public int NumberC { get; set; }

    public NumberService(string username, int userGuess)
    {
        _username = username;
        _userGuess = userGuess;
    }

    public void RollDice()
    {
        _currentValue = Random.Shared.Next(_minValue, _maxValue);
        Console.WriteLine($"{_username} rolled the {_currentValue}");
    }
}
```

Additionally, there should be a single empty line in-between the above item groups.

There should also be an empty line between each property.

There should also be an empty line between each method (including constructors).

Example (correct placement of empty lines):

```csharp
public class NumberService
{
    private const int _minValue = 2;
    private const int _maxValue = 8;

    private readonly int _userGuess;

    private int _currentValue;

    public int NumberA { get; set; }

    public int NumberB { get; set; }

    public int NumberC { get; set; }
}
```

## Method access modifiers

- Method declarations in interfaces should not have unnecessary access modifiers.
- Otherwise, methods should always have access modifiers, even if unnecessary, e.g. `private`.

Example (interface without unnecessary access modifier):

```csharp
public interface INameService
{
    string GetLastName(string fullName);
}
```

Example (non-interface type with access modifiers):

```csharp
public class MyService
{
    public string DoWork()
    {
        return DoWorkInner();
    }

    private string DoWorkInner()
    {
    }
}
```

## Using directives

Do not add unnecessary using directives. If they are unnecessary, remove them.

### Implicit using directives

Depending on the type of `.csproj` project, there are certain implicit using directives.

These should not be imported with using directives in any `.cs` files, as that would be redundant.

If a `.cs` file contains using directives that are implicitly imported due to implicit using directives, it must be removed from the `.cs` file.

### Global using directives

If a given namespace is commonly referenced in using directives across at least three different files in a given project, it must be added as a global using directive in a `GlobalUsings.cs` file, located in the same directory as the project's `.csproj` file.

Use the following PowerShell script in the directory of a given project, in order to determine which using directives to declare as global using directives in `GlobalUsings.cs`:

```pwsh
$csFiles = Get-ChildItem -File -Recurse -Filter "*.cs" | Where-Object { ($_.Name -notmatch "generated|\.g\.") -and $_.FullName -notmatch "\\(obj|bin)\\" }

$usingDirectiveLines = $csFiles | ForEach-Object { Select-String -Path $_ -Pattern "^using" | Select-Object Line,LineNumber,Path }

$result = $usingDirectiveLines | Group-Object -Property Line | ForEach-Object { [PSCustomObject]@{ Count=$_.Count ; UsingDirective = $_.Name ; Files = $_.Group | ForEach-Object { [PSCustomObject]@{ Path = $_.Path ; LineNumber = $_.LineNumber } } } }

$result | Where-Object { $_.Count -ge 3 } | Sort-Object -Property Count -Descending | ConvertTo-Json -Depth 4 | Write-Host
```

This script will return JSON that looks like:

```json
[
  {
    "Count": 5,
    "UsingDirective": "using System.Collections.Generic;",
    "Files": [
      {
        "Path": "path/to/FileA.cs",
        "LineNumber": 3
      },
      {
        "Path": "path/to/FileB.cs",
        "LineNumber": 3
      },
      {
        "Path": "path/to/FileC.cs",
        "LineNumber": 3
      },
      {
        "Path": "path/to/FileD.cs",
        "LineNumber": 2
      },
      {
        "Path": "path/to/FileE.cs",
        "LineNumber": 4
      }
    ]
  }
]
```

The "Count" specifies how many instances of the "UsingDirective" appear across the "Files".

You must locate/create `GlobalUsings.cs` beside the `.csproj`, use the output of the PowerShell script to add `global using X;`, and then remove the redundant per-file lines.

## Pattern matching

When an `if` statement needs to validate multiple things on the same object, prefer to use pattern matching if applicable.

Example:
```csharp
// Don't
if (user != null && !string.IsNullOrEmpty(user.Email) && user.CanRead && user.CanWrite)

// Do
if (user is { Email.Length: > 0, CanRead: true, CanWrite: true })
```

## Literals

### Integer literals

Use `_` as thousand separators when writing an integer literal that is five or more digits (larger than or equal 10000).

Example:
```csharp
int big = 10_000;
uint veryBig = 10_000_000;
```

For binary literals, the `_` as separators between every four bits, right to left. There should also be a separator right after the `0b` prefix.

Example:
```csharp
uint flag = 0b_0110_0010;
```

Seperators are allowed for hexadecimal literals, but do not use them for general purpose hexadecimal literals (example: `0xff00ff`).

### String literals

When writing single-line strings that need to include backslashes (`\`), prefer verbatim strings (strings that start with `@`).

Example:

```csharp
string path = @"D:\Data\output.txt"

string regexPattern = @"\w\t\w"
```

When writing multi-line strings, do not using verbatim strings (strings that start with `@`), instead use raw string literals.

Examples:

```csharp
string exampleStringOne = """
    abc
    def
    ghi
    """;

string exampleStringTwo = $"""
    ---
    {userMessage}
    ---
    """;

string exampleJsonString = $$"""
    {
        "MyKey": "{{myValue}}"
    }
    """;
```

## Comments

If the logic of a method consists of multiple logical segments, add a brief comment describing this segment.

These comments should optimally be a single brief sentence, or just a few words.

Example:

```csharp
public async Task<ProductData?> GetProductAsync(int productNumber, CancellationToken cancellationToken = default)
{
    HttpResponseMessage response = await _httpClient.GetAsync($"/products/{productNumber}", cancellationToken);

    // Error handling.
    if (!response.IsSuccessStatusCode)
    {
        string errorContent = await response.Content.ReadAsStringAsync(cancellationToken);

        _logger.LogError("Unable to find product '{productNumber}': {errorContent}",
            productNumber,
            errorContent);

        return null;
    }

    // Read response and unwrap.
    ProductDataWrapper wrapper = await response.Content.ReadFromJsonAsync<ProductDataWrapper>();
    if (wrapper == null)
    {
        _logger.LogError("Retrieved empty product data for product '{productNumber}'", productNumber);

        return null;
    }

    return wrapper.Data;
}
```

If the logic in a method is not trivial to understand (e.g. performs math that is more complicated than trivial algebraic math), the code should be prepended by a comment which explains what is being done, and why.

Example:

```csharp
public int GetColorFromName(string name)
{
    // Check if color is already defined.
    if (_nameColorDictionary.TryGetValue(name, out int value))
    {
        return value;
    }

    // Derive a hash from the name, then use the first bytes to determine a color.
    // This ensures that the color is deterministic, but not predictable and appears random.
    byte[] hash = MD5.HashData(Encoding.UTF8.GetBytes(name));

    byte r = hash[0];
    byte g = hash[1];
    byte b = hash[2];

    return (r << 16) + (g << 8) + b;
}
```

LINQ method chains that span multiple lines should be prepended by a comment which summarizes what they do.

Example:

```csharp
// Id-name lookup table for visible profiles of published users.
Dictionary<int, string> nameLookup = _users
    .OfType<PublishedUsers>()
    .Select(user => user.Profile)
    .Where(profile => profile.IsVisible)
    .ToDictionary(
        profile => profile.Id,
        profile => profile.Name
    );
```

If a method uses an obscure type or method, or more advanced C#/.NET concepts, it must be prepended by a comment which provides a brief explanation.

Example:

```csharp
// Creates a read-write memory from the read-only memory.
Memory<byte> memory = MemoryMarshal.AsMemory(readOnlyMemory);
```

## Guard clauses

`public` or `protected` methods on `public` types should perform basic input validation to ensure that the value does not violate Nullable Reference Types syntax.

In this context, "guard clauses" refers to static methods on `Exception` types, for example: `ArgumentNullException.ThrowIfNull`.

Example of guard clauses used for input validation:

```csharp
public class UserService
{
    public UserModel GetUser(string username)
    {
        ArgumentNullException.ThrowIfNull(username);

        // The rest of the method body.
    }

    protected UserModel IsUserAdmin(UserModel user)
    {
        ArgumentNullException.ThrowIfNull(user);

        // The rest of the method body.
    }
}
```

## `.gitignore` file

If asked to setup a new C# solution in an empty (or near-empty) directory, the following command can be used to create a `.gitignore` file for use with C# projects:

```sh
dotnet new gitignore
```

## Solution files

When creating a new solution, it must be the new `.slnx` solution file format.

If the following files exist in the git repository's root directory, they should be added to a solution folder named "Solution Items" in the solution file:

- `.editorconfig`
- `.gitignore`
- `Directory.Build.props`
- `Directory.Packages.props`
- `nuget.config`
- `README.md`

### Converting `.sln` to `.slnx`

To convert a `.sln` file to the new `.slnx` format, use the command

```sh
dotnet project convert <FILE>
```

## Project files

Common project settings should be located in `Directory.Build.props`.

The `Directory.Build.props` file should be located in the same directory as the solution file.

Example of `Directory.Build.props`:

```xml
<Project>

    <!-- General -->
    <PropertyGroup>
        <TargetFramework>net11.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
        <Nullable>enable</Nullable>
        <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    </PropertyGroup>

	<!-- Code quality -->
    <PropertyGroup>
        <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
        <WarningsNotAsErrors>NU1901,NU1902,NU1903</WarningsNotAsErrors>
    </PropertyGroup>

	<!-- Release code quality -->
    <PropertyGroup Condition="'$(Configuration)' == 'Release'">
        <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    </PropertyGroup>

</Project>
```

Individual `.csproj` files should not repeat what is already stated in the `Directory.Build.props` file.

A `.csproj` file for a library project that does not need anything not already stated in the `Directory.Build.props` file can look like:

```xml
<Project Sdk="Microsoft.NET.Sdk">
</Project>
```

### Central package management is preferred.

Prefer central package management.

The `Directory.Packages.props` file should be located in the same directory as the solution file.

Example of `Directory.Packages.props`:

```xml
<Project>
    <ItemGroup>
        <PackageVersion Include="Microsoft.Extensions.Hosting" Version="10.0.6" />
    </ItemGroup>
</Project>
```
### NuGet configuration file

Alongside solution-level files, there should be a `nuget.config` file, to avoid conflicts if multiple NuGet sources have been defined on the machine.

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <packageSources>
        <clear />
        <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    </packageSources>
    <packageSourceMapping>
        <packageSource key="nuget.org">
            <package pattern="*" />
        </packageSource>
    </packageSourceMapping>
</configuration>
```

## Repository structure

The git repository should be structured as follows:

```
├── .git
├── Directory.Build.props
├── Directory.Packages.props
├── nuget.config
├── MySolution.slnx
├── src
│   ├── MySolution.Core
│   ├── MySolution.ProjectA
│   ├── MySolution.ProjectA.Abstractions
│   ├── MySolution.ProjectB
│   ├── MySolution.ProjectB.Abstractions
│   ├── MySolution.Console
│   └── MySolution.Web
└── tests
    ├── MySolution.ProjectA.Tests
    └── MySolution.ProjectB.Tests
```

The `src` directory contains the source code.

The `test` directory contains unit testing code. The project structure must correspond to the projects in `src` being tested. For example, the source code project `src/MySolution.ProjectA.csproj` would correspond to the test project `tests/MySolution.ProjectA.Tests.csproj`.

## Checklists

After generating code, verify that the new/changed code adheres to the following checklists:

**Code style**

- [ ] No `var`, all types are explicit.
- [ ] No `dynamic`.
- [ ] No null-forgiving operators (`!`).
- [ ] No `async void` methods.
- [ ] No `#region` blocks.
- [ ] No expression-bodied members, except properties.
- [ ] No missing braces on single-line blocks.
- [ ] LINQ chains exceeding three methods are broken onto individual lines.
- [ ] File-scoped namespaces must be used.
- [ ] Namespaces reflect the `.cs` file structure and are plural.
- [ ] Dependency-injected fields are declared `readonly`.
- [ ] No `Math`/`MathF`; static members on the numeric types are used instead.
- [ ] No AI-isms in comments or documentation (no em-dashes, no artificial bold).
- [ ] Early returns are used to avoid deeply nested `if` blocks.
- [ ] `using` statements without braces are preferred where it does not change when `Dispose` is invoked.
- [ ] Files end with a blank line.
- [ ] `string.Empty` is preferred over `""`.
- [ ] No full type names (e.g. `System.Collections.Generic.List<int>`).
- [ ] `.ToArray()` is preferred over `.ToList()` when the concrete collection type is unimportant.
- [ ] Binary literals are used to declare the numeric values of flag-field enums.
- [ ] No lower-case numeric literal suffixes (e.g. `2.5f`, `10l`).

**Code structure**

- [ ] `.cs` file contains only one top-level type.
- [ ] `.cs` file name matches the name of the declared type.
- [ ] `.cs` file content follows the required order of code.
- [ ] Empty lines separate the code item groups, each property, and each method.
- [ ] `.cs` file does not contain unnecessary using directives.
- [ ] Implicitly-imported using directives are not re-imported per file.
- [ ] Commonly reused using directives have been consolidated into `GlobalUsings.cs` files.
- [ ] Members have the expected access modifiers.

**Naming conventions**

- [ ] Private fields (including `const`) are prefixed with an underscore and camelCase (e.g. `_myField`).
- [ ] Public `const` fields are PascalCase (e.g. `MaxValue`).
- [ ] Asynchronous methods end with `Async`.
- [ ] Non-flag `enum` types are singular, flag `enum` types are plural and have a `None = 0` field.
- [ ] `enum` fields are PascalCase.
- [ ] No abbreviations in naming.
- [ ] Boolean names are affirmative (start with `Is`, `Has`, `Can`, `Allows`, or similar).

**Async**

- [ ] Asynchronous methods have a `CancellationToken cancellationToken = default` parameter, unless overriding or explicitly implementing an external interface.

**Comments**

- [ ] Methods with multiple logical segments have a brief comment per segment.
- [ ] Non-trivial logic is prepended by a comment explaining what it does and why.
- [ ] Advanced C# types or concepts are prepended by a brief explanatory comment.
- [ ] LINQ chains spanning multiple lines are prepended by a comment summarizing what they do.

**Pattern matching**

- [ ] `if` statements validating multiple things on the same object use pattern matching where applicable.

**Literals**

- [ ] Integer literals of five or more digits (>= 10000) use `_` thousand separators.
- [ ] Binary literals use `_` separators between every four bits and right after the `0b` prefix.
- [ ] Single-line strings containing backslashes use verbatim strings (`@`).
- [ ] Multi-line strings use raw string literals (not verbatim `@` strings).

**Guard clauses**

- [ ] `public`/`protected` methods on `public` types validate inputs with guard clauses (e.g. `ArgumentNullException.ThrowIfNull`).

**Project & solution setup**

- [ ] Warnings are treated as errors (`TreatWarningsAsErrors`), with `NU1901`, `NU1902`, and `NU1903` excepted (`WarningsNotAsErrors`).
- [ ] A `.gitignore` is created via `dotnet new gitignore` for new solutions.
- [ ] New solutions use the `.slnx` solution file format.
- [ ] Root config files (`.editorconfig`, `.gitignore`, `Directory.Build.props`, `Directory.Packages.props`, `nuget.config`, `README.md`) are added to a "Solution Items" solution folder.
- [ ] Common settings live in `Directory.Build.props` beside the solution file; `.csproj` files do not repeat them.
- [ ] Central package management is used, with `Directory.Packages.props` located beside the solution file.
- [ ] The repository follows the `src`/`tests` structure, with test projects mirroring the `src` projects they test.
