The unit tests of **mlmath.lib**, the Magic Lantern Math Library, are in the "_math\win32\test_" directory of [mle-core-math](https://github.com/magic-lantern-studio/mle-core-math). They use [Google Test](https://github.com/google/googletest) and run on 64-bit Windows 11. For the Linux platform, see [Linux Unit Tests](Linux-Unit-Tests).

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests are built into one program, _mlmathTest.exe_, which is linked with Google Test and the static library, _mlmath.lib_ (Release) or _mlmathd.lib_ (Debug). The DLL builds of the library are not tested. The program is a single ctest test, `mlmath-test`, that runs every Google Test case. There are 64 cases in a Release build and 41 in a Debug build.

The tests are built with floating point scalars (`ML_FIXED_POINT=0`) and the C calling convention (`ML_CDECL`), as the library is. `MlScalar` is a `float` in the Release library, and a class in the Debug library, which is built with `ML_MATH_DEBUG=1`.

These tests are written for Windows and run in both builds. Their sources are in "_math\win32\test\mlmathtest_":

| Test suite | Cases | Source | What it checks |
|------------|------:|--------|----------------|
| `MlScalarTest` | 9 | _testMlScalarWin32.cxx_ | `MlScalar`: that the tests and the library agree on its type, conversions, arithmetic, reciprocals, functions, rounding, `mlPowInt` (with negative bases and exponents) and comparison within a tolerance |
| `MlAngleTest` | 1 | _testMlScalarWin32.cxx_ | conversions between angles, degrees and radians |
| `MlTrigTest` | 2 | _testMlScalarWin32.cxx_ | sine and cosine, and arc sine, arc cosine and arc tangent |
| `MlVector2Test` | 2 | _testMlVectorWin32.cxx_ | `MlVector2`: arithmetic, length, normalization and comparison |
| `MlVector3Test` | 7 | _testMlVectorWin32.cxx_ | `MlVector3`: arithmetic, dot and cross products, length, the zero vector, comparison, interpolation and the closest axis |
| `MlVector4Test` | 2 | _testMlVectorWin32.cxx_ | `MlVector4`: arithmetic, length, the real part, normalization and comparison |
| `MlTransformTest` | 10 | _testMlTransformWin32.cxx_ | `MlTransform`: identity and zero, copying and comparison, transpose, determinant, multiplication, inverse, multiplying vectors, applying a translation and factoring |
| `MlRotationTest` | 8 | _testMlTransformWin32.cxx_ | `MlRotation`: identity, a quarter turn, rotating one vector onto another (also an opposite one), inverse, conversion to a transform and back, scaling the angle and `slerp` |

The Release build also compiles the 23 cases of the [Linux Unit Tests](Linux-Unit-Tests), from "_math/linux/libmlmathtest/libmlmathtest_", so a change to one of them affects both platforms. They are not in the Debug build, because they treat `MlScalar` as a `float`.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| Visual Studio, with the _Desktop development with C++_ workload | 2022 or greater | building the library and the tests |
| CMake | 3.20 or greater | configuring the build, and ctest |
| Git and an internet connection | | CMake downloads Google Test 1.17.0 when it configures the build |
| Header files of [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util) | | included by the math headers, installed in "_%MLE\_ROOT%\include_" |
| **mlmath.lib** | Release or Debug | the library under test, installed in "_%MLE\_ROOT%\lib64\tools_" |

You do not need to install Google Test.

The environment variable **MLE_ROOT** names the directory where the libraries are installed. The build stops with an error if it cannot find _mlmath.lib_ or _mlmathd.lib_ in "_%MLE_ROOT%\lib64\tools_". Install mle-core-util first, then build the math library in the configuration that you want to test, with the [Windows Build Instructions](Windows-Build-Instructions). You can also build only the library that the tests use, in a _Developer PowerShell for VS 2022_, from the directory of the repository:
~~~~
> msbuild math\win32\build\msvc17\mlmath.vcxproj /p:Configuration="Tools Float Debug" /p:Platform=x64
~~~~

Use `"Tools Float Release"` for the Release library. The build installs the library and its header files into `MLE_ROOT`, over the ones that are there.

# Run the Tests Locally

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
> cmake -S math/win32/test -B build/mlmath-test -A x64
> cmake --build build/mlmath-test --config Debug --parallel 4
> ctest --test-dir build/mlmath-test -C Debug --output-on-failure
~~~~

Use `Release` in place of `Debug` for the Release library. Both can use the same build directory.

A successful run ends with:
~~~~
100% tests passed, 0 tests failed out of 1
~~~~

## Running a Subset of the Tests

ctest runs _mlmathTest.exe_ as one test. To run some of the cases, or to see each case in the output, run it from the build directory with a Google Test filter:
~~~~
> cd build\mlmath-test
> .\Debug\mlmathTest.exe --gtest_list_tests
> .\Debug\mlmathTest.exe --gtest_filter='MlRotationTest.*'
~~~~

# Continuous Integration

The [Unit Tests (Windows 11)](https://github.com/magic-lantern-studio/mle-core-math/actions/workflows/unit-tests-windows-11.yml) workflow runs the tests after the [Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-core-math/actions/workflows/continuous-integration-windows-msvc17.yml) workflow succeeds on the master branch, for the same commit (it can also be started by hand). It downloads the libraries that the build made (the artifacts `mle-core-math-windows-Debug` and `mle-core-math-windows-Release`) into `MLE_ROOT`, builds the tests and runs ctest, as in [Using CMake](#using-cmake). See also [Continuous Integration](Continuous-Integration).

It tests both Debug and Release on two GitHub runners:

| Runner | System | How the x64 tests run |
|--------|--------|-----------------------|
| `windows-11-arm` | Windows 11 on Arm | emulated by Windows |
| `windows-2022` | Windows Server 2022 | natively |

The standard Windows 11 runners of GitHub are Arm only, so the tests also run natively on Windows Server 2022.
