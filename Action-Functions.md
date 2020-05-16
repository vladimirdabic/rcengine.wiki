This is a list of all action functions that you can use.\
**Note**: You cannot use entity functions in a weapon and vice versa!


### Weapon Actions
- **A_WeaponReady**
  - This function should be called in a weapon's “**Ready**” state so the weapon can be fired. The function can also be called in other states to allow a player to re-fire at any point.
- **A_ReFire**
  - This function is normally called by weapons after the attack. It checks whether the fire key is still held and if so restarts the current state.
- **A_FireBullet or A_FireWeapon**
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
  - Enters the specified state if the player has at least \<amount\> of \<ammo type\>.
- **A_JumpIfWeapon("\<weapon\>", "\<state\>")**
  - Enters the specified state if the player has the weapon \<weapon\>.

### Entity Actions
- **A_Look(FLAGS)**
  - Looks for the player, if it detects the player the entity enters the "**See**" state.\
You don't have to specify any flags. Here's a list of flags you can use:
    - **ALERT_NEARBY**
      - Alerts all nearby entities if the current entity spots the player
- **A_Chase**
  - This is the standard walking function which has to be used in the walking frames of an entity. Typically, it is used in the "See" state or a custom equivalent.\
If the entity can see its target (player) it will go towards him and change to the attack state from time to time.
- **A_EntityAttack**
  - Performs an attack on the current target (player), dealing the amount of damage specified in the entity's properties.
- **A_Scream**
  - Plays the entity's death sound. Typically, it is used in the "Death" state or a custom equivalent.
- **A_Pain**
  - Plays the entity's pain sound. Typically, it is used in the "Pain" state or a custom equivalent.
- **A_FaceTarget**
  - Makes the entity face it's target (player).
- **A_AlertNearby**
  - Alerts nearby entities in range.
- **A_Wander(FLAGS)**
  - Makes the entity wander around.\
If the entity hits a wall it will bounce.\
Flag list:
    - **NORANDOMTURN**
      - Prevents the entity from turning randomly.
- **A_SetSpeed(\<speed\>)**
  - Changes the entity's speed to the specified speed value.
- **A_PlaySound("\<sound name\>", \<channel\>)**
  - Plays a sound on a specified channel. Channel Range: 1-32.
- **A_PlaySoundRandom("\<sound name\>", \<min\>, \<max\>)**
  - Plays a sound on a random channel between \<min\> and \<max\>. Channel Range: 1-32.
- **A_LockDirection(optional:\<direction\>)**
  - If a direction is specified it has to be from 0 - 7. It will lock the entity's animation direction to the specified direction. If no direction is specified it unlocks the direction.
- **A_EntityProjectile("\<projectile entity\>")**
  - Fires a projectile from the entity's position.
