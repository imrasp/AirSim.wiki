### How to Use AirSim

Once AirSim is set up by following above steps, you can,

1. Go to UnrealEngine folder and start Unreal by running UnrealEngine/Engine/Binaries/Linux/UE4Editor.
2. When Unreal Engine prompts for opening or creating project, select Browse and choose AirSim/Unreal/Environments/Blocks (or your custom Unreal project).
3. If you get prompts to convert project, look for More Options or Convert-In-Place option. If you get prompted to build, chose Yes. If you get prompted to disable AirSim plugin, choose No.
4. After Unreal Editor loads, press Play button. Tip: go to 'Edit->Editor Preferences', in the 'Search' box type 'CPU' and ensure that the 'Use Less CPU when in Background' is unchecked.

***

ERRORS

```
bash: UnrealEngine/Engine/Binaries/Linux/UE4Editor.: No such file or directory
```
SOLUTION: UnrealEngine was not properly built, rebuilt it!