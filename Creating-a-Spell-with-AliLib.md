This is a tutorial for writing a simple spell using AliLib. This specific tutorial uses Visual Studio 2026 insiders.

**This is not a tutorial intended for people unfamiliar with ThunderRoad or C#!**

## Setting up AliLib
Let's start by getting a C# Project with AliLib ready. Step 1 is to create a new C# `Class Library` project.

I stored my Mod source code in `Blade & Sorcery\BladeAndSorcery_Data\StreamingAssets\MySpell` for convenience.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/264c3382-f325-4c3b-9361-70b0a55f156e" />

Now we have an empty project, let's install the required NuGet packages for AliLib.

1. `AliLib.Core` - This is the core package that holds all the code you'll actually be using
2. `AliLib.Analyzer` - This is the AliLib Roslyn Analyzer. It provides semantic checks and is also required for certain features

Once both are installed, we can move on.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/979ad54e-6dbf-4683-bf88-d0fc90810efd" />

We now have a project with AliLib *mostly* ready, the last thing we'll need to do is clarify where our Mod folder is located inside our `.csproj` using the `<ModPath>` property.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>

	<!-- Custom AliLib Properties -->
	<PropertyGroup>
		<ModPath>$(ProjectDir)..\Mods\MySpell</ModPath>
	</PropertyGroup>

  <ItemGroup>
    <PackageReference Include="AliLib.Analyzer" Version="0.1.1" />
    <PackageReference Include="AliLib.Core" Version="0.1.0" />
  </ItemGroup>

	<ItemGroup>
		<Reference Include="ThunderRoad">
			<HintPath>..\..\Managed\ThunderRoad.dll</HintPath>
		</Reference>

		<Reference Include="UnityEngine">
			<HintPath>..\..\Managed\UnityEngine.dll</HintPath>
		</Reference>

		<Reference Include="UnityEngine.CoreModule">
			<HintPath>..\..\Managed\UnityEngine.CoreModule.dll</HintPath>
		</Reference>

		<Reference Include="UnityEngine.PhysicsModule">
		  <HintPath>..\..\Managed\UnityEngine.PhysicsModule.dll</HintPath>
		</Reference>
	</ItemGroup>
</Project>
```
## Loading The Mod
We're ready to get to writing! First off, all mods need a `manifest.json`. Since this is a code-only mod, we can use AliLib's "Exported Strings" feature to write the manifest in our code.

Let's make a new `ModInfo` class and store our `manifest.json` inside.

```csharp
using AliLib.Core;

