The _**libmlmath**_ Magic Lantern Math Library may now be built using CMake.

>[!Note]
> This is now the preferred way to build _libmlmath_. The autoconf process will soon be deprecated (TBD).

# Dependencies

* CMake version 3.10 or greater

# Run CMake

To generate a build environment with UNIX Makefiles do the following:

~~~~~
cd $MLE_HOME/Core/math/linux
cmake -Hlibmlmath -Blibmlmath_release -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

>[!Note]
> To make a Debug version of the build, use **-DCMAKE_BUILD_TYPE=Debug**. You may also wish to use a -B <path-to-build> that is more informative (i.e. -Blibmlmath_debug).

## Eclipse IDE Support

Project files for the Eclipse IDE can be generated using cmake. Replace the above -G option with **-G "Eclipse CDT4 - Unix Makefiles"**. For example

~~~~~
cmake -Hlibmlmath -Blibmlmath_release -G "Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will generate _.project_ and _.cproject_ files for the Eclipse IDE. To use, import the Eclipse project now located in the _build_release_ directory. If successful you should see the following project in the "Project Explorer":

TBD - insert image here

# Build libmlmath

Build the Magic Lantern Runtime library, **libmlmath.so**:

~~~~~~
cd libmlmath_release
make
~~~~~~

# Install libmlmath

To install the library, header files and documentation, do the following:

~~~~~
make install
~~~~~

The library will be installed in _$MLE_ROOT/lib_. The header files will be installed in the _$MLE_ROOT/include/mle_ directory. HTML pages are populated in the _$MLE_ROOT/doc/core/html_ directory. The manual pages are installed into _$MLE_ROOT/doc/core/man_.

>[!Note]
> To uninstall the library and headers files, run "_make uninstall"_.

# Resources

* [How to configure a C/C++ project with Eclipse and CMake](https://jvgomez.github.io/pages/how-to-configure-a-cc-project-with-eclipse-and-cmake.html)