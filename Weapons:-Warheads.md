## [SendAirstrikeWarhead](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Warheads/SendAirstrikeWarhead.cs)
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

## [SpawnActorWarhead](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Warheads/SpawnActorWarhead.cs)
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