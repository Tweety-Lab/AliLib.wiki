AliLib uses a combination of Roslyn Analyzers and MSBuild targets to provide first-class mod support integrated right into your `.csproj`. The following is a list of all currently implemented properties.

# `<ModPath>`
The `<ModPath>` property tells AliLib where your mod folder is located. It uses this information to automatically output your Mod's assembly as well as any Exported Strings included in your mod.
```xml
<PropertyGroup>
   <ModPath>$(ProjectDir)..\..\Mods\AliLibTest</ModPath>
</PropertyGroup>
```

`<ModPath>` is a **required** property. Your `.csproj` needs it for AliLib to function.

# `<AliLibLinkage>`
The `<AliLibLinkage>` property defines how AliLib will link to your mod. There are 3 modes for linking:

## `dynamic` (default)
In dynamic linkage mode, AliLib will copy `AliLib.Core.dll` to your mod folder.

## `static` (WIP)
In static linkage mode, AliLib will build the source code of `AliLib.Core` directly into your mods assembly.

## `none`
When no linkage mode is active, AliLib won't take any steps to link to the core library. This is useful if you're modding an existing AliLib mod that already distributes the assemblies and can rely on `AliLib.Core` being available at runtime.

```xml
<PropertyGroup>
	<AliLibLinkage>dynamic</AliLibLinkage>
</PropertyGroup>
```
