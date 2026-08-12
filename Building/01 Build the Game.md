# Building

## Requirements

| Name | Version | Description |
| :---: | :---: | :--- |
| Haxe | 4.3.2+ | **Required** for compiling the game |
| PowerShell | Core (6+) | **Required only** if you will use the scripts! PowerShell Core is multiplatform and not only for Windows anymore |

## Environment Setup

**Windows**:
Install **Microsoft Visual Studio 16 (2019)** or newer with **Desktop development with C++** workload enabled:
 - Windows 10 SDK (`10.0.19041` or higher)
 - MSVC v142 - VS 2019 C++ x64/x86 build tools (latest)

**Linux**:
Run the Lime setup command on the terminal to install the nescessary libraries:
```
haxelib run lime setup linux
```

## Script Usage

There are 2 ways on how to use the build script:

### Double Click

1. Navigate to the `_project/build` folder
2. Double click `build.ps1` file (NOTE: You need `PowerShell Core 7.0` to run it!)
3. Done! The script will ask for necessary inputs.

> [!TIP]
> Run `setup.ps1` first if this is your first time configuring the project!

### Using PowerShell Terminal

1. Open a PowerShell (Core) terminal
2. Navigate to the project folder:
```powershell
  Set-Location "path/to/ASTHE"
```
3. Run the script
```powershell
. "./_project/build/build.ps1"
```

### Script Parameters:
 - `-Platform`: Target platform, Default: `cpp` (Windows, Linux, MacOS) or Hashlink (`hl`)
 - `-Action`: Lime action (e.g. `build`, `run`, `clean`...), Default: `build`
 - `-BuildType`: Type of build (`release`, `debug`, or `final`), default: `release`
 - `-BuildFlags`: Additional build flags to pass to Lime compiler
 - `-Is32Bits`: Whether to build for 32 bits (No arguments needed)


## Useful Tips & Extras
 - **Auto-Recompile**: You can pass "-watch" in the -BuildFlags argument to automatically recompile the game whenever a source file changes:
```powershell
.\_project\build\build.ps1 -BuildFlags "-watch"
```
(Note: The script will keep running in this mode. Press `CTRL + C` or `CMD + C` to stop it).

 - **Localization**: Feel free to translate the PowerShell scripts! They were designed with localization in mind.