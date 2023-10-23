## Concept

### Summary

Here you will find some new features of Visual Studio Enterprise 2022 17.7.5 . For complete feature list, please visit [Microsoft Release Notes](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-notes#17.7.5)

### Detailed Overview

**Summary of What's New in this Release**

- This fixes an issue where the configuration that was selected in previous Visual Studio sessions wasn't being restored.
- The CMake cache no longer generates automatically when "Never run configure step automatically" is selected in the settings.
- Fixed C++ modules bugs and added several modules throughput improvements. When using LTCG (/GL), in certain rare cases, the compiler could fail to realize that a global variable might be modified during program execution and instead incorrectly conclude it's constant, and improperly propagate it's initial value to locations where the global variable is used.
- Updates .NET 7 MAUI to SR8. Fixes an issue where MAUI apps cannot compile with Xcode 15 when Linker was disabled. For full release notes
- ...

In 17.7.5 build Microsoft solved these problems from Developer Community:

- [document outline function so slow](https://developercommunity.visualstudio.com/t/document-outline-function-so-slow/10201114)
- ["Format on Save" extension no longer works as of VS 17.7](https://developercommunity.visualstudio.com/t/Format-on-Save-extension-no-longer-wor/10448305)
- ...

### Example

Here you can see some examples that solved in 17.7.5:

- ![Build hangs for ASP.NET Core project when using Visual Studio 2022](https://github.com/tarafdarmansour/Getting-Started-as-User-Assistance-Developer/blob/master/Build%20hangs%20for%20ASP.NET%20Core%20project%20when%20using%20Visual%20Studio%202022.png)

- ![Document outline function so slow.](https://github.com/tarafdarmansour/Getting-Started-as-User-Assistance-Developer/blob/master/document%20outline%20function%20so%20slow.png)
