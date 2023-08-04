Remember to include `ValidTargets` / `InvalidTargets` and `ImpactActors` when using some of these.

## [FireFragment](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Warheads/FireFragmentWarhead.cs)
Fires `Weapon` at a directly specified target position and/or rotation relative to the warhead explosion. The amount of fragments fired is dependent on how many `Offsets` are defined. This could be used for cone damage areas  or just a nicer effect than Cluster.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Weapon (required) | What weapon to fire when this warhead explodes. | null |
| Chance (int) | Percentage chance of the fragment weapon to be fired. | 100 |
| Offsets (WVec, set) | Target offset relative to the warhead explosion. | 0,0,0 |
| UseZOffsetAsAbsoluteHeight (bool) | If set, Offset's Z value will be used as absolute height instead of explosion height. | false |
| AroundTarget (bool) | Should the weapons be fired around the intended target or at the explosion's epicenter? | false |
| Rotate (bool) | Rotate the fragment weapon based on the impact orientation. | false |

## [FireShrapnel](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Warheads/FireShrapnelWarhead.cs)
Fires `Weapon` `Amount` times at a random distance between the chosen weapon's 'MinRange' and 'Range' property, from the warhead's position. This can be configured to directly target nearby actors as well. This could be used for a Cluster weapon that guarantees hits on nearby targets.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Weapon (required) | What weapon to fire when this warhead explodes. | null |
| Amount (int, range) | The amount of times to fire the weapon. 2 values indicates a random number range. | 1 |
| AimChance (int) | The percentage of aiming this shrapnel to a suitable target actor. | 0 |
| AimTargetStances | What diplomatic stances can be targeted by the shrapnel. Can be: 'Ally', 'Neutral', 'Enemy' | Ally, Neutral, Enemy |
| ThrowWithoutTarget (bool) | Allow this shrapnel to be thrown randomly when no targets found. | true |
| AllowDirectHit (bool) | Should the shrapnel hit the direct target? | false |
| AroundTarget (bool) | Should the weapons be fired around the intended target or at the explosion's epicenter? | false |
| TargetActorCenter (bool) | Does this weapon aim at the target's center regardless of other targetable offsets? | false |


## [GlobalWeaponExplode](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Warheads/GlobalWeaponExplodeWarhead.cs)
Triggers a weapon explosion on all appropriate actors using `ValidTargets` on the map. Note that this warhead is a HUGE HACK. Use it on your own risk!
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Weapon (required) | What weapon to fire when this warhead explodes. | null |

## [SendAirstrike](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Warheads/SendAirstrikeWarhead.cs)
This warhead sends an airstrike at the target location.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Mode | The mode the airstrike should behave. Available options are `Target` (where the plane attacks the weapon's target) and `Position`. | Target |
| RandomizeAircraftFacing (bool) | Should the aircraft fly in from a random edge of the map or use the firer's facing? | false |
| UnitType (string, required) | Actor to use for the airstrike. ie. BADR | null |
| SquadSize (int) | How many actors to spawn for the airstrike squad? | 1 |
| SquadOffset (WVec) | Distance between each actor spawned | -1536, 1536, 0 |
| QuantizedFacings (int) | | 32 |
| Cordon (WDist) | How long is the attack? | 5120 |

## [SpawnActor](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Warheads/SpawnActorWarhead.cs)
Spawn actors upon explosion. Don't use this with buildings.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Range (int) | The cell range to try place the actor. | 10 |
| Actors (string, set, required) | Spawn these units. Define this like paradrop support power. ie. e1,e1,e1,e3,e3 | null |
| Paradrop (bool) | Try to parachute the actors. When unset, actors will just fall down visually using FallRate. Requires the `Parachutable` trait on all actors if set. | false |
| FallRate (int) | | 130 |
| ForceGround (bool) | Always spawn the actors on the ground. | false |
| OwnerType | Owner of the spawned actor. Can be: `InternalName`, `Attacker` | Attacker |
| InternalOwner (string) | Map player to use when 'InternalName' is defined on 'OwnerType'. | Neutral |
| Image (string) | The image to use of an optional animation played at the spawning location. | null |
| Sequence (string) | Sequence of the optional animation played at the spawning location. | null |
| Palette (string) | Palette to use for the animation. | effect |
| Sounds (string, set) | List of sounds that can be played at the spawning location. | null |


## [SpawnRandomActor](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Warheads/SpawnRandomActorWarhead.cs)
This works essentially the same as the [SpawnActor](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Weapons:-Warheads#spawnactor) and uses mostly the same properties.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| RandomActors (string, set, required) | Spawn one of these units. Define this like paradrop support power. ie. 1tnk,2tnk,3tnk,4tnk | null |
