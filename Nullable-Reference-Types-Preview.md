# The C# Nullable Reference Types Preview

Welcome to the landing page for the Preview implementation of C# Nullable Reference Types.

Nullable reference types are a feature currently planned for C# 8.0. It is introduced in [this post on the .NET Blog](https://aka.ms/csharp8preview).

The preview is a Visual Studio Extension (VSIX) that installs on top of Visual Studio 2017 15.3 or later. We would love for you to [install](#installation-instructions) it and try it out on existing and new code, then [tell us what you think](#feedback)!


* [Installation instructions](#installation-instructions)
* [Known issues](#known-issues)
* [Feedback](#feedback)
* [Frequently asked questions](#frequently-asked-questions)

## Installation instructions
_Install is available Visual Studio version 15.5 only. Installing on other versions is not supported currently._



## Known issues
Method type inference uses declared nullability rather inferred nullability.
```c#
static T F<T>(T t) => t;

string? str = "";
int n = F(str).Length; // warning maybe null
```
Array initializers use declared nullability rather than inferred nullability.
```c#
string? str = "";
var array = new[] { str }; // string?[]
int n = array[0].Length; // warning maybe null
```
Intellisense displays declared nullability rather than inferred nullability.
```c#
static int Length(string? str)
{
    return str == null ? 0 : str.Length;
}
```
Nullability mismatch is not reported for all conversions.
```c#
string? str = null;
(int?, string) pair = (str?.Length, str); // no warning for Item2
```
Nullable co- and contra-variance is not supported.
```c#
static int Count(IEnumerable<string?> strs) { ... }
static bool Compare(string a, string b, IComparer<string> comparer) { ... }
Count(new[] { "Hello", "World!" });
Compare("Hello", "World!", Comparer<string?>.Default);
```
Array co-variance is not supported.
```c#
string?[] array = new[] { "Hello", "World!" };
```

## Feedback

Please write up your thoughts and send them to us at this Microsoft email address: [nullable@microsoft.com](mailto:nullable@microsoft.com).

We use email so that your feedback is a conversation between you and us at Microsoft. Community discussion is great, but can happen elsewhere. We don't want to distract from understanding what you like and don't like about this feature, and what changes you'd like to see. It is very likely that we will reply with follow-up questions.


## Frequently asked questions