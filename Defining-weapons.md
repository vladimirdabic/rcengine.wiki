While making a custom weapon in RCEngine is a bit tricky, this guide should help you get on your way.

**Note:** This tutorial uses custom sprites, which are not provided. You should provide sprites with these names or adapt the code to use standard sprite names if you want to actually test this code in RCEngine.

You need to make a new folder in the "weapons" folder and rename it to your weapon's name. I'll use 'pistol' as an example.\
Then in the folder make a file called "weapon.rcdef" and a folder called "sprites".\
This is how it should look like:
- weapons
  - pistol
    - sprites
    - weapon.rcdef

**Note**: When writing the definition for the weapon in weapon.rcdef, the name of the weapon must be the same as the folders name!

## RCDEF Code
A basic weapon with RCDEF would look like this:
```
Weapon "pistol" : RCWeapon
{
  AmmoGive 8
  AmmoUse 1
  Damage 40
  SlotNumber 2
  AmmoType "Bullet"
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
Now that big chunk of code describes the functions and states of a pistol. Let's analyse this code.

### Defining a weapon
The format for this line is: `Weapon <WeaponName> [: <inheriting weapon>]`\
So our weapon is going to be named **pistol**, it will inherit all the properties of the default weapon for RCEngine ("RCWeapon")

You don't need to inherit from RCWeapon since the engine does this automatically if you don't specify an inheriting weapon.

**Note:** The brackets ("{ }") define the start and end of the code block. All the information pertaining to this weapon must be within these brackets.

### Weapon Properties
Next there are various weapon properties, such as the ammo type the weapon uses, and how much it uses with each shot.
* `PickupSound "Ammo.wav"` - Tells RCEngine what sound to play when the weapon is picked up.
* `AmmoGive 8` - Tells RCEngine how much ammo to give the player when this weapon is picked up. This is NOT the maximum amount of ammo it can hold.
* `AmmoUse 1` - Tells RCEngine how much ammo to use when firing the weapon.
* `SlotNumber 2` - Tells RCEngine that the weapon will occupy slot 2. You can have multiple weapons in one slot.
* `ShootSound "pistol_fire.wav"` - Tells RCEngine what sound to play when A_FireBullet is called.
* `+NoBobbing` - Tells RCEngine that this weapon shouldn't bob. You can find a list of flags [Here](https://github.com/vladimirdabic/rcengine/wiki/Flags)

### Weapon States
These tell RCEngine what is going on and what to do at certain frames. With this method, you are able to make brand new sequences, to brand new weapons.

* To define a state: `<State Name>:` (Note the colon.)
* To define a frame: `<Sprite> <Frame(s)> <Duration> [<Action>]`
  - **\<Sprite\>** is the name of the sprite name.
  - **\<Frame\>** is the letter that follows. If you specify more than one letter, the <Action> and <Duration> will be repeated for every frame (one for each letter).
  - **\<Duration\>** is for how long should the frame be visible.
  - **\<Action\>** is an optional [function](https://github.com/vladimirdabic/rcengine/wiki/Action-Functions) that will be executed.
* There are also several special commands you can execute:
  - **Loop** - Loops the entire state.
  - **Stop** - Stops animating the weapon. If the last displayed frame will be displayed forever.
  - **Goto \<State\>** - Jumps to the specified state.

Now let's analyze the states for the pistol

### Ready state
First off is the Ready state
```
    Ready:
      PSIDLE A 1 A_WeaponReady
      Loop
```
This state will be entered when the weapon has been selected. The action A_WeaponReady tells RCEngine that the weapon is ready, ie. it can fire, be deselected, and freely bob. The sprite, PSIDLEA, is the image of the pistol when it's not doing anything.

### Fire state
The Fire state is the state that's entered when the player presses the fire button.
```
    Fire:
      PSFIRE A 4 A_FireBullet
      PSFIRE BC 4
      PSIDLE A 3
      Goto Ready
```
The first frame uses A_FireBullet, this is what actually shoots the gun.\
The rest of the frames show the rest of the animation sequence of the pistol.\
After everything finishes it sees 'Goto Ready' and goes back to the Ready state.