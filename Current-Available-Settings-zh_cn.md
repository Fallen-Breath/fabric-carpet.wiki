# Carpet Mod 设置
## antiCheatDisabled
Prevents players from rubberbanding when moving too fast  
... or being kicked out for 'flying'  
Puts more trust in clients positioning  
Increases player allowed mining distance to 32 blocks  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`, `SURVIVAL`  
  
## carpets
Placing carpets may issue carpet commands for non-op players  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `SURVIVAL`  
  
## chainStone
Chains will stick to each other on the long ends  
and will stick to other blocks that connect to them directly.  
With stick_to_all: it will stick even if not visually connected  
* 类型: `String`  
* 默认值: `false`  
* 要求 选项: `true`, `false`, `stick_to_all`  
* 分类: `EXPERIMENTAL`, `FEATURE`  
  
## cleanLogs
Removes abnoxious messages from the logs  
Doesn't display 'Maximum sound pool size 247 reached'  
Which is normal with decent farms and contraptions  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `SURVIVAL`, `CLIENT`  
* 附加说明:  
  * Its a client command so can be issued when connecting to non-carpet servers. In client-server setting it will only affect the executing player, so each player needs to type it separately for the desired effect  
  
## combineXPOrbs
XP orbs combine with other into bigger orbs  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## commandDistance
Enables /distance command to measure in game distance between points  
Also enables brown carpet placement action if 'carpets' rule is turned on as well  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandDraw
Enables /draw commands  
... allows for drawing simple shapes or  
other shapes which are sorta difficult to do normally  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandInfo
Enables /info command for blocks  
Also enables gray carpet placement action  
if 'carpets' rule is turned on as well  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandLog
Enables /log command to monitor events via chat and overlays  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandPerimeterInfo
Enables /perimeterinfo command  
... that scans the area around the block for potential spawnable spots  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandPlayer
Enables /player command to control/spawn players  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandProfile
Enables /profile command to monitor game performance  
subset of /tick command capabilities  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandScript
Enables /script command  
An in-game scripting API for Scarpet programming language  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`, `SCARPET`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandScriptACE
Enables restrictions for arbitrary code execution with scarpet  
Users that don't have this permission level  
won't be able to load apps or /script run  
* 类型: `String`  
* 默认值: `ops`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`, `SCARPET`  
* 附加说明:  
  * Also controls permission level of commands executed via `run()`  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandSpawn
Enables /spawn command for spawn tracking  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandTick
Enables /tick command to control game clocks  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## commandTrackAI
Allows to track mobs AI via /track command  
* 类型: `String`  
* 默认值: `true`  
* 建议 选项: `true`, `false`, `ops`  
* 分类: `COMMAND`  
* 附加说明:  
  * It has an accompanying command  
  * Can be limited to 'ops' only, or a custom permission level  
  
## creativeFlyDrag
Creative air drag  
Increased drag will slow down your flight  
So need to adjust speed accordingly  
With 1.0 drag, using speed of 11 seems to matching vanilla speeds.  
Purely client side setting, meaning that  
having it set on the decicated server has no effect  
but this also means it will work on vanilla servers as well  
* 类型: `double`  
* 默认值: `0.09`  
* 要求 选项:   
* 分类: `CREATIVE`, `CLIENT`  
* 附加说明:  
  * Must be between 0 and 1  
  * Its a client command so can be issued when connecting to non-carpet servers. In client-server setting it will only affect the executing player, so each player needs to type it separately for the desired effect  
  
## creativeFlySpeed
Creative flying speed multiplier  
Purely client side setting, meaning that  
having it set on the decicated server has no effect  
but this also means it will work on vanilla servers as well  
* 类型: `double`  
* 默认值: `1.0`  
* 要求 选项:   
* 分类: `CREATIVE`, `CLIENT`  
* 附加说明:  
  * Must be a positive number  
  * Its a client command so can be issued when connecting to non-carpet servers. In client-server setting it will only affect the executing player, so each player needs to type it separately for the desired effect  
  
## creativeNoClip
Creative No Clip  
On servers it needs to be set on both   
client and server to function properly.  
Has no effect when set on the server only  
Can allow to phase through walls  
if only set on the carpet client side  
but requires some trapdoor magic to  
allow the player to enter blocks  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`, `CLIENT`  
* 附加说明:  
  * Its a client command so can be issued when connecting to non-carpet servers. In client-server setting it will only affect the executing player, so each player needs to type it separately for the desired effect  
  
## ctrlQCraftingFix
Dropping entire stacks works also from on the crafting UI result slot  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `BUGFIX`, `SURVIVAL`  
  
## customMOTD
Sets a different motd message on client trying to connect to the server  
use '_' to use the startup setting from server.properties  
* 类型: `String`  
* 默认值: `_`  
* 建议 选项: `_`  
* 分类: `CREATIVE`  
  
