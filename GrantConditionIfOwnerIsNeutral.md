Grants a condition if the owner is the Neutral player.

Properties
- Condition: The condition to grant.

Example


	GrantConditionIfOwnerIsNeutral:
		Condition: i_am_neutral
	Wanders@neutral:
		RequiresCondition: i_am_neutral
