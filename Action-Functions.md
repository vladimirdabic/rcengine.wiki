This is a list of all action functions that you can use.


### Weapon Actions
- **A_WeaponReady**
  - This function should be called in a weapon's “**Ready**” state so the weapon can be fired. The function can also be called in other states to allow a player to re-fire at any point.
- **A_ReFire**
  - This function is normally called by weapons after the attack. It checks whether the fire key is still held and if so restarts the current state.
- **A_FireBullet (A_FireWeapon)**
  - Performs an attack, firing one bullet dealing `random(1,3) * WeaponDamage` damage. This randomness can be turned off by setting the flag **NoRandom**.
- **A_PlayAttackSound**
  - Plays the weapon's shoot sound.
- **A_AlertNearby**
  - Alerts nearby entities in range. This causes the entities to switch to their "**See**" state.
- **A_PlaySound("\<sound name\>", \<channel\>)**
  - Plays a sound on a specified channel. Channel Range: 1-32.
- **A_PlaySoundRandom("\<sound name\>", \<min\>, \<max\>)**
  - Plays a sound on a random channel between \<min\> and \<max\>. Channel Range: 1-32.
- **A_JumpIfNoAmmo("\<state\>")**
  - Enters the specified state if the weapon has no ammo.
- **A_WeaponOffset(\<x\>, \<y\>)**
  - Offsets a weapon by the defined amount of x and y.
- **A_GiveWeapon("\<weapon\>")**
  - Gives the player the specified weapon.
- **A_TakeWeapon("\<weapon\>")**
  - Takes the specified weapon from the player if he has one.
- **A_GiveAmmo("\<ammo type\>", \<amount\>)**
  - Give the \<amount\> of \<ammo type\> to the player.
- **A_TakeAmmo("\<ammo type\>", \<amount\>)**
  - Take \<amount\> of \<ammo type\> from the player.
- **A_JumpIfAmmo("\<ammo type\>", \<amount\>, "\<state\>")**
  - Enters the specified state if the player has at least \<amount\> of <ammo type>.
- **A_JumpIfWeapon("\<weapon\>", "\<state\>")**
  - Enters the specified state if the player has the weapon \<weapon\>.