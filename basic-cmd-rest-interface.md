notes to configure a basic rest cmd interface on default port 30010

# environment setup

## unreal engine 5.4.4

normal install from epic games. 

RCWI requires node.js but not basic rest endpoints

Note: After enabling the Remote Control Web Interface plugin node 24.11.1 appears to be packaged here:

`C:\Program Files\Epic Games\UE_5.4\Engine\Plugins\VirtualProduction\RemoteControlWebInterface\WebApp\Node-v16.17.0`

## visual studio community 2022

The default community installer will only provide the current visual studio community 2026. For unreal engine 5.4.4 integration we need to install with [visual studio 2022 community bootstrapper](https://aka.ms/vs/17/release/vs_community.exe) from microsoft. 

workloads to install/upgrade:

.NET desktop development
Game development w c++
Windows 11 SDK
Unreal Engine Installer
Desktop development w c++
individual components:

.NET 6.0 Runtime
.NET SDK
critical msvc version fix

MSVC v143 - VS 2022 C++ x64/x86 build tools (v14.38-17.8)

## python 3

python 3 was used in this environment

# create project and configure

- create sim c++ project in unreal named `<MyProject>`
- R. click the `.uproject` > Show more options > Generate Visual Studio project files
- open `MyProject.sln` file and build project > verify successful build
- run debug version
- Editor > Edit > Plugins > Search "Remote Control"
    - Select Remote Control API
        <img width="902" height="103" alt="image" src="https://github.com/user-attachments/assets/a410e19d-40dd-4549-b5e6-09c43debe0f4" />
    - restart
- unreal remote control should now be working

# launch test unreal instance from this Bear project

- clone this repo
- launch the sln file
- build solution
- use green play button in visual studio to launch unreal editor

# test against a running instance

- clone the Bear project and run `python/highres.py`
    ```
    cd python
    python highres.py
    ```

    <img width="550" height="71" alt="image" src="https://github.com/user-attachments/assets/2698ea3d-d7ec-4a85-9006-14e11ddcb227" />

    file will be created in `Saved/Screenshots`

    <img width="756" height="466" alt="image" src="https://github.com/user-attachments/assets/b45ad7e8-00d9-4971-93d7-4bb0dabf7297" />
