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
* Shield (This is technically not DarkRP. This is a part of the shield system, which does use DarkRP.)


# Character Creator
This modules also features a semi-complete and very basic character creator.
It lets you input your first and last name, and select your playermodel.

The character creator will only show if you do not have a saved character in the system.