# Exported Strings
**Exported Strings** is AliLib's solution to the codebase/asset divide. They optionally replace text files such as JSONs that would typically live in your mod folder, making the mod's code the single source of truth for JSONs.

```csharp
[ExportedString("Spells/Spell_MySpell.json")]
public const string SPELL_MYSPELL = @"
{
  ""$type"": ""AliLib.Test.TimeStop.TimeStopSpell, AliLib.Test"",
  ""id"": ""TimeStop"",
}
";
```

In this example, we export a spell JSON called `Spell_MySpell.json` from inside C#. Exported Strings get exported at compile time.

# ModEvents
**ModEvents** are an alternative for typical C# delegates. Unlike delegates, they're designed to be incredibly hookable and modular. They can be cancelled and use a 'delegate chain' to drive execution order. For instance, a spell that inherits from `AbilitySpell` has a `OnStartCast` ModEvent that can be cancelled from a third-party mod to overwrite original spell logic with a custom implementation.

```csharp
public class TimeStopAbility : Ability
{
    /// <inheritdoc/>
    public TimeStopAbility(AbilitySpell spell) : base(spell) { }

    /// <inheritdoc />
    public override void Init()
    {
        base.Init();

        Spell.OnStartCast += StartCast;
        Spell.OnStartCast += StartCast2;
    }

    public void StartCast()
    {
        Debug.Log("TimeStopAbility.StartCast");

        // Cancel the ModEvent
        Spell.OnStartCast.Cancelled = true;
    }

    public void StartCast2()
    {
        // Due to the delegate chain order and the previous cancelation, this won't be called
        Debug.Log("TimeStopAbility.StartCast2");
    }
}
```

# Garbage Collection
AliLib ships with an optional **Type-Aware Garbage Collector** internally referred to as `AliGC`. AliGC is a relatively cheap way to ensure Unity Objects created programmatically via a spell (or other supported types) are properly disposed of and do not cause memory leaks without needing to manually call `Object.Destroy(myObject);`.
```csharp
// Smart Objects are a type that registers into the current AliGC context.
// When a Smart Object is instantiated in an AliGC context it'll automatically be disposed when that context is cleaned up.
SmartObject<Material> myMat = renderer.material;
myMat.Object?.SetColor("_Tint", new Color(1.0f, 0.5f, 0.5f));
```

# Ability Spells
**Ability Spells** are an AliLib-integrated version of the `SpellCastCharge` type. Ability spells divide spell responsibilities using modular Abilities and allow extreme third-party modification through the use of ModEvents.

```csharp
public class TimeStopSpell : AbilitySpell
{
    /// <inheritdoc />
    public override List<Ability> RegisterAbilities()
    {
        return new()
        {
            new TimeStopAbility(this)
        };
    }
}
```
```csharp
public class TimeStopAbility : Ability
{
    /// <inheritdoc/>
    public TimeStopAbility(AbilitySpell spell) : base(spell) { }

    /// <inheritdoc />
    public override void Init()
    {
        base.Init();

        Spell.OnStartCast += StartCast;
    }

    public void StartCast()
    {
        Debug.Log("TimeStopAbility.StartCast");
    }
}
```

# Easier Addressables
AliLib provides a new `AddressableAttribute` class that can be added to any static property to automatically turn it into an Addressable Asset that gets asynchronously loaded at ThunderScript load time.
```csharp
[Addressable("MyAssets.MyAudioClip")]
public static AudioClip? MyClip { get; set; }
```

Internally, this reflects into `Catalog.LoadAssetAsync`.

AliLib also extends the `Catalog` class to add an Addressable Cache. This helps with performance and stops all memory leaks from non-disposed addressables piling up.
```csharp
Catalog.LoadCachedAssetAsync<Texture2D>(iconAddress, (text) => matInstance.SetTexture("_Sprite", text));
Debug.Log(Catalog.AssetCache.First().Key);
```

# Separate Nomad & PCVR Logic
Sometimes you may want to lock features behind PCVR due to Nomad limitations or vice versa. AliLib provides some convenience methods for this through the `Platform` class.
```csharp
if (Platform.IsNomad)
{
    Debug.Log("We're on Nomad!");
}

if (Platform.IsPCVR)
{
    Debug.Log("We're on PCVR!");
}
```
You may also want to lock Mod Options behind PCVR due to Nomad limitations or vice versa. AliLib has the `[ModOptionNomadOnly]` and `[ModOptionPCVROnly]` attributes for this purpose.
```csharp
[ModOptionNomadOnly]
[ModOption]
public static bool TestNomadOption; // This will only appear on Nomad
    
[ModOptionPCVROnly]
[ModOption]
public static bool TestPCVROption; // This will only appear on PCVR
```