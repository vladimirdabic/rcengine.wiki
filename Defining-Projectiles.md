- - - -
Projectiles are entities that fly in a direction until they hit something.

Projectiles have only two states and a special property 'Range' which determines it's blast radius.\
The farther away from the explosion the less damage you take.

Here's how you'd define a projectile:
```
Entity "Rocket"
{
  Speed 50
  Damage 200
  Range 65
  DeathSound "rocket_explode.wav"
  +Projectile
  +NoHitBox

  States
  {
    Spawn:
      RCKT A 1
      Loop
    Death:
      RCTD A 8 A_Scream
      RCTD BC 8
      NOSPR A 1
      Stop
  }
}
```

Projectiles only have two states, **Spawn** and **Death**.\
The **Spawn** state is called while it moves towards it's direction.\
The **Death** state is called when it hits something.

### Defining an ammo type as a projectile

If you want the player to fire projectiles you'll need to define an ammo type.\
These are defined in the **rcdefinitions.rcdef** file.

Here's how you'd define it:
```
AmmoType "Rocket"
{
  MaxAmount 99
  Entity "Rocket"
  +Projectile
}
```

`+Projectile` tells RCEngine that this ammo type will fire projectiles\
`Entity "Rocket"` tells RCEngine what entity projectile to use\
`MaxAmount 99` tells RCEngine what's the max amount of this ammo the player can have