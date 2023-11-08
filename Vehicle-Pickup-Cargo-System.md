**NEW UPDATE:**
Instead of using console commands, there are now new buttons in the C menu. Just hold C, and click on the Vehicle Cargo icon.
And from there you have the Load Vehicle, and Unload Vehicle. Please note; these act as shortcuts for the commands below, which still work as normal. And are still suggested to use primarily.

And you still have to be looking at a vehicle when using these buttons.

![gmod_2023-11-08_03-53-30](https://github.com/Norway174/HaloArmory/assets/4808657/57581d9e-f46b-421d-a14f-4ecc674d461c)
![2023-11-08_03-53-47](https://github.com/Norway174/HaloArmory/assets/4808657/4b1c96a2-bc3f-461f-970e-902d15b9be7d)


The system works off a Whitelist for objects and entities it can pick up.
Most common items on the list are:
 * All Props
 * Simfphys Vehicles
 * Some smaller LFS Vehicles
 * A lot Custom Entities

Please note, only unfrozen items will be picked up. If something is frozen with a PhysGun, it'll be simply be ignored.
_In the past, you used to be able to pick up Frozen objects. And you could drop them either as Frozen, or issue an additional parameter to the Unload command to drop it unfrozen. This has been removed._

If there is something that is not being picked up, that you think should be picked up. Feel free to create a new Issue request here: [Issue Tracker](https://github.com/Norway174/HaloArmory/issues)

There are four console commands to know related to the Cargo Pickup system;

1. `VEHICLE.PickupHUD`
2. `VEHICLE.Load`
3. `VEHICLE.UnLoad`
4. `VEHICLE.ToggleLoad`

![image](https://user-images.githubusercontent.com/4808657/232908302-643ee9e2-2295-4a48-a59b-543e79488b61.png)

The commands are detailed below.

## `VEHICLE.PickupHUD`

This enables a blue "Sphere of Influence" on all compatible vehicles with the Cargo system.
This is only a visual guide to help you line up things, to know where you have to put the cargo for it get locked.
You don't have to enable the HUD first. It still works just a well without it. 

## `VEHICLE.Load`

This is the command to load the cargo onto the vehicle.

There are two ways to load the cargo.

1. First way is to simple LOOK at the main vehicle. You should see a HUD in the top left corner of your screen, that says the vehicle name. And either in red text "Unloaded", or in green text "Loaded: #". (The # being a number of how many loaded objects there are.)
2. Second method is to jump into the vehicle, and be in the driver's seat, or a passenger seat. You should also see the same HUD in this case.

Once the HUD is visible, simply type the command `VEHICLE.Load` into your console, or hit the bind key.

This command is handy for when loading multiple cargo, without unloading any other cargo first.

## `VEHICLE.UnLoad`

This works similar to `VEHICLE.Load`, in that you have to look or be in a vehicle to run the command. And this one will unload the Cargo.

If there is nothing to unload, then nothing will happen.

If you run the command `VEHICLE.UnLoad true`, it will drop any props that were picked up as frozen, as unfrozen.
(NOTICE: ~~There is currently a bug in the code, where the object will always drop as unfrozen, regardless of the input parameter.
This will be fixed later.~~ This bug has been fixed!)

## `VEHICLE.ToggleLoad`

This command acts as both `VEHICLE.Load` and `VEHICLE.UnLoad` in one.

If there is something loaded, it will run Unload. And if there is nothing loaded, it will run Load.

Do note that the `true` parameter can be passed from `VEHICLE.ToggleLoad true` to `VEHICLE.UnLoad true`. It does nothing for `VEHICLE.Load`.

Generally, if you only have one key to bind. This is the command that's suggested to bind to a key.
You can bind a key like this: `bind h VEHICLE.ToggleLoad`
Replace `h` with any one of your keys you want to use.


## Images

The Sphere of Influence visible of a selection of ground vehicles.
![image](https://user-images.githubusercontent.com/4808657/232908658-0d689615-7932-40fc-80cf-4b3d0a1bbc7b.png)

The Sphere of Influence visibible on a large selection of air vehicles, such as Pelicans and Phantoms.
![image](https://user-images.githubusercontent.com/4808657/232909169-22f882ad-2fd7-48d7-9d5b-0342cc0cb7d2.png)

Here is a preview of the HUD in the top left corner.
![image](https://user-images.githubusercontent.com/4808657/232908907-0bb263c2-ce24-420d-b8ce-f9f55810b13d.png)
