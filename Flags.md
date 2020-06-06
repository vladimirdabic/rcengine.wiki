This is a list of flags you can use in entity/weapon definitions.\
Putting a "**+**" before the flag name means the flag is set and putting a "**-**" means it's not set.\
Flags are not set by default.

**Note**: You cannot use entity flags in weapons and vice versa!

### Weapon Flags
- **NoBobbing**
  - When set the weapon won't bob.
- **NoRandom**
  - When set the weapon's damage won't be multiplied by `random(1,3)`.
- **IgnoreAmmoCount**
  - When set RCEngine won't check if you have enough ammo to fire the weapon.

### Entity Flags
- **Solid**
  - When set you won't be able to walk through the entity.\
I don't recommend using this on entities that can move as it can cause glitches.
- **NoAI**
  - When set the entity won't have any AI.
- **NoLock**
  - By default the engine locks the rotations to 0 when the entity enters one of these states: **Death**, **Pain**, **Attack**.\
When this flag is set the entity won't lock it's rotation.
- **NoHitBox**
  - Enables no hitbox for entities, this means you cannot shoot the entity.
- **Projectile**
  - This flag actually does nothing yet.
