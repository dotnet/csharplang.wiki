# The C# Nullable Reference Types Preview

Welcome to the landing page for the Preview implementation of C# Nullable Reference Types.

**Warning: These notes are not final**

Nullable reference types are a feature currently planned for C# 8.0. It is introduced in [this post on the .NET Blog](https://aka.ms/csharp8preview).

The preview is a Visual Studio Extension (VSIX) that installs on top of Visual Studio 2017 15.3 or later. We would love for you to [install](#installation-instructions) it and try it out on existing and new code, then [tell us what you think](#feedback)!


* [Installation instructions](#installation-instructions)
* [Known issues](#known-issues)
* [Feedback](#feedback)
* [Frequently asked questions](#frequently-asked-questions)

## Installation instructions
_Note: The preview is pre-release software. The features and behavior may change without notice. Please use for evaluation purposes only._

_Install is available for Visual Studio version 15.5 only. Installing on other versions is not supported currently._

### Installing
1. Start Visual Studio 2017
2. Go to Tools: Options: Extensions and Updates

![tools-options](https://user-images.githubusercontent.com/10732005/30494467-10c33ff8-99fd-11e7-915c-7f8d7b038fdc.png)

3. Click Add and enter:
```
    Name: Roslyn Nullable
    URL:  https://dotnet.myget.org/F/roslyn-nonnull/vsix/
```
4. Use the checkbox at the top to enable or disable automatically updating the extension when Visual Studio is started
5. Click Apply and OK
6. Go to Tools: Extensions and Updates

![tools-extensions-and-updates](https://user-images.githubusercontent.com/10732005/32704239-c5480fc6-c7b6-11e7-8819-512d9e5315f4.png)

7. Choose Online: Roslyn Nullable: Roslyn Nullable Reference Types Preview
8. Click Download and Close
9. Close Visual Studio
10. Click Modify on the VSIX Installer that starts automatically

![vsix-installer](https://user-images.githubusercontent.com/10732005/32704240-c56546e0-c7b6-11e7-8d90-1643013baad9.png)

11. After the install completes, click Close
12. Start Visual Studio

The extension should be installed.

### Uninstalling
1. Start Visual Studio 2017
2. Go to Tools: Extensions and Updates
3. Search for Roslyn

![uninstall-extension](https://user-images.githubusercontent.com/10732005/32704241-c582a974-c7b6-11e7-8b5d-cdbafae0b645.png)

4. Click Uninstall on Roslyn Nullable Reference Types Preview
5. Click Close
6. Close Visual Studio

The extension should be uninstalled.

## Known issues
The Nullable Reference Types feature is tied to the C# language version and is enabled automatically with the default or latest version of the preview compiler (C# 8.0). To disable the feature use an explicit language version.
```
csc.exe -langversion:7.2 Legacy.cs
```
Intellisense displays the declared nullability rather than the nullability inferred from flow analysis.

![intellisensedeclarednullability](https://user-images.githubusercontent.com/10732005/32752276-6c2589d8-c87d-11e7-8cf2-730fa0a2f919.png)

Uninitialized fields with non-nullable reference types are only reported for constructors that do not call `this()`.
```c#
class Person
{
    public string FirstName;
    public string? MiddleName;
    public string LastName;

    // warning: FirstName, LastName uninitialized
    Person() 
    {
    }

    // no warning for FirstName
    Person(string lastName) : this()
    {
        LastName = lastName;
    }
}
```
Flow analysis tracks the nullability - across statements in a method body - for locals and parameters only. Nullability of members is not tracked currently.
```c#
string? MiddleName { get; set; }

void Validate()
{
    var middle = MiddleName;
    if (MiddleName != null &&
        MiddleName.Length == 0) // warning on Length; use middle instead
    {
    }
}
```
Method type inference uses the declared nullability rather than the nullability inferred from flow analysis.
```c#
T F<T>(T t) => t;

string? str = "";
int n = F(str).Length; // unnecessary warning: maybe null
```
Array initializers use the declared nullability rather than the nullability inferred from flow analysis.
```c#
string? str = "";
var array = new[] { str }; // string?[] not string[]
int n = array[0].Length;   // unnecessary warning: maybe null
```
Nullability mismatches are reported for array conversions that are co-variant with respect to nullability.
```c#
string?[] array = new string[] { "Hello", "World!" }; // unnecessary warning
```
Nullability mismatches of type arguments are not reported for conversions to interfaces or base classes.
```c#
void F(ICollection<string?> arg) { }
F(new List<string>()); // no warning
```
Deconstruction drops nullability.
```c#
(string?, string) tuple = (null, "");
var (x, y) = tuple; // (string, string)
x.ToString();       // no warning
```
Nullability mismatches are not reported for tuple element conversions.
```c#
object? x = ...;
string y = ...;
(object, string?) pair = (x, y); // no warning for x
```
Conditional operator uses the nullability of the type arguments from the first operand.
```c#
var dA = new Dictionary<string, object?>();
var dB = new Dictionary<string?, object>();
var dC = dA.Count > 0 ? dA : dB; // Dictionary<string, object?>, no warning
dC.Add(null, null); // warning: key is null
```
Flow analysis does not infer nullability of operand in `is Type` patterns.
```c#
object? obj = F();
if (obj is string str)
{
    obj.ToString(); // unnecessary warning: may be null
}
```

## Feedback

Please write up your thoughts and send them to us at this Microsoft email address: [nullable@microsoft.com](mailto:nullable@microsoft.com).

We use email so that your feedback is a conversation between you and us at Microsoft. Community discussion is great, but can happen elsewhere. We don't want to distract from understanding what you like and don't like about this feature, and what changes you'd like to see. It is very likely that we will reply with follow-up questions.


## Frequently asked questions