For hooks to run, `hook.run` must be an implemented function. This function will be called with the hook name and any other arguments. If said function returns true, the default engine functionality behind it will be overridden, with a few exceptions below.

`Event` hooks are hooks on functions that create networked events. These events are used to relay most of the info about the game state to the client, and ones like EventBullet are usually ran in the same engine function that runs BulletCreate.

`HookInteger`, `HookFloat` etc describe arguments that can be edited, and will be passed to the original game engine function as their edited value. Normal types can be edited, but the game engine functions won't receive the new values.

**Note:**
- 🟠 = the default functionality behind the hook cannot be overridden. Usually called after something happens rather than before.
- Type? = this argument can be nil.

Name | Arguments | Details
--- | --- | ---
`AccountDeathTax` | **Account** account | Called when a disconnected account has died and their death tax is being taken.
`AccountTicketBegin` | int identifier, int ticket | Called when a player is joining and authenticating.
`AccountTicketFound` | **Account**? account | Called after an authenticating player either succeeded or failed to authenticate.
`AccountsSave` | | Called when `server.srk` is being saved.
`AreaCreateBlock` | int blockX, int blockY, int blockZ, **HookUnsignedInteger** flags | Called when a block is created during level loading.
`AreaDeleteBlock` | int blockX, int blockY, int blockZ | Called when a block is deleted during level loading.
`BulletCreate` | int type, **Vector** position, **Vector** velocity, **Player** player | Called when a bullet is created, either by Lua or the engine.
`BulletHitHuman` | **Human** human, **Bullet** bullet | Called when PhysicsBullets calls LineIntersectHuman, succeeds and checks extra stuff like player godmode, hit bones and LineIntersectResult.fraction.
`BulletMayHit` | **Bullet** bullet | 🟠 When inside PhysicsBullets, further things will be caused by this bullet (bullet hits, human damage, etc).
`BulletMayHitHuman` | **Bullet** bullet | 🟠 When inside LineIntersectHuman from PhysicsBullets, human damage, AI visibility checks will happen.
`CalculateEarShots` | **Connection** connection, **Player** player | Called when a connection's voice chat earshots are being calculated.
`CollideBodies` | **RigidBody** aBody, **RigidBody** bBody, **Vector** aLocalPos, **Vector** bLocalPos, **Vector** normal, float a, float b, float c, float d | Called when two rigid bodies are colliding. The meaning of the last 4 arguments is unknown.
`ConsoleAutoComplete` | `{ response = string }` data | 🟠 Called when the tab key is pressed in the terminal, for auto-complete. If `data.response` is changed, the console's current buffer will be changed to that string.
`ConsoleInput` | string input | 🟠 Called after enter is pressed in the terminal.
`CreateTraffic` | **HookInteger** amount | Called when ResetGame is called in server.type World.
`EconomyCarMarket` | | Called when car shops in world mode are updated.
`EventBullet` | int type, **Vector** position, **Vector** velocity, **Item** item
`EventBulletHit` | int hitType, **Vector** position, **Vector** normal
`EventMessage` | int speakerType, string message, int speakerID, int volumeLevel
`EventSound` | int soundType, **Vector** position, **HookFloat** volume, **HookFloat** pitch
`EventSoundItem` | **HookInteger** soundType, **Item** item, **HookFloat** volume, **HookFloat** pitch
`EventUpdateItemInfo` | **Item** item
`EventUpdatePlayerFinance` | **Player** player
`EventUpdatePlayer` | **Player** player
`EventUpdateVehicle` | **Vehicle** vehicle, int updateType, int partID, **Vector** position, **Vector** normal
`GrenadeExplode` | **Item** grenade
`HumanCollisionVehicle` | **Human** human, **Vehicle** vehicle | Called when a human is currently colliding with a vehicle.
`HumanCreate` | **Vector** position, **RotMatrix** rotation, **Player** player | Called on the creation of a human.
`HumanDamage` | **Human** human, int bone, int damage | Called when a human is being damaged.
`HumanDelete` | **Human** human
`HumanLimbInverseKinematics` | **Human** human, int trunkBoneID, int branchBoneID, **Vector** destination, **RotMatrix** destinationAxis, **Vector** _vecA, **HookFloat** _a, **HookFloat** rotation, **HookFloat** strength, **Vector** _vecB, **Vector** _vecC, **HookInteger** flags | A hook called on every humans' limb on Physics. Enables you to control where limbs will go. Required to make animations and many other constructs.
`InterruptSignal` | | 🟠 Called when Ctrl+C is pressed in the terminal, to clean up before exit.
`ItemComputerInput` | **Item** computer, int character | Called when a key or key combo is being entered into a computer.
`ItemCreate` | **ItemType** type, **Vector** position, **RotMatrix** rotation
`ItemDelete` | **Item** item
`ItemLink` | **Item** item, **Item**? childItem, **Human**? parentHuman, int slot
`LineIntersectHuman` | **Human** human, **Vector** posA, **Vector** posB | Called when a line is intersecting with a human, typically a bullet.
`LogicCoop` | | Logic for a barely broken legacy gamemode. Probably handles death checks on bots/players to reset game.
`LogicRace` | | Logic for a _mostly_ broken legacy gamemode. Should never be called in practice.
`LogicRound` | | Game logic for Round mode. Controls the round mission system and in-game timer.
`LogicTerminator` | | Game logic for Terminator mode. Controls the death announcements and in-game timer.
`LogicVersus` | | Game logic for Versus mode. Controls money in vault depositing and in-game timer. Spawns briefcases at start of round.
`LogicWorld` | | Game logic for World mode. Controls the mission system and in-game timer.
`Logic` | | Called every tick, handles logic. Gamemode logic functions will not run if overridden.
`PacketBuilding` | **Connection** connection | 🟠 When inside ServerSend, this is now the current connection whose outbound packet is being generated.
`PhysicsBullets` | | Logic and physics for all bullets.
`Physics` | | Simulates all the physics stuff.
`PhysicsRigidBodies` | | Simulates physics for all rigid bodies.
`PlayerAI` | **Player** bot | Does AI logic on a bot every tick.
`PlayerActions` | **Player** player | Called when a player's incoming actions are parsed.
`PlayerChat` | **Player** player, string message
`PlayerCreate` |
`PlayerDeathTax` | **Player** player | Called when a player has died and their death tax is being taken.
`PlayerDelete` | **Player** player
`PlayerGiveWantedLevel` | **Player** player, **Player** victim, **HookInteger** basePoints | Called when a player is given Wanted Level in world mode.
`PostAccountDeathTax` | **Account** account | 🟠
`PostAccountTicket` | **Account**? account | 🟠 Called after authentication is complete.
`PostAccountsSave` | | 🟠
`PostAreaCreateBlock` | int blockX, int blockY, int blockZ, int flags | 🟠
`PostAreaDeleteBlock` | int blockX, int blockY, int blockZ | 🟠
`PostBulletCreate` | **Bullet** bullet | 🟠
`PostCalculateEarShots` | **Connection** connection, **Player** player | 🟠
`PostEconomyCarMarket` | | 🟠
`PostEventBullet` | int type, **Vector** position, **Vector** velocity, **Item** item | 🟠
`PostEventBulletHit` | int hitType, **Vector** position, **Vector** normal | 🟠
`PostEventMessage` | int speakerType, string message, int speakerID, int volumeLevel | 🟠
`PostEventSound` | int soundType, **Vector** position, float volume, float pitch | 🟠
`PostEventSoundItem` | int soundType, **Item** item, float volume, float pitch
`PostEventUpdateItemInfo` | **Item** item | 🟠
`PostEventUpdatePlayerFinance` | **Player** player | 🟠
`PostEventUpdatePlayer` | **Player** player | 🟠
`PostEventUpdateVehicle` | **Vehicle** vehicle, int updateType, int partID, **Vector** position, **Vector** normal | 🟠
`PostGrenadeExplode` | **Item** grenade | 🟠
`PostHumanCollisionVehicle` | **Human** human, **Vehicle** vehicle | 🟠
`PostHumanCreate` | **Human** human | 🟠
`PostHumanDamage` | **Human** human, int bone, int damage | 🟠
`PostHumanDelete` | **Human** human | 🟠
`PostItemComputerInput` | **Item** computer, int character | 🟠
`PostItemCreate` | **Item** item | 🟠
`PostItemDelete` | **Item** item | 🟠
`PostItemLink` | **Item** item, **Item**? childItem, **Human**? parentHuman, int slot, bool worked | 🟠
`PostLevelCreate` | | 🟠
`PostLogicCoop` | | 🟠
`PostLogicRace` | | 🟠
`PostLogicRound` | | 🟠
`PostLogicTerminator` | | 🟠
`PostLogicVersus` | | 🟠
`PostLogicWorld` | | 🟠
`PostLogic` | | 🟠
`PostPhysicsBullets` | | 🟠
`PostPhysics` | | 🟠
`PostPhysicsRigidBodies` | | 🟠
`PostPlayerAI` | **Player** bot | 🟠
`PostPlayerActions` | **Player** player | 🟠
`PostPlayerCreate` | **Player** player | 🟠 The player does not yet have a nickname, ID, etc. set at this point.
`PostPlayerDeathTax` | **Player** player | 🟠
`PostPlayerDelete` | **Player** player | 🟠
`PostPlayerGiveWantedLevel` | **Player** player, **Player** victim, int basePoints | 🟠
`PostResetGame` | int reason | 🟠
`PostSendConnectResponse` | string address, int port, `{ message = string }` data | 🟠
`PostSendPacket` | string address, int port, int packetType, int packetSize | 🟠
`PostServerReceive` | | 🟠
`PostServerSend` | | 🟠
`PostTrafficCarAI` | **TrafficCar** trafficCar | 🟠
`PostTrafficCarDestination` | **TrafficCar** trafficCar, int a, int b, int c, int d | 🟠
`PostTrafficSimulation` | | 🟠
`PostVehicleCreate` | **Vehicle** vehicle | 🟠
`PostVehicleDamage` | **Vehicle** vehicle, int damage | 🟠
`PostVehicleDelete` | **Vehicle** vehicle | 🟠
`ResetGame` | int reason | Called on the resetting of the game. Happens on round reset, day reset, etc.
`SendConnectResponse` | string address, int port, `{ message = string }` data | Called when a player's connection failure response is being sent. `data.message` can be changed to alter the message that is sent.
`SendPacket` | string address, int port, int packetType, int packetSize | Called when a packet is being sent over the network.
`ServerReceive` | | Called when incoming packets are handled and server list pings are responded to.
`ServerSend` | | Builds and sends packets to all connections.
`TrafficCarAI` | **TrafficCar** trafficCar | Does AI logic on a traffic car every tick.
`TrafficCarDestination` | **TrafficCar** trafficCar, **HookInteger** a, **HookInteger** b, **HookInteger** c, **HookInteger** d
`TrafficSimulation` | | Simulates traffic.
`VehicleCreate` | **VehicleType** type, **Vector** position, **RotMatrix** rotation, int color | Called on the creation of a vehicle.
`VehicleDamage` | **Vehicle** vehicle, int damage | Called on the damaging of a vehicle, whether it be bullets or collisions.
`VehicleDelete` | **Vehicle** vehicle | Called on vehicle deletion.