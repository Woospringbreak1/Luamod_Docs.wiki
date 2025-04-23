# Examples

These examples serve both as demonstrations of the framework’s capabilities and as functional tests for integration. As a result, they showcase the most developed, practical, and reliable systems.

**Warning: programmer art ahead.**

## In-depth examples

### Boss Fight - Ancient Obelisk

Something Ancient rises from the depths. use mounted laser rifles to fight an overgrown Void Turret that utilizes three attacks - a powerful laser blast, a mortar shower and summoning skeletal minions. The boss implements a Finite State Machine to drive relatively complex behavior.
![image](https://github.com/user-attachments/assets/392d4ae9-9863-4a68-a4f2-9ac6a7a26ee9)

### The BoneRooms - procedurally generated maze

A twisting, ever growing collection of rooms at the deepest basement of the Void. The BoneRooms Pieces together a level from pre-defined sections to create an ever-changing map. While prefab-based lighting is theoretically possible I haven't managed to get it working - so it currently make uses of dynamic lights
![image](https://github.com/user-attachments/assets/5c6c84fc-c142-4fbf-a3fc-408f28928e1a)
![image](https://github.com/user-attachments/assets/53d4c819-57e6-4f77-9691-825e23776064)


## Scripted Weapons

### Laser Rifle

The laser rifle is a LuaGun that overrides standard Gun behaviour. It makes use of `API_Physics.BL_Raycast `and a line renderer to emulate a laser.
Heat builds up with use and is displayed on a side panel. If the rifle overheats, it must cool down before it can be fired again.
![](https://github.com/Woospringbreak1/Luamod_Docs/blob/main/docs/LaserCannon.gif)
### Plasma Gun

The Plasma Gun fires LuaBehaviour-based plasma projectiles. Each projectile uses both collision detection and a backward-facing raycast to achieve significantly more reliable impact detection compared to SLZ’s `RigidBodyProjectile` class.
![](https://github.com/Woospringbreak1/Luamod_Docs/blob/main/docs/PlasmaCannon.gif)
## Movement Skills

### Spiderman webs

Allows the player to shoot webs that form a ConfigurableJoint between their hand and the point of impact, simulating a rope. If the web attaches to a non-kinematic Rigidbody, the player can either pull it, or be pulled by it depending on the relative mass.

![](https://github.com/Woospringbreak1/Luamod_Docs/blob/main/docs/SpiderMan1.gif)
### Jetpack

Modeled after _Abiotic Factor_ (10/10 - check it out) this jetpack will build up heat over time. An indicator on your avatars left arm will show the level of heat build up
![](https://github.com/Woospringbreak1/Luamod_Docs/blob/main/docs/Jetpack.gif)
### Teleportation

Modeled after _Vertigo 2_ this teleporter calculates an arc that runs through the players hand and an offset point. This allows the player to teleport to the top of small obstructions.
![image](https://github.com/user-attachments/assets/b308ab53-0a4b-45ff-b080-588bf8e391a3)


## File Access

### Game-state save and load 

This small examples saves the state of four buttons - each button controlling the color of a small light. This could easily be built into a level unlock system for a campaign or similar. This also serves as an example of how to integrate the circuit system into Lua and how to trigger Lua functions using ULTEvents. See the Security page for details on safe file access.
![15bbae098c2b79ccd0f3520fd776a7e3](https://github.com/user-attachments/assets/2ce9a262-9347-41bd-b83a-a14d927fcb9d)

## Utilities

### LuaResources

The LuaResources class makes up for the inability to assign references and variables to LuaBehaviours in the unity editor. 
LuaResources functions as a dictionary that can be assigned to in the editor and stores the following types with `string` keys:

```
string
float
bool
UnityEngine.Object
```
 
![image](https://github.com/user-attachments/assets/d812b5f3-1520-46c6-bd3e-1aa5684874d9)

### Lua BoneMenu
BoneMenus can be defined through Lua code. This is used to enable and disable the movement skill scripts
![0ca5559185daa384654f2258f77e5716](https://github.com/user-attachments/assets/27d702c4-a744-41b8-907d-4ff181c5f088)

