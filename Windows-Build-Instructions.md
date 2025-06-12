The mlmath.lib Magic Lantern Math Library may be built using Visual Studio 2022.

These instructions build the Core math libraries for the Magic Lantern Studio SDK and tools.

# Dependencies

The following dependencies are required to build these libraries:

* [Environment Variables](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-using-Microsoft-Visual-Studio#environment-variables)

# Visual Studio Build Instructions

These instructions build the Core math libraries for the Magic Lantern Studio tools and the Magic Lantern Rehearsal Player. 

  * Visual Studio 2022 Solution: _"$MLE_HOME\Core\math\win32\build\msvc17\mlmath.sln"_
  * Visual Studio 2017 Solution: _"$MLE_HOME\Core\math\win32\build\msvc15\mlmath.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"$MLE_HOME\Core\math\win32\build\msvc10\mlmath.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"$MLE_HOME\Core\math\win32\build\msvc8\mlmath.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"$MLE_HOME\Core\math\win32\build\msvc6\mlmath.dsw"_ (**Obsolete**) 

The library components that are built for the Magic Lantern SDK (BRender Target Platform) include 

> [!Note]
> The _BRender_ platform has been deprecated. However, the stdcall calling convention may still be built.

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlmath.lib**_ | _"$MLE_ROOT\lib64\runtime\stdcall"_ | Magic Lantern SDK (Floating-point Release) 
_**mlmathd.lib**_ | _"$MLE_ROOT\lib64\runtime\stdcall"_ | Magic Lantern SDK (Floating-point Debug) 
_**mlfmath.lib**_ | _"$MLE_ROOT\lib64\runtime\stdcall"_ | Magic Lantern SDK (Fixed-point Release) 
_**mlfmathd.lib**_ | _"$MLE_ROOT\lib64\runtime\stdcall"_ | Magic Lantern SDK (Fixed-point Debug) 

  
The library components that are built for the Magic Lantern Studio include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mlmath.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern Studio (Floating-point Release) 
_**mlmath.lib**_ | _"$MLE_ROOT\lib64\tools"_ | Magic Lantern Studio (Floating-point Release)
_**mlmathd.lib**_ | _"$MLE_ROOT\lib64\runtime\cdecl"_ | Magic Lantern Studio (Floating-point Debug)
_**mlmathd.lib**_ | _"$MLE_ROOT\lib64\tools"_ | Magic Lantern Studio (Floating-point Debug) 

The library components that are built for the Magic Lantern Rehearsal Player include 

Library | Directory Location | Component
------- | ------------------ | ---------
_**mlmath.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_  | Magic Lantern Studio (Floating-point Release DLL) 
_**mlmath.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio (Floating-point Release DLL Symbols) 
_**mlmathd.dll**_ | _"$MLE_ROOT\bin64\rehearsal"_ | Magic Lantern Studio (Floating-point Debug DLL)
_**mlmathd.lib**_ | _"$MLE_ROOT\lib64\rehearsal"_ | Magic Lantern Studio (Floating-point Debug DLL Symbols) 

# MSBuild Build Instructions

TBD