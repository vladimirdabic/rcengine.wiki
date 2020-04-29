Entities are defined the same way as weapons.

There's a few things to keep in mind:
- A monster requires a minimum set of states
  - **Spawn**: This should define a looping 'idle' sequence. This sequence has to call A_Look repeatedly so that the monster can react to players.
  - **See**: This defines a looping walking sequence. This sequence has to call A_Chase so that the monster can walk around and do things.
  - **Attack**: This defines a far attack sequence.
  - **Death**: This is called when the monster's health goes below zero.

You can also define one optional state, **Pain** state which makes the monster react to being attacked

You need to make a new folder in the "entites" folder and rename it to your entity's name. I'll use 'Guard' as an example.\
Then in the folder make a file called "entity.rcdef" and a folder called "sprites".\
This is how it should look like:
- entities
  - Guard
    - sprites
    - entity.rcdef

**Note**: When writing the definition for the entity in entity.rcdef, the name of the entity must be the same as the folders name!

This is an example of a properly defined entity. In this case it's an enemy.
```
Entity "Guard"
{
  Health 100
  Damage 20
  Alert 120
  Speed 8
  AttackDelay 70
  AlertRange 4
  AttackSound "EnemyPistol.wav"
  SeeSound "Achtung.wav"
  DeathSound ""
  PainSound ""

  States
  {
    Spawn:
      GIDLE A 8 A_Look
      Loop
    See:
      GWALK ABCD 7 A_Chase
      Loop
    Attack:
      GATT AB 8
      GATT C 0 A_FaceTarget
      GATT C 8 A_EntityAttack
      GATT BA 8
      Goto See
    Death:
      GDIE A 8 A_Scream
      GDIE BCDE 8
      Stop
    Pain:
      GHIT A 0 A_Pain
      GHIT AA 8
      Goto See
  }
}
```

You can use entities to make shootable objects as well, there will be an example here later on.

To see what these actions do go look at the list of [Action functions](https://github.com/vladimirdabic/rcengine/wiki/Action-Functions)