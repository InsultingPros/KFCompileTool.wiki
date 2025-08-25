Allows you to describe how to compile each individual mod.

```ini
[BitCore]
EditPackages=BitCore
bICompileOutsideofKF=True
bAltDirectories=False
bMoveFiles=False
bCreateINT=True
bMakeRedirect=True
bMakeRelease=True
```

You can have as many mod sections as you want.

## EditPackages

Name of your mod/package, matches with the section name if you don't depend on any mod.

If you depend on other mods, you need to add them all at once separated with comma:

```ini
EditPackages=MyModParent1,MyModParent2,MyMod
```

## bICompileOutsideofKF

### `True`

- Will look for the source files in [[dir_Compile|Global-Section#dir_Compile]].
- If found - process everything and close without side effects.

### `False`

- Will look for the source files in [[dir_Classes|Global-Section#dir_Classes]] instead.
- Copy the mod folder to [[dir_Compile|Global-Section#dir_Compile]].
- Process everything.
- Delete copied files, to keep everything clean.

> [!WARNING]
> If you have a duplicate mod folder in Global-Section#dir_Compile, conflict resolver will suggest you to decide what to do with this duplicate:
>
> - delete it, and copy sources from where it's intended to be.
> - leave it, and use for compilation. It also won't be automatically cleaned up upon operation end.

## bAltDirectories

### `False`

Unreal's default way of organizing and storing source files. Here is an [example](https://github.com/InsultingPros/TEMPLATE_KF1_MOD_CLASSIC).

### `True`

Set this flag to `True` to use an alternative directory style for your source files. Create **sources** directory instead of **Classes** to contain your script files. And you can also add as many subdirectories as you want, to organize your files:

```txt
📁 MyComplexProject
└── 📁 sources
    ├── 📄 MainMutator.uc
    ├── 📁 weapons
    │   ├── 📄 BaseWeapon.uc
    │   ├── 📄 CoolWeapon.uc
    │   └── 📄 LameWeapon.uc
    └── 📁 enemies
        ├── 📄 BaseZed.uc
        ├── 📄 UltraClot.uc
        └── 📄 MegaCrawler.uc
```

You can check [TEMPLATE_KF1_MOD_ADVANCED](https://github.com/InsultingPros/TEMPLATE_KF1_MOD_ADVANCED) as an example.

## bMoveFiles

If `True` will copy compiled files to [[dir_MoveTo|Global-Section#dir_MoveTo]].

## bMakeRelease

If `True` will create a release folder in [[dir_ReleaseOutput|Global-Section#dir_ReleaseOutput]].

## bCreateINT

If `True` will automatically create localization (*.int) files.

## bMakeRedirect

If `True` will automatically compress compiled files (*.uz2 for redirect purposes).
