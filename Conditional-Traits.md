## [GrantConditionIfOwnerIsNeutral](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionIfOwnerIsNeutral.cs)
Grants a condition if the owner is the Neutral player. 

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |


Example


	GrantConditionIfOwnerIsNeutral:
		Condition: i_am_neutral
	Wanders@neutral:
		RequiresCondition: i_am_neutral


## [GrantConditionOnMinelaying](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionOnMinelaying.cs)
Grants a condition when a [Minelayer](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Minelayer.cs) is laying mines.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |


## [GrantConditionWhileProducing](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionWhileProducing.cs)
Grants a condition to the actor when it's [ProductionQueue](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Player/ProductionQueue.cs) is producing.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |


## [GrantTimedCondition](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantTimedCondition.cs)
When it's activated, this gives a condition to the actor for a limited time.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |
| Duration (int) | Number of ticks to wait before revoking the condition. | 50 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
| PauseOnCondition (string, optional) | What condition pauses this trait? | null |