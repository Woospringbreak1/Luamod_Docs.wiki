# Examples

These examples serve both as demonstrations of the framework’s capabilities and as functional tests for integration. As a result, they showcase the most developed, practical, and reliable systems.

**Warning: programmer art ahead.**

## Scripted Weapons

### Laser Rifle

The laser rifle is a LuaGun that overrides standard Gun behaviour. It makes use of `API_Physics.BL_Raycast `and a line renderer to emulate a laser.
Heat builds up with use and is displayed on a side panel. If the rifle overheats, it must cool down before it can be fired again.

### Plasma Gun

The Plasma Gun fires LuaBehaviour-based plasma projectiles. Each projectile uses both collision detection and a backward-facing raycast to achieve significantly more reliable impact detection compared to SLZ’s `RigidBodyProjectile` class.

### Ak-X with ammo counter and fire selection

### Auto-turret

this turret uses `ConfigurableJoints` and an attached `LuaGun`to create a powerful defense turret.

## Movement Skills

### Spiderman webs

Allows the player to shoot webs that form a ConfigurableJoint between their hand and the point of impact, simulating a rope. If the web attaches to a non-kinematic Rigidbody, the player can either pull it, or be pulled by it depending on the relative mass.

### Jetpack

Modeled after _Abiotic Factor_ (10/10 - check it out) this jetpack will build up heat over time. An indicator on your avatars left arm will show the level of heat build up

### Teleportation

Modeled after _Vertigo 2_ this teleporter calculates an arc that runs through the players hand and an offset point. This allows the player to teleport to the top of small obstructions.


## File Access

### Game-state save and load 

This small examples saves the state of four buttons - each button controlling the color of a small light. This could easily be built into a level unlock system for a campaign or similar. This also serves as an example of how to integrate the circuit system into Lua. See the Security page for details on safe file access.

## Map tools 

### Circuits

### TextMeshPro 

## In-depth examples

### Boss Fight - Ancient Obelisk

Something Ancient rises from the depths. use mounted laser rifles to fight an overgrown Void Turret that utilizes three attacks - a powerful laser blast, a mortar shower and summoning skeletal minions. The boss implements a Finite State Machine to drive relatively complex behavior.

### The BoneRooms - procedurally generated maze

A twisting, ever growing collection of rooms at the deepest basement of the Void. The BoneRooms Pieces together a level from pre-defined sections to create an ever-changing map. While prefab-based lighting is theoretically possible I haven't managed to get it working - watch this space

## Utilities

### LuaResources 