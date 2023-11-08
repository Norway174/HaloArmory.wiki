Draconic comes with a pretty nifty players Shield module.

This module adapts it for the HaloRP gamemode. And makes it only available for pre-defined jobs.

To define a job to have shield, simply add the following code in the DarkRP's job file, for the spesific job that should have the shield:

`spartan_shield = true` or `spartan_shield = 100`
If set to true, it will use the sv_sandshields_shieldhealth ConVar. Or if set to number, it will use the given Number.

Example:
```lua
TEAM_UNSC_SPARTAN = DarkRP.createJob("Spartan", {
    color = Color(102, 102, 102),
    model = "spartan.mdl",
    description = [[
    "From the beginning Spartans were a weapon of last resort. We were built for combat and raised for war."
        — Master Chief Petty Officer John-117
    ]],
    weapons = [],
    command = "spartan",
    max = 2,
    salary = 15,
    admin = 0,
    vote = false,
    hasLicense = false,
    category = "Spartan Program",
    canDemote = false,
    PlayerSpawn = function(ply)
        ply:SetHealth( 100 )
        ply:SetMaxHealth( 100 )
        ply:SetArmor( 150 ) -- Maybe silly to also set the armor in addition to the shield? Both are possible at the same time.
        ply:SetMaxArmor( 150 )
    end,
    PlayerLoadout = function(ply)
        ply:SetModelScale( 1.15 )
        ply:SetMaxSpeed( ply:GetMaxSpeed() + 100 )
        ply:SetRunSpeed( ply:GetRunSpeed() + 100 )
    end,
    spartan_shield = 500,
    impactEffects = true,
})
```

### All available convars

* `sv_sandshields_enabled` - Globally enables or disables the shield. Default: `1`
* `sv_sandshields_shielddelay` - Shield recharge delay after taking damage. Default: `8`
* `sv_sandshields_shieldhealth` - Set the health of the shields. Default: `500`
* `sv_sandshields_shieldregenamount` - Amount of health (per second) which shields regenerate at. Default: `42`