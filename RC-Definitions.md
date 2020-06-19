## What is RC Definitions?
RC Definitions (RCDEF) is a text-format which allows one to define weapons, entities, and other stuff that can be placed in a level.

This is basically a copy of GZDoom's DECORATE text-format. RCDEF is really similar to DECORATE so if you ever did Doom modding you'll easily be able to add stuff into the engine.

Every RCEngine game has a **rcdefinitions.rcdef** file which is read before every weapon and entity files. In here you can define Ammo Types and main classes such as a main weapon class or a main entity class. You don't need these but you can if you want.

You can also define entities and weapons in this file but I don't recommend it.

## Why was this added?
This was added since using JSON files to make weapons and entities is not really clean in my opinion. And it wasn't customizable as RCDEF.

Here's how you defined a weapon with JSON:
```json
{
	"ammo": 8,
	"damage": 40,
	"slot": 2,
	"auto": false,
	"type": "bullet",
	"animation_speed": 35,
	"NoBobbing": true,
	"sounds": {
		"shoot": "pistol_fire.wav",
		"pickup": "Ammo.wav"
	}
}
```

And here's how you'd define the same weapon with RCDEF:
```
Weapon "pistol"
{
  AmmoGive 8
  Damage 40
  SlotNumber 2
  ShootSound "pistol_fire.wav"
  PickupSound "Ammo.wav"
  +NoBobbing
  
  States
  {
    Ready:
      PSIDLE A 1 A_WeaponReady
      Loop
    Fire:
      PSFIRE A 4 A_FireBullet
      PSFIRE BC 4
      PSIDLE A 3
      Goto Ready
  }
}
```