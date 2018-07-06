# C# 8.0 Preview

Welcome to the preview implementation of C# 8.0!

This preview contains the following features:
- recursive patterns
- ranges (to add Range and Index types to your project, you can copy [ranges.cs](https://raw.githubusercontent.com/dotnet/csharplang/master/proposals/ranges.cs) and add a reference to the [System.Memory](https://www.nuget.org/packages/System.Memory/) nuget package)

The preview installs on top of Visual Studio 2017 15.5 - 15.7. We would love for you to [install](#installation-instructions) it and try it out on existing and new code, then [tell us what you think](#feedback)!

You can also try this preview of the language on [SharpLab](https://sharplab.io/#v2:EYLgZgpghgLgrgJwgZwLTDgSwDYBNW4QC2A9gDS4gDUAPgAIAMABHQIwDcAsAFB0DMLAExMAwkx4BvHkxksBdACxMAsgAoAlOO6ymU7bIC+PI9x4B6MypJImmAHZhrRWJhJ2msJgAsYMAA7IIBYA5pgwXnDAAHQAxiREZrgkMHYQMGYxyF5QCH7YUHbBZgDumADWmGYAbgByEAAeMKgACkhVmBDFPHZQRCh+UDEQLKyS0rL8TEhQSXbYAJ5MyDAIcDEwTACSdoT14zJ6Ojp+CJhVsMPTswu2dhsA+ufYcBBcpvpHcrcbAGpQz8MALwAPiYj3+LyYAB4mMwAPxMAB+4IBTBAYKeLzenxkk2AJBI2CYADEEPEAKI7JggjEQ4YwhhvfZHSbbXaqewbTEQMhMfGEphgMlESm4dTMnSHHE6TBgJiqbnQ2GacJk4pMVLqgCCCGCcD6d3J9SGfhgrjsqgARGyGkwiHBlhrknzhqlgi4qhAopbeT0+iQwAq6ep1EyPtLaajAYLhaKmAjEYr0dzsTiTBKJvJWAA2WxEPKYGJhJgkPwQBCwaxbHYNDl3Jjc8Xh6U0zXV9nc3lCik7dFgf7ICCh5np8OTK5uG7LVbrJgAJQKwQgzKln1ZNfqTAAyjAchsJEwlzB2EwTNL17smHGD0eT6PpSczhd54uIKobZvlnveR+mBAdk20qrhG4SYMgUQ7nu1JLLuCDHhmnygeBcbRv+uCpp8944pMbC5guhTDCI0wwG+v5fnBP4bn+AHUqCbb4UuqjkTAvJocOzaZiMeGviSwqQXB75Ucxmitp0L4EUxsEsRqYkfqoDBdrGvZMCsLwhhhLJZtxBFMAAKiQoqCZebG0TJ6oMW+bZyQpMY9pQgoDkOrEARpOg4Tm4lLkwWrYNgGimfRr6qFZG7yYpdl9o56i+rJoU2d2IrKapQ7sToWG4h5dDCEaJF2Mg5rICuCFfLh3yHmk9wfuWOX/vlbiqEh3wANoALoeAgFbzJRl72LsInAsVMoblEpJ2fG7WdU1OSdVEAAy/7BOETCoLcuxRH8AJtei01QPMTW9Q0610i1YbnlpZVHpVG7VY0tXmg1XhgduAx2FCnKgsgL3dbaB31P1g2yL9I1Kbg42fQUTXg3Yc0LUtK1AxtLxbUsL37cNiMQCdPDFe5uYxNkCDlTAV27DduV1RajVsMwyDfZuv3/RxnxA6NiWgwiyCQzDhRw6th0Y8jnMI8dp3YedW4vW9dygpdVUIDVeX3Y1nKtRNu28hZUyvozEayDt8wQdghZvhWBHsTj4uS+9RMkw0ZN3fVjUSwUUswB9X2eZc2u0QDMhQ4bxuqKbS7m0zJWZawzCy9d8u3YrjuPcgIw0xrPHB0OPthzo4FbpE1NB9rotrpbLu6aCW5G0MUJlw9T26ar+upzp6eAbrpn61EWrIM7FrqAHQwF2bReaVxz2l+XlcQNXwK10nPfTyjBRN15LfFcB0rnITknfkw2Cw14IlMAA4mk/EwFqOzzTzXiD0uvL+1fi0H652EAOyL9DFeB8xvJ79fqVpmxmHXGydtx50jrPUBtNPZazNmvX2DYcjyh/rvfeh8T4wDPhfXAj9wi3x5EsbmT8AG6zoO/HO4CGDbwoqg/+L8ZDpSOI+c4JFR51g2CgzktDiHH1PlJbBuCb6a3TryLh/4zQwHmII1unx144k3jBKC0Z04QSksDMaCJxFhCkfvZasClyqL3EdVE6IVFn2MViBBCi0LQRUaKdRbNxpaMkYIvRdidgWOGKY18UR7EY3oUcBRf8n7QRsStZiw9zzv2odJYJ4QSFHDPIYYwQA).

* [Installation instructions](#installation-instructions)
* [Feedback](#feedback)

## Installation instructions
_Please note: The preview is pre-release software. The features and behavior may change without notice. Please use for evaluation purposes only._

_Please read all instructions before installing._

### Installing
To install the preview:
1. Download and extract Roslyn_CSharp_8_Preview.zip [[latest 05/14/18]](https://roslyninfra.blob.core.windows.net/compilers/nonnull/Roslyn_CSharp_8_Preview_05142018.zip)
2. Close all instances of Visual Studio
3. From cmd.exe, run .\install.bat from the zip root

The script will install experimental versions of the Roslyn extensions for Visual Studio, replacing the existing Roslyn extensions.
The extensions will be installed to the default hive of Visual Studio.

_The extensions are supported on Visual Studio 15.5, 15.6, and 15.7 only.
Before upgrading Visual Studio to a later version, uninstall the extensions using the uninstall.bat script._

_Installing or uninstalling directly from Visual Studio (or double-clicking on the individual .vsix files) is not supported. There are dependencies between the extensions and the scripts are necessary to ensure the extensions are installed and uninstalled in order._

### Uninstalling
To uninstall the preview:
1. Close all instances of Visual Studio
2. From cmd.exe, run .\uninstall.bat from the zip root

The script will uninstall the experimental versions of the Roslyn extensions, restoring the original Roslyn extensions.

_If uninstall fails uninstalling a particular extension, re-run uninstall.exe. In some cases, it may be necessary to run uninstall.exe several times to complete all extensions._


## Feedback

Please write up your thoughts and send them to us at this Microsoft email address: [cspreview@microsoft.com](mailto:cspreview@microsoft.com).

We use email so that your feedback is a conversation between you and us at Microsoft. Community discussion is great, but can happen elsewhere. We don't want to distract from understanding what you like and don't like about this feature, and what changes you'd like to see. It is very likely that we will reply with follow-up questions.

