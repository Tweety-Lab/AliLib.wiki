AliLib ships with an optional **Type-Aware Garbage Collector** internally referred to as `AliGC`. AliGC is a relatively cheap way to ensure Unity Objects created programmatically via a spell (or other supported types) are properly disposed of and do not cause memory leaks without needing to manually call `Object.Destroy(myObject);`.

# Using AliGC
## Smart Objects
**Smart Objects** are a type that registers into the current AliGC context.
```csharp
SmartObject<Material> myMat = renderer.material;
myMat.Object?.SetColor("_Tint", new Color(1.0f, 0.5f, 0.5f));
```
When a Smart Object is instantiated in an AliGC context it'll automatically be disposed when that context is cleaned up.

## Contexts
An **AliGC Context** is a container for Smart Objects that knows when it should clean-up all owned objects. For instance, all Smart Objects created during `Ability.OnLoad` enter that Ability's "Load" context. All Smart Objects in the "Load" context are automatically disposed during the Ability's `Unload` method.

## Custom Disposal Logic
```csharp
Catalog.LoadAssetAsync<Texture2D>("MyMod.MyTexture", (texture) =>
{
    SmartObject<Texture2D> smartText = texture;
    smartText.OnDisposed += () => Catalog.ReleaseAsset(texture);
}, "MyMod");
```


# Integrating AliGC
## Managed Owners
You may want to make a type that supports AliGC, this is where `AliGC.ManagedOwner` is useful.
```csharp
public class MyGarbageCollectedClass : AliGC.ManagedOwner
{
    public virtual void CollectedMethod()
    {
        AliGC.PushContext("CollectedMethod", this);

        // All smart objects created here will be collected when Dispose() is called

        AliGC.PopContext();
    }

    public void Dispose()
    {
        DisposeContext("CollectedMethod");
    }
}
```