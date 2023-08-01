## [GiveRandomActorCrateAction](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/Crates/GiveRandomActorCrateAction.cs)
Spawns a random actor with the EligibleForRandomActorCrate trait, matching the 'type' when collected.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| ValidFactions (string) | Factions that are allowed to trigger this action. | null |
| Owner (string) | Override the owner of the newly spawned unit: e.g. Creeps or Neutral") | null |
| Type (string) | Valid `EligibleForRandomActorCrate` types this crate can pick from. | crateunit |


## [EligibleForRandomActorCrate](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Traits/EligibleForRandomActorCrate.cs)
Tag trait for `GiveRandomActorCrateAction` crate action.

| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Type (string) | The matching 'Type' property on the given `GiveRandomActorCrateAction`| crateunit |

### Use case:
You want to use this trait to define a list of certain actors, for a `GiveRandomActorCrateAction`. For example, if you want all infantry to be included in a `GiveRandomActorCrateAction` for type "infantry", then you would give all infantry actors the `EligibleForRandomActorCrate` with the type set to "infantry".

	^Infantry:
		EligibleForRandomActorCrate:
			Type: infantry

	CRATE:
		GiveRandomActorCrateAction@creepinfantry:
			Type: infantry
			Owner: Creeps