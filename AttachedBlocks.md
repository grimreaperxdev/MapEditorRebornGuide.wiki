# How can I use "Attached Blocks" and most importantly, what is it for?

AttachedBlocks is used to control objects in a schematic, such as deleting them, modifying them and much more, to use it, you will need to define your schematic, do a foreach, call the variable in (Schematic-Instance-Name).AttachedBlocks and then define your condition.

## Example

        private void OnSchemematicSpawned(SchematicSpawnedEventArgs ev)
        {
            if (ev.Schematic.name == "MySchematic")
            {
                _schematic = ev.Schematic;
            }
        }

        private void OnRoomBlackout(RoomBlackoutEventArgs ev)
        {
            foreach (var ObjectSpawned in _schematic.AttachedBlocks)
            {
                if (ObjectSpawned.name == "PrimitiveNumber")
                {
                    ObjectSpawned.GetComponent<Primitive>().Destroy();
                }

                else
                {
                    Log.Error("PrimitiveNumber1 not found");
                }
            }
        }