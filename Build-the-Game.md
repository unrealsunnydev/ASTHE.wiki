# Building

## Requirements

| Name | Version | Recommended Version | Description |
| :---: | :---: | :--- | :---: |
| Haxe | 4.3.2+ | 4.3.7 | **Required** for compiling the game |
| [Git][git] | Any | - | **Required** for cloning the repository and to install the git versions of Haxelib's libraries |

## Environment Setup

**Windows**:
Install **Microsoft Visual Studio 16  Build Tools (2019)** or newer with these optional features enabled:
 - Windows 10 SDK (`10.0.19041` or higher)
 - MSVC v142 - VS 2019 C++ x64/x86 build tools (latest)

Optionally, you can use the PowerShell terminal to automate
the setup to you. [Read about it in this section!](#powershell-scripts-usage)

**Linux**:

After installing Haxe, run these commands on the terminal
(be sure that the working directory is the project's one!)

```
haxelib --global install hmm
haxelib --global run hmm install
haxelib run lime setup linux
```

## PowerShell Scripts Usage

Before using, please [install the Core][ps_install] edition of PowerShell,
especially version 7.0, we recommend it because PS Core has a lot of improvements and is multiplatform.

Also, if you are a translator and know how PowerShell scripting works,
feel free to translate the scripts! They were designed with localization in mind.

There are 2 ways on how to use the scripts:

### Double Click

1. Navigate to the `_project/build` folder
2. Double click the script you want to run, the one with a `.ps1` file extension.
3. Done! The script will ask for necessary inputs.

> [!NOTE]
> `util.ps1` is a helper utility script used by `setup.ps1` and `build.ps1`, please do not run it anyway.

### Using PowerShell Terminal

1. Open a PowerShell terminal
2. Navigate to the project folder:
```powershell
  Set-Location "path/to/ASTHE"
```
3. Run the script that you want to.
```powershell
. "./_project/build/scriptname.ps1"
```
- (Change `scriptname` to either `setup` or `build`!)

### Script Parameters:
Parameters are script flags used to modify an action in the script,
in our case, it customize the Platform to build, if it's for debugging or not...

These go after the call script (3rd step of `Using PowerShell Terminal`) on the terminal.

Example:
```powershell
. "./_project/build/scriptname.ps1" -Platform android
```

List:

| Parameter | Type | Options | Description | Default value |
| :--- | :---: | :---: | :---: | :---: |
| `-Platform` | Text (String) | Any Lime platform (`cpp`, `windows`, `linux`, `mac`, `android`, etc) | Target platform to compile | `cpp` (Windows, Linux, MacOS) or Hashlink (`hl`) |
| `-Action` | Text (String) | Any Lime action (e.g. `build`, `run`, `clean`...) | Defines the action for the Lime compiler | `build` |
| `-BuildType` | Text (String) | `release`, `debug`, `final` | Determines which build type the compiler will use | `release`
| `-BuildFlags` | String[] (List split by comma) | - |  Additional build flags to pass to Lime compiler | - |
| `-Is32Bits` | [Switch (No input require)][ps_switch_parameter] | - | Whether to build for 32 bits | - |

> [!TIP]
> `-Is32Bits` does not require an input because it is a [switch parameter!][ps_switch_parameter] You can just include it on the command and it will works.

## Useful Tips & Extras
 - **Auto-Recompile**: You can pass "`-watch`" in the `-BuildFlags` argument to automatically recompile the game whenever a source file changes:
```powershell
.\_project\build\build.ps1 -BuildFlags "-watch"
```

> [!NOTE]
> The script will keep running in this mode. Press `CTRL/CMD` + `C` to stop it.

<!-- Links -->
[git]: https://git-scm.com/ "Git webpage"
[ps_switch_parameter]: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_advanced_parameters?view=powershell-7.6#switch-parameters
[ps_install]: https://aka.ms/install-powershell