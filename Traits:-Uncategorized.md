## [AutoDeployer](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/AutoDeployer.cs)
Allow this actor to automatically issue deploy orders on selected events. Requires the AutoDeployManager trait on the player actor. This trait only seems to works for bots, as was it's apparent original intention.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| DeployTrigger | Events leading to the actor getting uncloaked. Possible values are: `None`, `Attack`, `Damage`, `Heal`, `Periodically`, `BecomingIdle`. | Attack, Damage |
| DeployChance (int) | Percentage of 100 chance of deploying when the trigger activates. | 50 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| DeployTicks (int) | Delay between two successful deploy orders. | 2500 |
| UndeployTicks (int) | Delay to wait for the actor to undeploy (if capable to) after a successful deploy. | 450 |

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