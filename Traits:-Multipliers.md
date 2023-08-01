## [ShieldRegenMultiplier](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Multipliers/ShieldRegenMultiplier.cs)
Modifies the ShieldRegen Delay and Interval property of this actor's [Shielded](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Uncategorized#shielded) trait. 
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Modifier (int) | Percentage modifier to apply. | 100 |
| RequiresCondition (string, optional) | Does this trait require a condition? | null |
### Use case
This was used as a hacky implementation to make Protoss Shield Batteries actually recharge shields. Will look into doing it differently later, and have Shielded be able to calculate negative damage numbers.