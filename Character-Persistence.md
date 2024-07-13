# ⚠️ DEPRECATED ⚠️
This system is deprecated in HaloArmory. While the code is still included. It's been disabled.  
Instead, it is advised to use the new and improved [CharacterPersistence](https://github.com/Norway174/CharacterPersistence) addon.


***


The Character system uses a modular hook based system to save & load data to and from a player.

Currently, two pre-made modules are available.

### `HALOARMORY.Sandbox`
The Sandbox modules saves and loads default states related to Sandbox, and Sandbox-derived gamemodes.

It saves the following stats:
* Health
* Max Health
* Armor
* Max Armor
* Model
* Model Scale
* Skin
* Bodygroups
* Weapons
* Ammo
* Position
* Angle
* Last Map
* Speed:
* * Max Speed
* * Walk Speed
* * Slow Walk Speed
* * Run Speed
* * Jump Power
* * Crouch Walk Speed
* * Ladder Climb Speed
* Player Info

### `HALOARMORY.DarkRP`
This is only ran when the DarkRP variable is set. Which means DarkRP gamemode, and any other DarkRP derived gamemodes.

It saves the following information:
* Name
* Money
* Job
* License
* Wanted
* Wanted Reason
* [Shield](https://github.com/Norway174/HaloArmory/wiki/Spartan-Shields) (This is technically not DarkRP. This is a part of the shield system, which does use DarkRP.)


# Character Creator
This modules also features a semi-complete and very basic character creator.
It lets you input your first and last name, and select your playermodel.

The character creator will only show if you do not have a saved character in the system.

The creator window can be opened anywhere with this console command: `HALOARMORY.Character.OPEN_GUI`

By default, the creator is disabled for newly joining players. And can be enabled by setting this `HALOARMORY.PERSISTENCE.CHAR_CREATOR` console command to `1` on the server side. Set to `0` to disable.

![20231108153134_1](https://github.com/Norway174/HaloArmory/assets/4808657/7679a40e-e694-4f2a-a2fc-335a7bd08e27)

![20231108153149_1](https://github.com/Norway174/HaloArmory/assets/4808657/0c760c86-b6ee-483a-b50c-d40345918bf9)
