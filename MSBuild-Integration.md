# MSBuild Integration
AliLib uses a combination of Roslyn Analyzers and MSBuild targets to provide first-class mod support integrated right into your `.csproj`. The following is a list of all currently implemented properties.

## `<ModPath>`
The `<ModPath>` property tells AliLib where your mod folder is located. It uses this information to automatically output your Mod's assembly as well as any Exported Strings included in your mod.
```xml
<PropertyGroup>
   <ModPath>$(ProjectDir)..\..\Mods\AliLibTest</ModPath>
</PropertyGroup>
```

`<ModPath>` is a **required** property. Your `.csproj` needs it for AliLib to function.