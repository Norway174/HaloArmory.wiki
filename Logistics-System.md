The Logistics system is a large and complicated system, which is all designed around a single resource called "Supplies".

A large militaries need supplies to go around, from Ship maintenance, vehicle upkeep, Ammo, Weapons, Rations, Medical supplies.

This modules adds three main entities; The Controller, Cargo Pallet, and Supply Crates.

# Networks

Networks are persistent, and stores the amount of Resources contained in it. Networks can also be configured to either be Global, or Per-Map.

Global Networks will persist and sync across map, and is primarily designed for use with the [Persistent Ships System](https://github.com/Norway174/HaloArmory/wiki/Halo-Ships) which can be moved across maps.

Each time the network is changed, it will save those changes to to a file. So even if the server crashes, it will remember the amount of resources in a system.

All devices that connects to a Network, and be used to access the Networks Manager, if you're an Admin. Simply Hold C, and Right Click the Device, then select "Admin Networks".

![gmod_2023-11-08_18-44-55](https://github.com/Norway174/HaloArmory/assets/4808657/84ee929d-5daf-4bae-a34e-d30fbe58fc4c)

From there, you can edit existing Networks, or Add a new one.

If you add a new network, you will be prompted to give the network a Name.

Give it a unique name, with no spaces, and no capital letters.

![gmod_2023-11-08_18-46-51](https://github.com/Norway174/HaloArmory/assets/4808657/6a9c7b6e-4b00-4939-bbe4-b6fe58a89a0b)

And when you've done that. You'll be presented with the Network Editor.

From here, you can change the name, select Local only, by default, networks are Global. This might change in the future. As generally, you'll only want local networks. Unless it's for a ship, or something you expect to use across multiple maps.

Max supplies means how much supplies you can hold in total in the storage.

And Supplies are how much supplies are in the system right now. As an admin, you can freely change these values.

![gmod_2023-11-08_18-48-12](https://github.com/Norway174/HaloArmory/assets/4808657/90254579-680d-4d9b-96a3-82777bc06115)

# Entities

## The Controller

The System works in Logistics Networks, and this is the heart of every Network. This is the "Access" point, so to speak. Where you can see, interact, and control the network.

Multiple Controllers CAN be connected to a single Network. And they will all share resources, but still act independently.

The Controller is also what is used to Produce Supplies for a Network, or Consume supplies from a Network. Or it can do nothing, and treat it as a Storage.

![20231108182754_1](https://github.com/Norway174/HaloArmory/assets/4808657/fd05814d-f5ca-4cd0-9ded-3a8d387225e6)

## Cargo Pallet

This Pallet, when connected to a Network. Will show up in the Controller, as a valid destination to add or remove Supplies from a Crate, when the Crate is on top of the pallet.

![20231108182847_1](https://github.com/Norway174/HaloArmory/assets/4808657/231efca2-53c5-4b43-9d7d-163912dbf51f)

## Supply Crates

These are the supplies in "Physical" form, and can easily be moved around by pressing E on the crate itself.
And can be moved long distance with vehicles, using the [Vehicle Cargo System](https://github.com/Norway174/HaloArmory/wiki/Vehicle-Pickup-Cargo-System).

When the Crate takes damage, it will loose supplies equal to the damage done to it.

Once supplies reaches 0, the Crate will explode in a harmless explosion, and be gone forever. So make sure you keep the Crates protected and out of harm's way.

![20231108182949_1](https://github.com/Norway174/HaloArmory/assets/4808657/f7ad2a93-f0da-4d4a-afa7-0f8a12ddd6f2)
