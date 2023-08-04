## [AutoDeployer](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/AutoDeployer.cs)
Allow this actor to automatically issue deploy orders on selected events. Requires the AutoDeployManager trait on the player actor. This trait only seems to works for bots, as was it's apparent original intention.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| DeployTrigger | Events leading to the actor getting uncloaked. Possible values are: `None`, `Attack`, `Damage`, `Heal`, `Periodically`, `BecomingIdle`. | Attack, Damage |
| DeployChance (int) | Percentage of 100 chance of deploying when the trigger activates. | 50 |
| DeployTicks (int) | Delay between two successful deploy orders. | 2500 |
| UndeployTicks (int) | Delay to wait for the actor to undeploy (if capable to) after a successful deploy. | 450 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |

### Use case
Prefilled APCs that can only be built by AI players, or vehicles that require deployment to attack.

## [BaseSpawnerMaster](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/BaseSpawnerMaster.cs) / [Slave](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/BaseSpawnerSlave.cs)
Base trait class for traits that is a Master and controls Slave actors. ie. The Angry mob, or Protoss Carrier. *Not sure if you can actually use these base traits, and may need to use either MobSpawner or Carrier traits.*

### BaseSpawnerMaster
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Actors (string, set) | Spawn these units. Define this like paradrop support power. ie. e1,e1,e1,e3,e3 | null |
| SpawnOffset (WVec) | Place slave `Actors` will be created. | 0,0,0 |
| InitialActorCount (int) | Slave actors to contain upon creation. Set to -1 to start with full slaves. | -1 |
| ArmamentNames (string, set) | Name of the armaments that grant this condition. *Not sure what this is used for; it's not referenced all the code.* | primary |
| SlaveDisposalOnKill | What happens to the slaves when the master is killed? Can be: `DoNothing`, `KillSlaves`, `GiveSlavesToAttacker` | KillSlaves |
| NoRegeneration (bool) | Allow missing or killed slaves to regenerate? | false |
| SpawnAllAtOnce (bool) | Spawn all slaves at once when regenerating slaves, instead of one by one? | false |
| RespawnTicks (int) | Spawn regen delay, in ticks | 150 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |

### BaseSpawnerSlave
Attach this to an actor spawned by a SpawnerMaster.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| MasterDeadCondition (string) | The condition to grant to slaves when the master actor is killed. | null |
| AllowOwnerChange (bool) | Can these actors be mind controlled or captured? | false |
| DamageTypes (string) | Types of damage this actor explodes with due to an unallowed slave action. Leave empty for no damage types. | null |
| GrantConditionWhenMasterIsDisabled | The condition to grant when the master trait is disabled. Example: BaseSpawnerMaster has been disabled by a missing prerequisite. | null |
| GrantConditionWhenMasterIsPaused | The condition to grant when the master trait is paused. Example: BaseSpawnerMaster has been disabled by an EMP or Low power. | null |

## [CarrierMaster](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/CarrierMaster.cs) / [Slave](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/CarrierSlave.cs)
This actor can spawn actors that should have the CarrierSlave trait on them. Said actors will return to the CarrierMaster to rearm. 

