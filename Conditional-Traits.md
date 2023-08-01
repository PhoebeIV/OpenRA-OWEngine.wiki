[GrantConditionIfOwnerIsNeutral](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Conditions/GrantConditionIfOwnerIsNeutral.cs). Grants a condition if the owner is the Neutral player. 

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Condition (string) | The condition to grant. | null |


Example


	GrantConditionIfOwnerIsNeutral:
		Condition: i_am_neutral
	Wanders@neutral:
		RequiresCondition: i_am_neutral
