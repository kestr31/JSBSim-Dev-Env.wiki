> The example code is based on the [snippet of README.md](https://github.com/JSBSim-Team/jsbsim?tab=readme-ov-file#using-the-c-api) from the GitHub [JSBSim-Team/jsbsim](https://github.com/JSBSim-Team/jsbsim) repository.

## 1. Linux

### 1.1. Pre-requisites

- The pre-requisites for using JSBSim API is the same as the JSBSim project build.
- Also, you have to build JSBSim prior to this document.
- Please refer to the document ["Building JSBSim"](https://github.com/kestr31/JSBSim-Dev-Env/wiki/Building-JSBSim) for details.

### 1.2. Build Exxample

- Create a new workspace and create `run.cpp` with follwing content:

```cpp
#include <FGFDMExec.h>

int main(int argc, char **argv)
{
  JSBSim::FGFDMExec FDMExec;
  FDMExec.LoadScript(SGPath("scripts/c1723.xml"));
  // FDMExec.LoadScript(SGPath(argv[1]));
  FDMExec.RunIC();
  bool result = true;
  while (result)
  {
    result = FDMExec.Run();
    FDMExec.SetPropertyValue("fcs/elevator-cmd-norm", 0.2);
    std::cout << "Current Elevator Position: " << FDMExec.GetPropertyValue("fcs/elevator-cmd-norm") << std::endl;
  };
}
```

- Then, run following command to build the code.
- Set `<DIRECTORY_TO_THE_JSBSIM_REPO>` based on your environment.
- After build, you can find a built binary `run`.

```bash
g++ -o run run.cpp -I<DIRECTORY_TO_THE_JSBSIM_REPO>/build/src -L<DIRECTORY_TO_THE_JSBSIM_REPO>/build/src -lJSBSim
# EXAMPLE COMMAND:
# g++ -o run run.cpp -I/home/user/workspace/jsbsim/build/src -L/home/user/workspace/jsbsim/build/src -lJSBSim
```

### 1.3. Test Run

- Copy following directories and files from the JSBSim to the directory where `run.exe` is located.
  - `aircraft`
  - `engine`
  - `scripts`
  - `systems`
- Then, run the test script as following:

```bash
LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:<DIRECTORY_TO_THE_JSBSIM_REPO>/build/src ./run
# EXAMPLE COMMAND:
# LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:<DIRECTORY_TO_THE_JSBSIM_REPO>/build/src ./run
# IN CASE YOU USED SGPath(argv[1]) AS AN INPUT
# LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:<DIRECTORY_TO_THE_JSBSIM_REPO>/build/src ./run scripts/c1723.xml
```

## 2. Windows

### 2.1. Pre-requisites

- The pre-requisites for using JSBSim API is the same as the JSBSim project build.
- Also, you have to build JSBSim prior to this document.
- Please refer to the document ["Building JSBSim"](https://github.com/kestr31/JSBSim-Dev-Env/wiki/Building-JSBSim) for details.

### 2.2. Build Example

- Create a new workspace and create `run.cpp` with follwing content:

```cpp
#include <FGFDMExec.h>
#pragma comment(lib,"JSBSim.lib") 

int main(int argc, char **argv)
{
  JSBSim::FGFDMExec FDMExec;
  FDMExec.LoadScript(SGPath("scripts/c1723.xml"));
  // FDMExec.LoadScript(SGPath(argv[1]));
  FDMExec.RunIC();
  bool result = true;
  while (result)
  {
    result = FDMExec.Run();
    FDMExec.SetPropertyValue("fcs/elevator-cmd-norm", 0.2);
    std::cout << "Current Elevator Position: " << FDMExec.GetPropertyValue("fcs/elevator-cmd-norm") << std::endl;
  };
}
```

- Open the project directory on the Visual Studio Code (VSCode).
- Then, enter following keys to create `tasks.json` for build definition:
  - `F1` - `Tasks: Configure Task` - `Create tasks.json file from template` - `Others`
- On `tasks.json`, paste following content:
  - **Specific directories will vary based on your development environment configuration.**
  - **Make sure to modify it to fit your environment.**

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "type": "shell",
            "label": "cl.exe build active file",
            "command": "C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.40.33807/bin/Hostx64/x64/cl.exe",
            "args": [
                "/Zi",
                "/EHsc",
                "/Fe:",
                "${fileDirname}\\${fileBasenameNoExtension}.exe",
                "${file}",
                "/I",
                "C:/Program Files (x86)/Windows Kits/10/Include/10.0.22621.0/ucrt",
                "/I",
                "C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.40.33807/include",
                "/I",
                "<DIRECTORY_TO_THE_JSBSIM_REPOSITORY>/src",
                "/link",
                "/LIBPATH:C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.40.33807/lib/x64",
                "/LIBPATH:C:/Program Files (x86)/Windows Kits/10/Lib/10.0.22621.0/um/x64",
                "/LIBPATH:C:/Program Files (x86)/Windows Kits/10/Lib/10.0.22621.0/ucrt/x64",
                "/LIBPATH:<DIRECTORY_TO_THE_JSBSIM_REPOSITORY>/build/src/Release"
            ],
            "problemMatcher": [
                "$msCompile"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

- Then, set focus to the `run.cpp` on the editor.
- Press following keys to build the code.
  - `Ctrl` + `Shift` + `Build`
- After build, you can find a built binary `run.exe`.

### 2.3. Test Run

- Copy following directories and files from the JSBSim to the directory where `run.exe` is located.
  - `aircraft`
  - `engine`
  - `scripts`
  - `systems`
  - `JSBSim.dll`
- Then, run the test script as following:

```bash
.\run.exe
# IN CASE YOU USED SGPath(argv[1]) AS AN INPUT
# .\run.exe scripts\c1723.xml
```

## 3. API Reference

- About the JSBSim API Reference, please refer to the following documentations:
  - [JSBSim C++ API documentation](https://jsbsim-team.github.io/jsbsim/)
  - [JSBSim Reference Manual (Page 152 - 155)](https://jsbsim.sourceforge.net/JSBSimReferenceManual.pdf#page=152)