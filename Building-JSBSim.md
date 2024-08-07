## 1. Linux

> This document is based on the case of `Ubuntu 22.04`. Commands may vary based on the distribution you use.

### 1.1. Build Pre-requisites

- You need following packages to build JSBSim 
  - `build-essential`
  - `cmake`
  - `git`
- You can install theses by following command:

```bash
sudo apt update
sudo apt install build-essential cmake git
```

### 1.2. Project Build

- Clone the JSBSim repository of the latest stable release.

```bash
git clone https://github.com/JSBSim-Team/jsbsim.git -b 1.2.0
```

- Then, run following commands to build the JSBSim.

```bash
cmake -DBUILD_SHARED_LIBS=ON -S jsbsim -B jsbsim/build
make -C jsbsim/build
```

- Built libraries and binaries will be placed to the directory `build\src` under the JSBSim repository.

## 2. Windows

> This document uses Visual Studio Code for building JSBSim.

### 2.1. Build Pre-requisites

- You have to install following pre-requisites prior to the JSBSim build on Windows.
  - `Microsoft Visual Studio 2022 Community Edition`.
    - Must have Windows SDK installed by the installer.
  - `Microsoft Visual Studio Code` (`VSCode`).
    - Also install `C/C++` extension and `CMake Tools` extension.
  - `Git`.
- You can install theses by following command:
  - Run the command on the `Windows Terminal` attached to the `PowerShell` with **administrator privilege**.
  - For Visual Studio components and Visual Studio Code extensions, you have to install them manually.

```powershell
winget install -e --id Microsoft.VisualStudio.2022.Community
winget install -e --id Microsoft.VisualStudioCode
winget install -e --id Git.Git
```

### 2.2. Build Environment Configuration

- First, clone the JSBSim repository of the latest stable release.
- Then, move to the cloned repository and open the VSCode there.

```powershell
git clone https://github.com/JSBSim-Team/jsbsim.git -b 1.2.0
cd jsbsim
code .
```

- You first have to configure the CMake project on the VSCode.
- Set build configuration with following commands:
  - `File` - `Preferences` - `Settings` - `cmake.configureArgs` - `Workspace` - `-DBUILD_SHARED_LIBS=ON`
  - `F1` - `>CMake: Select Kit` - `Visual Studio Community 2022 Release - amd64`
  - `F1` - `>CMake: Select Variant` - `Release`
- Then, run following to configure CMake project:
  - `F1` - `>CMake: Configure`
  - This will run following command automatically to configure CMake project:

```powershell
"C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe" -DCMAKE_EXPORT_COMPILE_COMMANDS:BOOL=TRUE -DBUILD_SHARED_LIBS=ON --no-warn-unused-cli -SC:<DIRECTORY_TO_jsbsim_REPO> -Bc:<DIRECTORY_TO_jsbsim_BUILD> -G "Visual Studio 17 2022" -T host=x64 -A win64
```

### 2.3. Project Build

- Select following on VSCode to perform the build:
  - `F1` - `CMake: Build`
  - This will run following command automatically to configure CMake project:

```powershell
"C:\Program Files\Microsoft Visual Studio\2022\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe" --build c:/Users/merlin/Documents/gitcodes/jsbsim/build --config Release --target clean -j 34 --
```

- Built libraries and binaries will be placed to the directory `build\src\Release` under the JSBSim repository.