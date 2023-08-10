## [GrantConditionIfOwnerIsNeutral](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionIfOwnerIsNeutral.cs)
Grants a condition if the owner is the Neutral player. 

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |


### Example


	GrantConditionIfOwnerIsNeutral:
		Condition: i_am_neutral
	Wanders@neutral:
		RequiresCondition: i_am_neutral


## [GrantConditionOnDamage](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionOnDamage.cs)
Grants a timed condition to the actor on taking damage.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |
| Duration (int) | Number of ticks to wait before revoking the condition. | 25 |
| DamageTypes (string, set) | The DamageTypes that trigger this condition | default |
| ValidRelationships | Valid relationships of the attacker for triggering the condition. Can be `Neutral`, `Enemy`, `Ally` | Neutral, Enemy |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |

## [GrantConditionOnMinelaying](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionOnMinelaying.cs)
Grants a condition when a [Minelayer](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Minelayer.cs) is laying mines. This condition is actually in the base OpenRA game but only recently added, so it's here in case it isn't in their documentation yet.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |


## [GrantConditionWhileProducing](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionWhileProducing.cs)
Grants a condition to the actor when it's [ProductionQueue](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Player/ProductionQueue.cs) is producing.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |

## [GrantDelayedCondition](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantDelayedCondition.cs)
Gives a condition to the actor after a delay.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |
| Delay (int) | Number of ticks to wait before granting the condition. Two values indicate a random delay range. | 50 |
| RevokeOnDisabled (bool) | If the trait is disabled, revoke the condition and reset the delay. | false |
| RevokeOnPaused (bool) | If the trait is paused, revoke the condition and reset the delay. | false |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |

### Use case
Currently used with the Zerg Hatchery, to give AI the Lair or Hive upgrade for free after a certain time of meeting the tech prerequisites, since for some reason they are no longer placing the plugs on that structure.

## [GrantPeriodicCondition](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantPeriodicCondition.cs)
When it's activated, grants a condition periodically.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |
| CooldownDuration (int) | The range of time (in ticks) with the condition being disabled. Enter 2 values to indicate a random range, ie. 500,1000 | 1000 |
| ActiveDuration (int) | The range of time (in ticks) with the condition being enabled. Enter 2 values to indicate a random range, ie. 500,1000 | 100 |
| StartsGranted (bool) | When this trait is activated, does it give the condition straight away? | false |
| ShowSelectionBar (bool) | Display a timer bar akin to the invulnerability or frenzy timer bar? | false |
| CooldownColor (color) | Color of the cooldown bar. | 8B0000 |
| ActiveColor (color) | Color of the active bar. | 8B008B |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |

### Use case
Currently used on resource nodes to have random 'bursts' of increased SeedsResource output.

## [GrantPeriodicConditionOnEvent](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantPeriodicConditionOnEvent.cs)
Activates based on the attached actor's actions. Grants a condition periodically. Mostly the same as the above, but StartsGranted is changed to StartsCharged.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |
| CooldownDuration (int) | The range of time (in ticks) with the condition being disabled. Enter 2 values to indicate a random range, ie. 500,1000 | 1000 |
| ActiveDuration (int) | The range of time (in ticks) with the condition being enabled. Enter 2 values to indicate a random range, ie. 500,1000 | 100 |
| Triggers | Events that trigger this trait.  Can be: None, Attack, Move, Damage, Heal. | Damage |
| StartsCharged (bool) | When this trait is activated, does it give the condition straight away? | false |
| ShowSelectionBar (bool) | Display a timer bar akin to the invulnerability or frenzy timer bar? | false |
| CooldownColor (color) | Color of the cooldown bar. | 8B0000 |
| ActiveColor (color) | Color of the active bar. | 8B008B |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |


## [GrantTimedCondition](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantTimedCondition.cs)
When it's activated, this gives a condition to the actor for a limited time.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |
| Duration (int) | Number of ticks to wait before revoking the condition. | 50 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |

## [GrantTimedConditionOnDeploy](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantTimedConditionOnDeploy.cs)
When it's activated, this gives a condition to the actor for a limited time when it deploys. This could be used for a unit that can deploy only for a limited time.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| DeployingCondition (string) | The condition to grant while the deploying. | null |
| DeployedCondition (string, required) | The condition to grant when deployed. | null |
| CooldownTicks (int) | Cooldown in ticks until the unit can deploy. | 0 |
| DeployedTicks (int) | How long in ticks does this actor stay deployed? | 0 |
| DeployCursor (string) | Cursor to display when able to (un)deploy the actor. | deploy |
| DeployBlockedCursor (string) | Cursor to display when unable to (un)deploy the actor. | deploy-blocked |
| DeployAnimation (string) | Animation to play for deploying. | null |
| UndeployAnimation (string) | Animation to play for undeploying. | null |
| BodyNames (string) | Apply (un)deploy animations to sprite bodies with these names. | body |
| Facing (int) | Facing that the actor must face before deploying. Set to -1 to deploy regardless of facing. | -1 |
| DeploySound (string) | Sound to play when deploying. | null |
| UndeploySound (string) | Sound to play when undeploying. | null |
| StartsFullyCharged (bool) | When created, is the actor already deployed? | false |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |

## [GrantConditionOnOwnerName](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionOnOwnerName.cs)
Grant a condition if the actor's player name matches `PlayerName`

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |
| PlayerName (string) | Name of the player that the actor needs to belong to. | "Creeps" |

## [ParachuteCargoOnCondition](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/ParachuteCargoOnCondition.cs)
When this trait is activated, it will parachute its cargo.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| DropInterval (int) | Wait at least this many ticks between each drop. | 5 |
| DropRange (WDist) | Distance around the drop-point to unload troops. | 5c0 |
| ReturnToBase (bool) | Return to base when the drop is complete? | true|


## [TransformOnCondition](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/TransformOnCondition.cs)
When this trait is activated, it will transform IntoActor.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| IntoActor (string) | Actor type to transform into. | null |
| ForceHealthPercentage (int) | When transformed, force this health percentage? 0 will use the actor's health prior to transforming. | 0 |
| SkipMakeAnims (bool) | Skip the make animation? | true |
