These are Persistent Ships Entities, with some added extra functionality.

The ships will spawn where the players currently is. NOT where they are looking, unlike normal props. So you need to no-clip to the position you want to spawn the ship.

The ships will also spawn snapped to the nearest 45 degree angle you are facing. Which will make building on them much easier, as when you hold shift and rotate props to the snappeed angles, it will match the ships orientation.

All spawned ships are currently unmovable and unfreezable, once spawned. Making them perfectly safe to build and perform activities on.

# The Ships

Currently, there are three variants of ships:

## UNSC Frigate
A very large ship. Has full interiors. And what originally started this module.

![20231108185549_1](https://github.com/Norway174/HaloArmory/assets/4808657/bfc61f45-f443-43d5-8a2a-13fceb777403)

A very large ship. Has full interiors. And what originally started this module.

## UNSC Corvette
A smaller Corvette sized ship. Full interiors. And has a Bodygroup option to remove the bay doors on the bottom. Perfect for a smaller ODST Drop-Pod Ship on smaller maps.

![20231108185618_1](https://github.com/Norway174/HaloArmory/assets/4808657/f5e06b11-63c8-4b9a-9733-0ce1ec951efb)

## Lich
The only found model of a Covenant/SOS/Banished ship with an interior. I would love to add a bigger alien ship, and while the models for them do exists. Unfortunately, none of them have any interior. Which is the main purpose of this addon.

![20231108185642_1](https://github.com/Norway174/HaloArmory/assets/4808657/73698127-9192-43cc-a643-dc6e32102cf2)

## The Cube
Just a small cube. A blank preset to create your own ship, or other creations.
⚠️ NOT YET IMPLEMENTED! ⚠️

![20231108192238_1](https://github.com/Norway174/HaloArmory/assets/4808657/83972e0d-2511-471d-93ce-8032ee4fa344)


# Ship Attacher Tool

By default, when you spawn a ship. It will not load any saved presets, or any attached props.

In order to attach any props, you need to use the Ship Attacher tool, found in the Q-Menu tools section, under HALOARMORY category.

![20231108190223_1](https://github.com/Norway174/HaloArmory/assets/4808657/9ea2661b-1278-4175-bcfa-b6ce473e8778)

The tool is very simple to use;
* Reload to select a Ship.
* Left Click to attach a prop to the selected ship.
* Right Click to un-attach a proper from the selected ship.

If some reason, you can't use the Tool on a prop or entity. Hold the tool in your hand, with a ship selected. Then you can hold C, and right click the prop you want, and you should see a new option the context menu, called `HALOARMORY - Toggle Attach`. This will both attach and detach objects that the Toolgun otherwise doesn't seem to work with. (Especially the ODST Drop Pods.)

# Presets

To open the preset Manager, simply hold C, and right click a ship. And then select "Presets..."

## Load

To load a preset, select a saved preset from the list. If there is any. And press Load.

This will delete all currently attached props to the ship. And load the new preset.

_And option might be added in the future, to allow loading of multiple presets. For modular ships._

![gmod_2023-11-08_18-58-30](https://github.com/Norway174/HaloArmory/assets/4808657/45c27584-e6f8-4cb1-b27e-a3b7efee7531)

## Save

To save a preset, make sure all the props you wish to save are attached with the Ship Attacher tool.

Then, in the Save tab. You can either give the preset a new name, and save it as a new Preset. Or give it an existing preset name, and overwrite an older one. To assist with this, you can select a preset from the Drop-down menu, to automatically put the name into the Text box.

Handy for updating a Preset.

![2023-11-08_18-58-43](https://github.com/Norway174/HaloArmory/assets/4808657/a5c34651-cefc-4989-bcf5-30d0c833d2db)

# Persistence
Ships can be Persistent, with the use of a Perma Prop Tool.

However, ONLY Perma Prop the ship itself, NOT the attached props in the ship preset.

When a perma'd Ship loads, it will automatically load the selected Preset.

This also means, when you save and update a Preset on one map. And switch to another map, the ship will then load the updated Preset on the new map automatically.

Thus keeping the ship persistent across all maps.

Just remember to save the Preset when you make a change.