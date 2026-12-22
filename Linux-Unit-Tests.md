The unit tests of **libmlmath**, the Magic Lantern Math Library, are in the "_math/linux/libmlmathtest_" directory of [mle-core-math](https://github.com/magic-lantern-studio/mle-core-math). They use [Google Test](https://github.com/google/googletest) and run on the Linux platform.

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The tests are built into a shared library, _libmlmathtest_, which the test runner, _exampleProgram_, loads together with Google Test and _libmlmath_. The runner is a single ctest test, `libmlmath-test`, that runs every Google Test case. There are 23 cases, the same in a Release and in a Debug build. The tests are built with floating point scalars (`ML_FIXED_POINT=0`).

| Test suite | Cases | Source | What it checks |
|------------|------:|--------|----------------|
| `MlVector2Test` | 2 | _testMlVector2.cxx_ | `MlVector2`: the default constructor, and the constructor from the two components |
| `MlVector3Test` | 1 | _testMlVector3.cxx_ | `MlVector3`: the default constructor |
| `MlVector4Test` | 1 | _testMlVector4.cxx_ | `MlVector4`: the default constructor |
| `MlRotationTest` | 4 | _testMlRotation.cxx_ | `MlRotation`: the default constructor; reading back a quaternion as its four components, as an array, as an axis and an angle, and as a transform; and multiplying a rotation by a rotation about the Y axis, which is given as four components (`Multiplication1`) and as an axis and an angle (`Multiplication2`), against the expected quaternion |
| `MlTransformTest` | 15 | _testMlTransform.cxx_ | `MlTransform`: the default constructor, and the constructors from the elements, from a 4 by 3 array and from a 4 by 4 array; making and getting the identity; the determinant; setting a uniform scale, a non-uniform scale and a scale only; setting a translation, and a translation only; setting a rotation, and a rotation only; and the elements of the identity transform (`Factor`) |

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.10 or greater | configuring the build, and ctest |
| Google Test | | the test framework (`libgtest-dev` on Ubuntu) |
| POSIX threads | | linked by the runner (part of the C library on Linux) |
| **libmlmath** and its headers | Release or Debug | the library under test, installed in "_$MLE\_ROOT/lib_" and "_$MLE\_ROOT/include_" |

On Ubuntu, install the tools and Google Test with:
~~~~
$ sudo apt-get install build-essential cmake libgtest-dev
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where _libmlmath_ is installed. If it is not set, the build uses "_/opt/MagicLantern_". The build stops with an error if it cannot find _libmlmath_ (or _libmlmathd_) in "_$MLE_ROOT/lib_". Build and install it first, with the [CMake Build Instructions](CMake-Build-Instructions), in the build type that you want to test:
~~~~
$ cd $MLE_HOME/Core/math/linux
$ cmake -Hlibmlmath -Blibmlmath_debug -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cd libmlmath_debug && make && make install
~~~~

# Run the Tests Locally

The tests are built in a build directory of their own. The build type of the tests chooses the library that they are linked with: a Release build is linked with _libmlmath_, and a Debug build with _libmlmathd_ (each falls back on the other if its own is not installed).

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env:
~~~~
$ make -f Makefile.tests libmlmath-test          # build, in Release and Debug
$ make -f Makefile.tests libmlmath-test_check    # build and run, in Release and Debug
$ make -f Makefile.tests libmlmath-test_clobber  # remove the build folders
~~~~

Use the `_release` and `_debug` variants of a target (`libmlmath-test_check_release`) to run only one of the builds. The build folders, "_libmlmathtest\_release_" and "_libmlmathtest\_debug_", are made in "_$MLE\_HOME/Core/math/linux_".

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
$ cmake -S math/linux/libmlmathtest -B build/libmlmath-test \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/libmlmath-test --parallel 4
$ ctest --test-dir build/libmlmath-test --output-on-failure
~~~~

Use `-DCMAKE_BUILD_TYPE=Release` for the Release libraries. The `-S` and `-B` options need CMake 3.13, and `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). If Google Test is not installed in a standard place, add its directory to `CMAKE_PREFIX_PATH` (separate the directories with a semicolon).

A successful run ends with:
~~~~
100% tests passed, 0 tests failed out of 1
~~~~

## Running a Subset of the Tests

ctest runs the whole runner as one test. To run some of the cases, or to see each case in the output, run _exampleProgram_ from the build directory with a Google Test filter. It must be able to find _libmlmath_:
~~~~
$ cd build/libmlmath-test
$ LD_LIBRARY_PATH=$MLE_ROOT/lib ./exampleProgram --gtest_list_tests
$ LD_LIBRARY_PATH=$MLE_ROOT/lib ./exampleProgram --gtest_filter='MlRotationTest.*'
~~~~

# Continuous Integration

The [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-math/actions/workflows/unit-tests-ubuntu-24.04.yml) workflow runs the tests after the [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-math/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds, for the same commit (it can also be started by hand). It installs `build-essential`, `cmake` and `libgtest-dev`, downloads the Debug _libmlmath_ that the build made (the artifact `mle-core-math-ubuntu-24.04-Debug`) into `MLE_ROOT`, builds the tests in Debug and runs ctest with `--output-on-failure --verbose`, as in [Using CMake](#using-cmake). See also [Continuous Integration](Continuous-Integration). For Windows 11, see [Windows Unit Tests](Windows-Unit-Tests).
