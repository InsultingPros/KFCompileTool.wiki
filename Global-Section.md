This is the most important section, it contains paths to your mod's source files and/or compilation directory. Make sure to fill in all paths according to the detailed descriptions below.

```ini
[Global]
mutatorName=BitCore
dir_Compile=D:\Games\KF Dedicated Server
dir_MoveTo=D:\Games\SteamLibrary\steamapps\common\KillingFloor
dir_ReleaseOutput=C:\Users\Pepe User\Desktop\Mutators
dir_Classes=D:\Documents\Killing Floor Archive\03. Projects\Mods
```

## mutatorName

Name of the mod to compile, matching the package, binary, or *.u file name.

The default value must match a [[section|Mod-Section]] in the config file. If no command-line argument is given, the tool builds the project with this name, but you can override it by specifying a different name as a command-line argument:

```bash
.\kf_compile_tool.exe MyAnotherModThatIsNotBitCore
```

## dir_Compile

Path to the root directory used for compilation.

This must be either a Killing Floor 1 client with the [SDK](https://steamdb.info/app/1260/info/) installed or a dedicated server with `ucc.exe` available ([Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3053854807)). The tool uses `ucc.exe` from this directory to compile scripts.

## dir_MoveTo

Optional path to a Killing Floor client or dedicated server directory.

If set, compiled files will be moved into its `/System` subfolder. If not needed, set the mod's [[bMoveFiles|Mod-Section#bMoveFiles]] to `False`.

## dir_ReleaseOutput

Path to the directory where release packages are created.

Each mod will be placed in its own folder with ready-to-publish files (`System`, `Redirect`, and a packaged `.zip`). If the directory requires elevated permissions (e.g., `C:\`), create it manually.

```text
<dir_ReleaseOutput>
├── 📁 BitCore.zip
│   ├── 📁 System
│   │   ├── 📄 int
│   │   ├── 📄 u
│   │   └── 📄 ucl
│   ├── 📁 Redirect
│   │   └── 📄 uz2
│   └── 📦 BitCore.zip (with all ^ files)
└── .. your other other mods
```

If not needed, set the mod's [[bMakeRelease|Mod-Section#bMakeRelease]] to `False`.

## dir_Classes

Directory containing your UnrealScript project sources.

In most cases this is the same as [dir_Compile](#dir_compile), but you may place your mod sources in a different directory. The tool matches subfolder names against [[mod section' names|Mod-Section]] to locate the projects.

```txt
<dir_Compile>
└── 📁 Somewhere in a different place
..
<dir_Classes>
├── 📁 MyShinyPreciousMutator
│   └── 📁 Classes
│       └── 📄 MyMutator.uc
└── 📁 YetAnotherPotatoMutator
    └── 📁 Classes
        ├── 📄 MainMutator.uc
        ├── 📄 BaseWeapon.uc
        ├── 📄 CoolWeapon.uc
        ├── 📄 LameWeapon.uc
        ├── 📄 BaseZed.uc
        ├── 📄 UltraClot.uc
        └── 📄 MegaCrawler.uc
```
