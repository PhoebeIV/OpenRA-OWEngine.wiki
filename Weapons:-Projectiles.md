## Changes to existing projectiles
- Bullet, Missile and GravityBomb have been edited to contain a `PointDefenseType` property. See [PointDefense](https://github.com/PhoebeIV/OpenRA-Engine/wiki/Traits:-Uncategorized#pointdefense).

## [AthenaProjectile](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Projectiles/AthenaProjectile.cs)
Dummy projectile exploding on/above the target actor/position after a specified delay.
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Altitude (WDist) | Explosion altitude added to target actor. | 0 |
| Delay (int) | Delay in ticks between firing and exploding. | 0 |

## [ElectricBolt](https://github.com/PhoebeIV/OpenRA-Engine/blob/bleed/OpenRA.Mods.Common/Projectiles/ElectricBolt.cs)
A fancy zappy effect!
| Property | Function | Default |
| :--------------------------------- | ----------------------------------- | ------------------------------: |
| Width (WDist) | Width of the zap. | 12 |
| ZOffset (int) | Equivalent to sequence ZOffset. Controls Z sorting. | 0 |
| Blockable (bool) | Beam can be blocked. | false |
| Duration (int) | The maximum duration (in ticks) of the beam's existence. | 5 |
| Inaccuracy (WDist) | The maximum/constant/incremental inaccuracy used in conjunction with the InaccuracyType property. | 0 |
| InaccuracyType | Controls the way inaccuracy is calculated. Possible values are `Maximum` - scale from 0 to max with range, `PerCellIncrement` - scale from 0 with range and `Absolute` - use set value regardless of range. | Maximum |
| Colors (color) | Colors of the zaps. The amount of zaps are the amount of colors listed here and `PlayerColorZaps`. | 5050FF, 5050FF, FFFFFF |
| PlayerColorZaps (int) | Additional zaps colored with the player's color. | 0 |
| PlayerColorZapAlpha (int, range, max 255) | Alpha to apply to player colored zaps. If two values are specified it will randomly select a value between the two values. | 255 |
| Distortion (int) | Initial distortion offset. | 0 |
| DistortionAnimation (int) | Distortion added per tick for duration of beam. | 0 |
| SegmentLength (WDist) | Maximum length per segment. | 320 |
| LaunchEffectImage (string) | Image containing launch effect sequence. | null |
| LaunchEffectSequence (string) | Sequence to play for the launch effect. | null |
| LaunchEffectPalette (string) | Palette of the launch effect. | effect |
| TrackTarget (bool) | Does the beam track the target while active. | false |