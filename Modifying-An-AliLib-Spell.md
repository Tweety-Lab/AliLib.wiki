This is a tutorial for modifying a spell written using AliLib. This specific tutorial uses Visual Studio 2026 insiders.

**This is not a tutorial intended for people unfamiliar with ThunderRoad or C#!**

In the previous tutorial, we made an AliLib spell that launches the caster into the air. In this tutorial, we'll make a new mod that hooks into the old logic and replaces it with new logic that launches the caster in the direction they're looking.

## Setting up AliLib
We'll start by setting up a project the same way we previously did, this time naming it "SpellModifier" and adding a reference to the original `MySpell.dll` assembly.

```csharp
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>

	<!-- Custom AliLib Properties -->
	<PropertyGroup>
		<ModPath>$(ProjectDir)..\Mods\SpellModifier</ModPath>
	</PropertyGroup>

  <ItemGroup>
    <PackageReference Include="AliLib.Analyzer" Version="0.1.1" />
    <PackageReference Include="AliLib.Core" Version="0.1.0" />
  </ItemGroup>

	<ItemGroup>
		<!-- Reference the original assembly -->
		<Reference Include="MySpell">
			<HintPath>..\Mods\MySpell\MySpell.dll</HintPath>
		</Reference>
		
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

Now lets hook into `MySpell`'s `OnLoad` method. There's a few ways to do this, but AliLib provides `AbilitySpell.OnAbilitySpellLoad` for this purpose.
```csharp
using AliLib.Core.Abilities;
using MySpell;
using ThunderRoad;

namespace SpellModifier
{
    public class SpellModifier : ThunderScript
    {
        /// <inheritdoc/>
        public override void ScriptEnable()
        {
            base.ScriptEnable();

            AbilitySpell.OnAbilitySpellLoad += (AbilitySpell spell) =>
            {
                if (spell is MySpell.MySpell flingSpell)
                {
                    // We can do whatever we want with the loaded spell!
                }
            };
        }
    }
}
```

So, now we need to overwrite the original spells logic that runs when casting begins. But how can we overwrite logic without decompiling and recompiling the original assembly? This is where [`ModEvents`](https://github.com/Tweety-Lab/AliLib/wiki/Features#modevents) shine. `ModEvent`s are C# delegates that are cancellable and have an execution order driven by a "Delegate Chain". In practice, this means you can hook a custom event into the start of a `ModEvent`s Delegate Chain and cancel the event to override the logic that would typically play out.

```csharp
using AliLib.Core.Abilities;
using ThunderRoad;
using UnityEngine;

namespace SpellModifier
{
    public class SpellModifier : ThunderScript
    {
        /// <inheritdoc/>
        public override void ScriptEnable()
        {
            base.ScriptEnable();

            AbilitySpell.OnAbilitySpellLoad += (spell) =>
            {
                if (spell is MySpell.MySpell flingSpell)
                {
                    flingSpell.OnStartCast.AddFirst(() =>
                    {
                        // Cancel the original logic
                        flingSpell.OnStartCast.Cancelled = true;

                        // Play our own logic
                        Vector3 forwardDir = flingSpell.spellCaster.ragdollHand.ragdoll.headPart.forwardDirection;
                        flingSpell.spellCaster.ragdollHand.creature.AddForce(forwardDir * 2000f, ForceMode.Impulse);
                    });
                }
            };
        }
    }
}
```

And there you have it! We now have a mod that overrides an entirely separate mod's logic.