## defaultLoggers
sets these loggers in their default configurations for all new players  
use csv, like 'tps,mobcaps' for multiple loggers, none for nothing  
* 类型: `String`  
* 默认值: `none`  
* 建议 选项: `none`, `tps`, `mobcaps,tps`  
* 分类: `CREATIVE`, `SURVIVAL`  
  
## desertShrubs
Saplings turn into dead shrubs in hot climates and no water access  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## explosionNoBlockDamage
Explosions won't destroy blocks  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`, `TNT`  
  
## extremeBehaviours
Edge cases are as frequent as common cases, for testing only!!  
Velocities of items from dispensers, blaze projectiles, fireworks   
Directions of fireballs, wither skulls, fishing bobbers,   
items dropped from blocks and inventories, llamas spit, triggered trap horses  
Damage dealt with projectiles  
Blaze aggro sensitivity  
Mobs spawned follow range  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`  
  
## fastRedstoneDust
Lag optimizations for redstone dust  
by Theosib  
.. also fixes some locational behaviours or vanilla redstone MC-11193  
so behaviour of locational vanilla contraptions is not guaranteed  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `EXPERIMENTAL`, `OPTIMIZATION`  
  
## fillLimit
Customizable fill/clone volume limit  
* 类型: `int`  
* 默认值: `32768`  
* 建议 选项: `32768`, `250000`, `1000000`  
* 分类: `CREATIVE`  
* 附加说明:  
  * You must choose a value from 1 to 20M  
  
## fillUpdates
fill/clone/setblock and structure blocks cause block updates  
* 类型: `boolean`  
* 默认值: `true`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`  
  
## flatWorldStructureSpawning
Allows structure mobs to spawn in flat worlds  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `EXPERIMENTAL`, `CREATIVE`  
  
## flippinCactus
Players can flip and rotate blocks when holding cactus  
Doesn't cause block updates when rotated/flipped  
Applies to pistons, observers, droppers, repeaters, stairs, glazed terracotta etc...  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`, `SURVIVAL`, `FEATURE`  
  
## fogOff
Removes fog from client in the nether and the end  
Improves visibility, but looks weird  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CLIENT`  
* 附加说明:  
  * Its a client command so can be issued when connecting to non-carpet servers. In client-server setting it will only affect the executing player, so each player needs to type it separately for the desired effect  
  
## forceloadLimit
Customizable forceload chunk limit  
* 类型: `int`  
* 默认值: `256`  
* 建议 选项: `256`  
* 分类: `CREATIVE`  
* 附加说明:  
  * You must choose a value from 1 to 20M  
  
## hardcodeTNTangle
Sets the horizontal random angle on TNT for debugging of TNT contraptions  
Set to -1 for default behavior  
* 类型: `double`  
* 默认值: `-1.0`  
* 建议 选项: `-1`  
* 分类: `TNT`  
* 附加说明:  
  * Must be between 0 and 2pi, or -1  
  
## hopperCounters
hoppers pointing to wool will count items passing through them  
Enables /counter command, and actions while placing red and green carpets on wool blocks  
Use /counter <color?> reset to reset the counter, and /counter <color?> to query  
In survival, place green carpet on same color wool to query, red to reset the counters  
Counters are global and shared between players, 16 channels available  
Items counted are destroyed, count up to one stack per tick per hopper  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `COMMAND`, `CREATIVE`, `FEATURE`  
* 附加说明:  
  * It has an accompanying command  
  
