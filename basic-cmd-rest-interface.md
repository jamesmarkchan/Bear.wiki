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
- run debug version, this launches a debug instance of the editor
- Editor > Edit > Plugins > Search "Remote Control"
    - Select Remote Control API
        
        <img width="902" height="103" alt="image" src="https://github.com/user-attachments/assets/a410e19d-40dd-4549-b5e6-09c43debe0f4" />
    - restart
- unreal remote control should now be working

# launch test unreal instance from this Bear project

- clone this repo
- launch the `Bear.uproject` file
- It will prompt you to build the Bear module > select Yes
    
    <img width="437" height="223" alt="image" src="https://github.com/user-attachments/assets/b720abcd-6ad7-4339-9ab2-4d55efee8639" />
    
- The `Binaries` will be created and the editor will launch
    
    <img width="1056" height="602" alt="image" src="https://github.com/user-attachments/assets/a15720d0-f8c1-4767-8b57-a9a41399cbe4" />
    
# test against a running instance

- if not already done clone the Bear project and run `python/highres.py`
    ```
    cd python
    python highres.py
    ```
    
    <img width="550" height="71" alt="image" src="https://github.com/user-attachments/assets/2698ea3d-d7ec-4a85-9006-14e11ddcb227" />
    
- Click on the unreal editor window, a window should popup on the bottom right indicating a screenshot was created in `Saved/Screenshots`
    
    <img width="390" height="141" alt="image" src="https://github.com/user-attachments/assets/f4ef6731-6e2a-43e5-b463-fb45b4e2a477" />
    
    in vs code
    
    <img width="756" height="466" alt="image" src="https://github.com/user-attachments/assets/b45ad7e8-00d9-4971-93d7-4bb0dabf7297" />
    