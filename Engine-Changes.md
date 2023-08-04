Here's a list of the new traits we use in OW that is not in the current version of OpenRA, their properties and what they do.  Click header links for more information.

### [Conditional traits](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Conditions)
- GrantConditionIfOwnerIsNeutral
- GrantConditionOnMinelaying
- GrantConditionWhileProducing
- GrantDelayedCondition
- GrantPeriodicCondition
- GrantPeriodicConditionOnEvent
- GrantTimedCondition
- GrantTimedConditionOnDeploy
- ParachuteCargoOnCondition
- TransformOnCondition

### [Crate traits](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Crate)
- GiveRandomActorCrateAction / EligibleForRandomActorCrate

### [Multiplier traits](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Multipliers)
- ShieldRegenMultiplier

### [Support power traits](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Support-Powers)
- FireArmamentPower

### [General traits](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Uncategorized)
- AutoDeployer
- BaseSpawnerMaster / BaseSpawnerSlave
- CarrierMaster / CarrierSlave
- MobSpawnerMaster / MobSpawnerSlave
- ChronoResourceDelivery
- ConvertsDamageToHealth
- DoesNotBlock
- ExplodeWeapon
- Mirage
- PeriodicProducer
- PointDefense
- ResourceCrusher
- Shielded
- TeleportNetwork / TeleportNetworkPrimaryExit / TeleportNetworkTransportable

### [Warheads](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Weapons:-Warheads)
- FireFragment
- FireShrapnel
- GlobalWeaponExplode
- SendAirstrike
- SpawnActor
- SpawnRandomActor

### [Projectiles](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Weapons:-Projectiles)
- Bullet, Missile and GravityBomb have been edited to contain a `PointDefenseType` property. See [PointDefense](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Uncategorized#pointdefense).
- AthenaProjectile
- ElectricBolt