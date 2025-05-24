# How can I use "Attached Blocks" and, more importantly, what is it used for?

`AttachedBlocks` is used to control objects within a schematic — for example, to delete, modify, or interact with them in various ways.

To use it, you first need to define your schematic. Then, use a `foreach` loop to iterate through `(SchematicInstanceName).AttachedBlocks`, applying your conditions accordingly.

## Example

```csharp
private void OnSchematicSpawned(SchematicSpawnedEventArgs ev)
{
    if (ev.Schematic.name == "MySchematic")
    {
        _schematic = ev.Schematic;
    }
}

private void OnRoomBlackout(RoomBlackoutEventArgs ev)
{
    foreach (var objectSpawned in _schematic.AttachedBlocks)
    {
        if (objectSpawned.name == "Primitive")
        {
            objectSpawned.GetComponent<Primitive>().Destroy();
        }
        else
        {
            Log.Error("Primitive not found.");
        }
    }
}
```
