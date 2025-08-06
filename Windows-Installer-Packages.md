Three installer projects are available for generating MSI packages for the Windows platform.

* **mlmath_wix_package**: WIX project used to build MSI packages for Release and Debug build artifacts
* **mlmath_package** (Deprecated): Setup project used to build MSI package containing Release artifacts and header files
* **mlmath_debug_package** (Deprecated): Setup project used to build MSI package containing Debug artifacts and header files

These projects are included in the _mlmath_ Visual Studio 2022 _Solution_.

# Setup Projects for MSI Packages (Deprecated)

## Build mlmath Release Package (Deprecated)

>[!Note]
> Make sure to build the mlmath library first, using the **Debug** configuration target. Otherwise, the package builder will
> fail since it won't be able to find the build artifacts.

Build the Release package by right-clicking on the _mlmath_package_ Visual Studio 2022 project and selecting **Build**.

The Release **mlmath_package.msi** file will be found in the _%MLE_ROOT%\Core\math\win32\build\msvc17\mlumath_package\Release_ directory.

### Install mlmath Release Package

To install the _mlmath.lib_ library, use a **cmd.exe** shell and execute the following:

~~~~~
cd %MLE_HOME%\Core\math\win32\build\msvc17\mlmath_package\Release
msiexec /a "mlmath_package.msi" /qb TARGETDIR="C:\Users\marks\tmp"
~~~~~

This will install the mlmath library and header files in the TARGETDIR.

## Build mlmath Debug Package (Deprecated)

>[!Note]
> Make sure to build the mlmathd library first, using the **Debug** configuration target. Otherwise, the package builder will
> fail since it won't be able to find the build artifacts.

Build the Debug package by right-clicking on the _mlmath_debug_package_ Visual Studio 2022 project and selecting **Build**.

The Debug **mlmath_debug_package.msi** file will be found in the _%MLE_ROOT%\Core\math\win32\build\msvc17\mlutil_debug_package\Debug_ directory.

### Install mlmath Debug

To install the _mlutild.lib_ library, use a **cmd.exe** shell and execute the following:

~~~~~
cd %MLE_HOME%\Core\math\win32\build\msvc17\mlmath_debug_package\Debug
msiexec /a "mlmath_debug_package.msi" /qb TARGETDIR="C:\Users\marks\tmp"
~~~~~

This will install the mlmathd library and header files in the TARGETDIR.