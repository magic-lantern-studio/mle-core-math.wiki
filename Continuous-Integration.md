[GitHub Actions](https://github.com/magic-lantern-studio/mle-core-math/actions) performs continuous integration for the **mle-core-math** project. The workflows are in the "_.github/workflows_" directory of the repository.

| Workflow | Runs on | When | What it does |
|----------|---------|------|--------------|
| [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-math/actions/workflows/continuous-integration-ubuntu-24.04.yml) | Ubuntu 24.04 | a push to master | builds _libmlmath_ in Release and Debug |
| [Continuous Integration Build (Windows, Visual Studio 2022)](https://github.com/magic-lantern-studio/mle-core-math/actions/workflows/continuous-integration-windows-msvc17.yml) | the latest Windows Server runner | a push to master | builds _mlmath.sln_ in Release and Debug |
| [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-core-math/actions/workflows/unit-tests-ubuntu-24.04.yml) | Ubuntu 24.04 | after the Ubuntu build of master succeeds | runs the [Linux Unit Tests](Linux-Unit-Tests) |
| [Unit Tests (Windows 11)](https://github.com/magic-lantern-studio/mle-core-math/actions/workflows/unit-tests-windows-11.yml) | Windows 11 on Arm, and Windows Server 2022 | after the Windows build of master succeeds | runs the [Windows Unit Tests](Windows-Unit-Tests) |

Each workflow can also be started by hand, with **Run workflow** on its page. None of them runs for a pull request until it is merged.

The builds use the latest [mle-core-util](https://github.com/magic-lantern-studio/mle-core-util) artifacts of the same platform and configuration.

# Download a Build

The build workflows keep what they build as artifacts. Each one holds the whole `MLE_ROOT` of the build, with the math and the utility libraries and their header files.

| Artifact | Contents |
|----------|----------|
| `mle-core-math-ubuntu-24.04-Release`, `mle-core-math-ubuntu-24.04-Debug` | _libmlmath_ for Ubuntu 24.04 |
| `mle-core-math-windows-Release` | _mlmath.lib_ and the Release DLL, _mlmath.dll_ |
| `mle-core-math-windows-Debug` | _mlmathd.lib_ and the Debug DLL, _mlmathd.dll_ |

Open a run of the build workflow and choose the artifact at the bottom of its page, or use the [GitHub CLI](https://cli.github.com). Both need you to be signed in to GitHub. For example, this downloads the latest one into the directory "_MagicLantern_":
~~~~
gh run download --repo magic-lantern-studio/mle-core-math --name mle-core-math-windows-Release --dir MagicLantern
~~~~

# AppVeyor [Deprecated]

AppVeyor performed continuous integration before GitHub Actions, and is no longer used. The packages that it deployed to the releases of [mle-ci](https://github.com/magic-lantern-studio/mle-ci/releases) are obsolete, and many have been removed. The history of its deployments can be found at https://ci.appveyor.com/project/WizzerWorks/mle-core-math/deployments.
