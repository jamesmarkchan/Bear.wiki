notes to configure a basic rest cmd interface on default port 30010

# environment setup

## unreal engine 5.4.4

normal install from epic games

## visual studio community 2022

Install with [visual studio 2022 community bootstrapper](https://aka.ms/vs/17/release/vs_community.exe) from microsoft. 

The default community installer will only provide community 2026.

workloads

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
- verify: add the following: Modify `.Build.cs`
    ```
    PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore",
                "RemoteControl", "AssetRegistry", "RemoteControlPreset" });
    ```
- open sln file and build project > verify builds
- run debug version
- Editor > Edit > Plugins > Search "Remote Control"
    - Select Remote Control API
    - Remote Control Web Interface (verify if needed)
        <img width="1230" height="708" alt="image" src="https://github.com/user-attachments/assets/2acb5fc6-8bae-4947-8899-22b95ccae2ac" />
    - restart
- build in visual studio and launch game
- clone the Bear project and run `python/highres.py`
    ```
    cd python
    python highres.py
    ```

    <img width="550" height="71" alt="image" src="https://github.com/user-attachments/assets/2698ea3d-d7ec-4a85-9006-14e11ddcb227" />

    file will be created in `Saved/Screenshots`

    <img width="756" height="466" alt="image" src="https://github.com/user-attachments/assets/b45ad7e8-00d9-4971-93d7-4bb0dabf7297" />