## huskSpawningInTemples
Only husks spawn in desert temples  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## interactionUpdates
placing blocks cause block updates  
* 类型: `boolean`  
* 默认值: `true`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`  
  
## lagFreeSpawning
Spawning requires much less CPU and Memory  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `OPTIMIZATION`  
  
## language
sets the language for carpet  
* 类型: `String`  
* 默认值: `zh_cn`  
* 建议 选项: `none`, `zh_cn`, `zh_tw`  
* 分类: `FEATURE`  
  
## leadFix
Fixes leads breaking/becoming invisible in unloaded chunks  
You may still get visibly broken leash links on the client side, but server side the link is still there.  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `BUGFIX`  
  
## maxEntityCollisions
Customizable maximal entity collision limits, 0 for no limits  
* 类型: `int`  
* 默认值: `0`  
* 建议 选项: `0`, `1`, `20`  
* 分类: `OPTIMIZATION`  
* 附加说明:  
  * Must be a positive number  
  
## mergeTNT
Merges stationary primed TNT entities  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `TNT`  
  
## missingTools
Glass can be broken faster with pickaxes  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `SURVIVAL`  
  
## movableBlockEntities
Pistons can push block entities, like hoppers, chests etc.  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `EXPERIMENTAL`, `FEATURE`  
  
## onePlayerSleeping
One player is required on the server to cause night to pass  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `SURVIVAL`  
  
## optimizedTNT
TNT causes less lag when exploding in the same spot and in liquids  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `TNT`  
  
## persistentParrots
Parrots don't get of your shoulders until you receive proper damage  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `SURVIVAL`, `FEATURE`  
  
## piglinsSpawningInBastions
Piglins will respawn in bastion remnants  
Includes piglins, brutes, and a few hoglins  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## placementRotationFix
fixes block placement rotation issue when player rotates quickly while placing blocks  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `BUGFIX`  
  
## portalCreativeDelay
Amount of delay ticks to use a nether portal in creative  
* 类型: `int`  
* 默认值: `1`  
* 建议 选项: `1`, `40`, `80`, `72000`  
* 分类: `CREATIVE`  
* 附加说明:  
  * You must choose a value from 1 to 72000  
  
## portalSurvivalDelay
Amount of delay ticks to use a nether portal in survival  
* 类型: `int`  
* 默认值: `80`  
* 建议 选项: `1`, `40`, `80`, `72000`  
* 分类: `SURVIVAL`  
* 附加说明:  
  * You must choose a value from 1 to 72000  
  
## pushLimit
Customizable piston push limit  
* 类型: `int`  
* 默认值: `12`  
* 建议 选项: `10`, `12`, `14`, `100`  
* 分类: `CREATIVE`  
* 附加说明:  
  * You must choose a value from 1 to 1024  
  
## quasiConnectivity
Pistons, droppers and dispensers react if block above them is powered  
* 类型: `boolean`  
* 默认值: `true`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`  
  
## railPowerLimit
Customizable powered rail power range  
* 类型: `int`  
* 默认值: `9`  
* 建议 选项: `9`, `15`, `30`  
* 分类: `CREATIVE`  
* 附加说明:  
  * You must choose a value from 1 to 1024  
  
## renewableBlackstone
Nether basalt generator without soul sand below   
  .. will convert into blackstone instead  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## renewableCoral
Coral structures will grow with bonemeal from coral plants  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## renewableSponges
Guardians turn into Elder Guardian when struck by lightning  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## rotatorBlock
Cactus in dispensers rotates blocks.  
Rotates block anti-clockwise if possible  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`, `DISPENSER`  
  
## scriptsAutoload
Scarpet script from world files will autoload on server/world start   
if /script is enabled  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `SCARPET`  
  
## shulkerSpawningInEndCities
Shulkers will respawn in end cities  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## silverFishDropGravel
Silverfish drop a gravel item when breaking out of a block  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `FEATURE`  
  
## smoothClientAnimations
smooth client animations with low tps settings  
works only in SP, and will slow down players  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`, `SURVIVAL`, `CLIENT`  
* 附加说明:  
  * Its a client command so can be issued when connecting to non-carpet servers. In client-server setting it will only affect the executing player, so each player needs to type it separately for the desired effect  
  
## spawnChunksSize
Changes size of spawn chunks  
Defines new radius  
setting it to 0 - disables spawn chunks  
* 类型: `int`  
* 默认值: `11`  
* 建议 选项: `0`, `11`  
* 分类: `CREATIVE`  
  
## stackableShulkerBoxes
Empty shulker boxes can stack to 64 when dropped on the ground  
To move them around between inventories, use shift click to move entire stacks  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `SURVIVAL`, `FEATURE`  
  
## summonNaturalLightning
summoning a lightning bolt has all the side effects of natural lightning  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`  
  
## superSecretSetting
Gbhs sgnf sadsgras fhskdpri!  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `EXPERIMENTAL`  
  
## tntDoNotUpdate
TNT doesn't update when placed against a power source  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`, `TNT`  
  
## tntPrimerMomentumRemoved
Removes random TNT momentum when primed  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`, `TNT`  
  
## tntRandomRange
Sets the tnt random explosion range to a fixed value  
Set to -1 for default behavior  
* 类型: `double`  
* 默认值: `-1.0`  
* 建议 选项: `-1`  
* 分类: `TNT`  
* 附加说明:  
  * optimizedTNT must be enabled  
  * Cannot be negative, except for -1  
  
## viewDistance
Changes the view distance of the server.  
Set to 0 to not override the value in server settings.  
* 类型: `int`  
* 默认值: `0`  
* 建议 选项: `0`, `12`, `16`, `32`  
* 分类: `CREATIVE`  
* 附加说明:  
  * You must choose a value from 0 (use server settings) to 32  
  
## xpNoCooldown
Players absorb XP instantly, without delay  
* 类型: `boolean`  
* 默认值: `false`  
* 要求 选项: `true`, `false`  
* 分类: `CREATIVE`  
  


