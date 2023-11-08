TODO: Write wiki page.

Summary: Semi-Persistent Ships that can be used across maps.

This uses Ship models, and turns them into Entities that can not be unfrozen or in any way moved. To reduce lag, and keep movement inside of them as smooth as possible.

It uses a system, similar to Advanced Duplicator. Where you can save & load presets. And each preset is localized to the ship.

This means you can spawn a Ship on Map A. Decorate and build on it. Attach the decorations to the ship, with the Ship Attacher tool.
Save it as a preset with a custom name.

Move to Map B. Spawn in the ship. And load the preset from the name.

And everything will be back, exactly how it was on Map A. Despite the coordinates being totally different.


Once a preset has been loaded on a ship, that preset name gets saved to a Network variable in the ship entity.
So when you use a Persistence Tool on the ship, it will automatically load the ship in with the given preset, when you switch to the same map, or restart the server. (DO NOT use it on the props inside of the ship.)

Remember to save the preset if you change anything in it. Much like an Advance Dupe.