### CarrierMaster
Refer to the [BaseSpawnerMaster](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Uncategorized#basespawnermaster) trait for additional properties.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| SpawnIsMissile (bool) | Slave is a missile that dies and not return. | false |
| SpawnRearmDelay (int) | When docked, in ticks how long does it take for the Slaves to rearm? | 150 |
| LaunchingCondition (string) | The condition to grant to self right after launching a spawned unit. | null |
| LaunchingTicks (int) | After this many ticks, we remove the condition. | 15 |
| InstantRepair (bool) | Instantly repair Slaves when they return? | true |
| LoadedCondition (string) | The condition to grant to self while spawned units are loaded. Condition can stack with multiple spawns. | null |
| SpawnContainConditions (string, dictionary) | Conditions to grant when specified actors are contained inside the transport.  A dictionary of [actor id]: [condition].  | null |

### CarrierSlave
Refer to the [BaseSpawnerSlave](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Uncategorized#basespawnerslave) trait for additional properties.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| LandingDistance (WDist) | Move this close to the spawner, before entering it. | 5c0 |

## [MobSpawnerMaster](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/MobSpawnerMaster.cs) / [Slave](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/MobSpawnerSlave.cs)
This actor can spawn actors that should have the MobSpawnerSlave trait on them.

### MobSpawnerMaster
Refer to the [BaseSpawnerMaster](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Uncategorized#basespawnermaster) trait for additional properties. Note: *AggregateHealth doesn't work and will crash.* 
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| ExitByBudding (bool) | Spawn at a member, not the nexus? | true |
| SlavesHaveFreeWill (bool) Can the slaves be controlled independently? | false |
| AggregateHealth (bool) | This is a dummy spawner like in C&C Generals and use virtual position and health. | False |
| AggregateHealthUpdateDelay (int) | Just a visual parameter, doesn't affect the game. | 17 |

### MobSpawnerSlave
Attach this to an actor spawned by a MobSpawnerMaster. No properties - refer to the [BaseSpawnerSlave](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Uncategorized#basespawnerslave) trait for additional properties.

## [ChronoResourceDelivery](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/ChronoResourceDelivery.cs)
When returning to a refinery to deliver resources, this actor will teleport if possible. Requires Harvester trait attached.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| CheckTeleportDelay (int) | The number of ticks between each check to see if we can teleport to the refinery. | 10 |
| Image (string) | Image used for the teleport effects. Defaults to the actor's type. | null |
| WarpInSequence (string) | Sequence used for the effect played where the harvester jumped from. | null |
| WarpOutSequence (string) | Sequence used for the effect played where the harvester jumped to. | null |
| Palette (string) | Palette to render the warp in/out sprites in. | effect |
| WarpInSound (string) | Sound to play where the harvester jumped from. | null |
| WarpOutSound (string) | Sound to play where the harvester jumped to. | null |
| AudibleThroughFog (bool) | Does the sound play under shroud or fog? | true |
| SoundVolume (float) | Volume the WarpInSound and WarpOutSound played at. | 1.0 |
| ExposeInfectors (bool) | *Not in use* | true | 
| Condition (string) | The condition to grant during teleport. | null |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |


## [ConvertsDamageToHealth](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/ConvertsDamageToHealth.cs)
Health gained per damage dealt. Essentially leech/vampire/lifesteal.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| DamagePercentConverted (int) | Percentage of damage dealt that is converted to health. | 100 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |


## [DoesNotBlock](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/DoesNotBlock.cs)
Actor with this trait can be passed through by actors with the specified target types.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| TargetTypes (string, set) | Target types to allow to pass through. | null |

### Use case
Could be used for line build walls that can be traversed.


## [ExplodeWeapon](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/ExplodeWeapon.cs)
Explodes a weapon at the actor's position when enabled. `ReloadDelay`/`BurstDelays` in the defined weapon are used as explosion intervals.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Weapon (string, required) | The weapon defined in /weapons to fire. | null |
| ResetReloadWhenEnabled (bool) | Reset reload delay when the trait is turned on? | true |
| AmmoPoolName (string) | Which limited ammo pool (if present) should this weapon be assigned to. | null |
| LocalOffset (WVec) | Explosion offset relative to actor's position. | 0,0,0 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |

### Use case
Currently used on SeedsResource nodes to remove Zerg Creep from blocking them.


## [Mirage, MirageTarget, MirageTooltip](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Mirage.cs)

### Mirage
This actor can appear as a different actor in specific situations.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| InitialDelay (int) | Time in ticks for the initial mirage effect. | 25 |
| RevealDelay (int) | Time in ticks for the reveal. | 25 |
| RevealOn | Events leading to the actor getting revealed. Possible values are: `Attack`, `Move`, `Unload`, `Infiltrate`, `Demolish`, `Dock`, `Damage`, `Heal` and `SelfHeal`. | Attack, Unload, Infiltrate, Demolish, Dock | 
| EffectiveOwner (string) | Map player to use as an effective owner when actor is a mirage. | Neutral |
| MirageCondition (string) | Granted when the mirage is active. | null | 
| DefaultTargetTypes (string) | Fallback to these actors if no actor with `MirageTarget` exist on the map. | null |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |

### MirageTarget
Tag trait for trees (or any actor) used as mirage. No properties.

### MirageTooltip
Overrides the default Tooltip to aid in deceiving enemy players.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |

## [PeriodicProducer](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/PeriodicProducer.cs)
Periodically produces an actor without using the standard production queue.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Actors (string, set, required) | Actors to produce. Define this like paradrop support power. ie. e1,e1,e1,e3,e3 | null |
| Type (string, required) | Production queue type to use. ie. Infantry | null |
| ReadyAudio (string) | Notification played when production is activated. As per defined in notifications.yaml | null |
| BlockedAudio (string) | Notification played when an exit is blocked. As per defined in notifications.yaml | null |
| ChargeDuration (int) | Duration (in ticks) between productions. | 1000 |
| ResetTraitOnEnable (bool) | Reset the `ChargeDuration` when this trait is enabled? | false |
| ShowSelectionBar (bool) | Show a build progress bar? | false | 
| ChargeColor (color) | Color of the progress  bar. | FF8C00 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |

## [PointDefense](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/PointDefense.cs)
This actor can destroy weaponry. Currently supported projectile types: Bullet, Missile, GravityBomb
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Armament (string, required) | Armament trait `Name` to use for point defense. ie. primary | null |
| PointDefenseTypes (string, set) | What kind of projectiles can this actor shoot at. | null |
| ValidStances | What diplomatic stances are affected. Can be: `None`, `Neutral`, `Ally`, `Enemy` | Neutral, Enemy |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |

## [ResourceCrusher](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/ResourceCrusher.cs)
Allows the actor to crush and refine resources.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| ResourceType (string) | The resource this actor can crush. | null |
| ValueModifier (int) | Percentage of the resource value earned. | 100|
| ShowTicks (bool) | Show visual for resources earned. | false | 
| TickLifetime (int) | Time in ticks the visual lasts. | 30 |
| NotifyOtherActors (bool) | Notify other actors (purifiers etc) on successful crushing. | false |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |


## [Shielded](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Shielded.cs)
Grants a shield with its own health pool. Main health pool is unaffected by damage until the shield is broken.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| MaxStrength (int) | The strength of the shield (amount of damage it will absorb). Set to -1 to default to actor's max HP | 1000 |
| RegenDelay (int) | Delay in ticks after absorbing damage before the shield will regenerate. | 0 |
| RegenAmount (int) | Amount to recharge at each interval. | 0 |
| RegenInterval (int) | Number of ticks between each `RegenAmount` recharged. | 25 |
| RemoveOnDisable (bool) | Deplete shields if the trait is disabled? | true |
| HideBarWhenFull (bool) | Hides selection bar when shield is at max strength. | false |
| ShowSelectionBar (bool) | Show the shield health bar when selected? | true |
| SelectionBarColor (color) | Color of the bar. | 80C8FF |
| ShieldsUpCondition (string) | Condition to grant when shields are active. | null |
| ShieldsDamagedCondition (string) | Condition to grant when shields are active but damaged. | null |
| BypassDamageTypes | DamageTypes that are able to bypass the shield and damage the actor directly. | null |
| OverrideDamageType | Mostly a hack, you preferably want this to be something not used by anything else. | null |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |


## [TeleportNetwork](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/TeleportNetwork.cs)
This actor can teleport actors like Nydus canals in SC1. Assuming static object.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Type (string, required) | Type of TeleportNetwork that pairs up, in order for it to work. *Note: Appears to not be in use* | null |
| ValidStances | PlayerRelationships requirement that targeted TeleportNetwork has to meet in order to teleport units. Can be: `None`, `Neutral`, `Ally`, `Enemy` | Ally |

## [TeleportNetworkPrimaryExit](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/TeleportNetworkPrimaryExit.cs)
Used with TeleportNetwork trait for primary exit designation.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| PrimaryCondition (string) | The condition to grant to self while this is the primary building. | null |
| SelectionNotification (string) | The speech notification to play when selecting a primary exit. | PrimaryBuildingSelected |
| PrimaryCursor (string) | Cursor to display to be able to select the primary building. | deploy |


## [TeleportNetworkTransportable](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/TeleportNetworkTransportable.cs)
Can use actors with the matching TeleportNetwork trait. *Note: Doesn't refer or check for the `Type` defined on the TeleportNetwork actor.*
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Voice (string) | Voice line to play when ordered to enter a `TeleportNetwork` actor | Action |
| EnterCursor (string) | Cursor shown when cursor is hovering over a `TeleportNetwork` actor | enter |
| EnterBlockedCursor (string) | | enter-blocked |