namespace MySpell
{
    public class ModInfo
    {
        [ExportedString("manifest.json")]
        public const string MySpellManifest =
@"
{
  ""Name"": ""MySpell"",
  ""Description"": ""Launch into the air!"",
  ""Author"": ""YourName"",
  ""ModVersion"": ""1.0"",
  ""GameVersion"": ""1.0.0.0"",
  ""Thumbnail"": """"
}
";
    }
}
```

When we build our project a `manifest.json` file will now be built into the Mod folder and our Mod will load successfully!

## Writing the Spell
AliLib uses the `AbilitySpell` class to define spells. For more information on them, see the [Ability Spells Features Page](https://github.com/Tweety-Lab/AliLib/wiki/Features#ability-spells).

This is the absolute basics required for a spell that is registered and appears on the spell wheel. In this example, we use the previously mentioned Exported Strings feature to write our `Spell_MySpell.json`.

```csharp
using AliLib.Core;
using AliLib.Core.Abilities;
using System;
using System.Collections.Generic;

namespace MySpell
{
    public class MySpell : AbilitySpell
    {
        [ExportedString("Spells/Spell_MySpell.json")]
        public const string MySpellJSON =
@"
{
  ""$type"": ""MySpell.MySpell, MySpell"",
  ""id"": ""MySpell"",
  ""sensitiveContent"": ""None"",
  ""sensitiveFilterBehaviour"": ""Discard"",
  ""version"": 0,
  ""groupPath"": """",
  ""gripCastHeatTransfer"": 0.0,
  ""allowCastHeat"": false,
  ""spellCastHeatPerSecond"": 0.0,
  ""castHeatRadius"": 0.0,
  ""intensityPerSkill"": 0.0,
  ""durationPerSkill"": 0.0,
  ""destroyInWater"": false,
  ""chargeEffectId"": """",
  ""readyEffectId"": """",
  ""readyMinorEffectId"": """",
  ""allowGripCast"": true,
  ""fingerEffectId"": """",
  ""doReadyHaptic"": false,
  ""chargeSpeed"": 1.0,
  ""chargeSpeedPerSkill"": 0.0,
  ""allowStaffBuff"": false,
  ""grabbedFireMaxCharge"": 0.0,
  ""endOnGrip"": false,
  ""allowCharge"": true,
  ""chargeMinHaptic"": 0.0,
  ""chargeMaxHaptic"": 0.0,
  ""handSpringMultiplier"": 1.0,
  ""handLocomotionVelocityCorrectionMultiplier"": 1.0,
  ""allowThrow"": false,
  ""throwEffectId"": """",
  ""throwMinCharge"": 0.0,
  ""allowSpray"": false,
  ""gripCastEffectId"": """",
  ""imbueEnabled"": false,
  ""wheelDisplayName"": ""My Spell"",
  ""hasOrder"": true,
  ""order"": 0,
  ""iconEffectId"": ""SpellOrbLightning"",
  ""loopMaxDuration"": 5.0,
  ""minMana"": 0.0,
  ""meshAddress"": ""Bas.Mesh.SkillTree.TierCrystal.Fire.T1"",
  ""meshSize"": 0.6,
  ""tier"": 0,
  ""allowSkill"": true,
  ""forceAllowRefund"": false,
  ""showInTree"": true,
  ""hideInSkillMenu"": false,
  ""skillTreeDisplayName"": ""My Spell"",
  ""description"": ""My awesome flinging spell."",
  ""imageAddress"": """",
  ""videoAddress"": null,
  ""buttonSpriteSheetAddress"": ""Bas.Ui.SkillTree.Icons"",
  ""buttonEnabledIconAddress"": """",
  ""buttonDisabledIconAddress"": """",
  ""orbIconAddress"": """",
  ""costOverride"": -1,
  ""isDefaultSkill"": true,
  ""primarySkillTreeId"": ""Mind"",
  ""secondarySkillTreeId"": """",
  ""isTierBlocker"": false,
  ""canSpawnAsReward"": true,
  ""allowInRouletteMode"": true,
  ""combatSkill"": true,
  ""allowOnFirstWave"": true,
  ""requiredSkills"": [],
  ""Order"": 0,
  ""IsCombinedSkill"": false
}
";

        /// <inheritdoc/>
        public override List<Ability> RegisterAbilities()
        {
            return new List<Ability>();
        }
    }
}
```

But if we open the game and use the spell, we see that nothing happens! To add some scripted functionality we can create a new `Ability` class.
```csharp
using AliLib.Core.Abilities;

namespace MySpell
{
    public class FlingAbility : Ability
    {
        /// <inheritdoc/>
        public FlingAbility(AbilitySpell spell) : base(spell) { }
    }
}
```
And register it in `MySpell.RegisterAbilities`
```csharp
/// <inheritdoc/>
public override List<Ability> RegisterAbilities()
{
    return new List<Ability>()
    {
        new FlingAbility(this)
    };
}
```
Then, we can hook into spell ModEvents inside of `FlingAbility.Load` to start making some fun stuff happen.
```csharp
using AliLib.Core.Abilities;
using UnityEngine;

namespace MySpell
{
    public class FlingAbility : Ability
    {
        /// <inheritdoc/>
        public FlingAbility(AbilitySpell spell) : base(spell) { }

        /// <inheritdoc/>
        public override void Init()
        {
            base.Init();

            // Make our "StartCast" method run when the spell starts to be casted
            Spell.OnStartCast += StartCast;
        }

        public void StartCast()
        {
            // Launch the caster into the air!
            Spell.spellCaster.ragdollHand.creature.AddForce(new Vector3(0, 1000, 0), ForceMode.Impulse);
        }
    }
}
```

And we now have a working spell made with AliLib! The next tutorial will focus on making a new mod that completely changes how our `FlingAbility` works through the `ModEvent` system.