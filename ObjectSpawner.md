# How to spawn a schematic using code

You can spawn a schematic using the following code:  
```csharp
ObjectSpawner.SpawnSchematic("Schematic name", Vector3 position, Rotation, Position, null);
```
If you don't want to set rotation or position, you can just use `null`.

## Example

```csharp
Vector3 position = new Vector3(121.745f, 295.456f, -43.384f);

// Example 1
ObjectSpawner.SpawnSchematic("LuckyBlock", position, null, null, null);

// Example 2
ObjectSpawner.SpawnSchematic("LuckyBlock", player.Position, null, null, null);
```

# How do I define a schematic?

You can define a schematic by writing:

```csharp
private SchematicObject? _schematic = null;
```

# How do I attach a schematic to a player?

To spawn a schematic on a player, you need to have a reference to the player instance.  
You can do this in a method like:

```csharp
private void SpawnSchematic(Player player)
```

Once you have the player, write:

```csharp
_schematic.GameObject.transform.parent = player.GameObject.transform;
```

This attaches the schematic GameObject to the player's GameObject.

# How to make the schematic follow the player's position?

To make the schematic match the player's position, use:

```csharp
_schematic.GameObject.transform.localPosition = Vector3.zero + new Vector3(0f, 0f, 0f);
```

# How do I rotate my schematic using code?

To rotate the schematic via code, use:

```csharp
_schematic.GameObject.transform.localRotation = Quaternion.Euler(0f, 90f, 0f);
```

# Full Code Example

```csharp
private void SpawnSchematic(Player player)
{
    try
    {
        _schematic = ObjectSpawner.SpawnSchematic("LuckyBlock", player.Position, null, null, null!);

        _schematic.GameObject.transform.parent = player.GameObject.transform;
        _schematic.GameObject.transform.localPosition = Vector3.zero + new Vector3(0f, -0.82f, -0.35f);
        _schematic.GameObject.transform.localRotation = Quaternion.Euler(0, -90, 0);
    }
    catch
    {
        Log.Error("Unable to spawn schematic!");
    }
}
```
