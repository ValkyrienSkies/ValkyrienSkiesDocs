# What&apos;s new in VS 2.5

> Developers: see the [migration guide](How-to-migrate-to-VS-2-5.md) for instructions on how to update your addons and
> mods.
>
{style="note"}

Valkyrien Skies 2.5 is a huge update, bringing with it many large new features, improvements, and bug fixes.

## Most notable changes
- New default Physics backend, Konstant, providing superior speed and stability to Krunch classic
- New properly complete air pocket and flooding system, allowing boats and submarines to properly occlude water
- Immense performance improvements all round, FPS, TPS, and Physics TPS
- Many expanded APIs available to addon developers

## All changes

### Features

- Added `/vs apply` command to apply forces and torques to ships
- Added a safety for ships yeeting. If their position is found to be outside coordinates Minecraft can handle, they will be frozen and teleported to the last known safe location, along with all entities on them.
- Added compatibility to some popular shaders to make them work with airpocket visuals
- Added crash report headers
- Added ICopyableEntity and ICopyableAttachment for addons to be able to have better compat with VDex
- Added new Batched render backend, available in Client config. May be faster under some scenarios and hardware.
- Added official schematic api ("VDex") for addon developers to use. Can also be used with the `/vs schematic` command
- Added passing contraptionWorld to contraption block `getWing` call, useful for addon devs implementing `WingBlock`
- Added proper official ship splitting. Can be disabled in server config
- Added ship "fracturing" and impact damage, disabled by default. Enable in the server config
- Added support for list options in the config api for addons
- Added the `/vs recover` command to force a corrupted ship (e.g. NaN position) to disassemble its blocks
- Added the `perf-test` command with various ship-spawning configurations to test performance
- Added the ability for ships to "sweep" entities
- Added the ability for ships to be split into multiple parts across "portals", allowing compatibility with mods like Immersive Portals or for addons to add their own portals.
- Added the ability to control physics ticks through the `/vs physics` command
- Added the ability to edit the Client VS config through the Sodium options menu
- Added the ability to specify collision shape for particular blocks and states via datapack (TODO: HAS THIS CHANGED SINCE I WROTE THIS)
- Added the ability to specify more fluid properties via datapack
- Added the ability to use ships as a source for the `/data` command. Note that the data is read-only, as changing it would potentially cause crashes or world-bricking.
- Added the option to use (now working) UDP networking
- Added tire API for addon developers
- Added tooltips to VS debug items, clarifying their developer-only usage
- Added unified `ShipGravityAttachment` for addon developers to have per-ship gravity
- Allowed vanilla mobs to spawn on ships
- Allowed VS ships to be targeted in the vanilla `/tp` command, both as targets and sources
- Better ship block shading matching worldspace ambient occlusion
- Compound collision shapes are available to addon developers
- Dynamic lighting between ship <-> world now works. Can be disabled in client config if you experience a performance impact
- Fixed players falling through ships on world load + greatly improved loading onto a ship
- Flooding system, slowly filling the ship with flood water when an airpocket is breached (can be disabled in config, disabling does not prevent standard air pockets from working)
- Flowing fluids now push ships
- Greatly improved assembly to be much, much quicker and almost always seamless
- Improved behaviour of vanilla falling blocks (sand, gravel, etc) on and around ships
- Improved Minecart behaviour on ships
- Krunch Konstant backend
- Made `/vs get-ship` work without an entity (will get the ship at the block position where the command is executed)
- Made it so particles properly "understand" ship velocity, as well as being shielded from "wind" when in enclosed areas
- Made pistons able to push ships
- Made ship blocks render with the visuals of the biome they are currently in
- Made ship slugs data-driven. They can now be added or removed via datapack.
- Made ships render with respect to skylight levels
- New ship hitbox render with axis-lines to help with perspective
- Proper air pockets, allowing sealed and U shaped ships to cull water (can be disabled in config)
- Rewrote `@v` command selector to include a lot more selector options
- Ships can now force players into crawl mode
- Ships no longer fall indefinitely into the void, they will hover around the death height. Datapack-able per dimension.
- Structure bounding boxes now assemble to shipyards (e.g you can move a nether fortress kinda thing), unless specified in a datapack as being on the structure blacklist tag (structures that shouldn't be movable).
- Updated ICopyableBlock to provide more data
- World Border now affects ships, pushing them back into bounds

### Bug fixes

- Fixed "fragile" blocks sometimes duping their item on assembly
- Fixed `DragInfoReporter` doing unnecessary work on dedicated server
- Fixed a ConcurrentModificationException in cross-dimension ship teleport
- Fixed a scenario where the player would incorrectly accumulate vertical velocity (fix by hehdawn)
- Fixed all vanilla mob AI nearby/on ships (specific compat for each mob)
- Fixed assembly blacklist tag not actually loading due to incorrect folder name
- Fixed assembly not updating neighbouring blocks like fences
- Fixed Block Entities getting stuck ticking on client (fix by zyxkad)
- Fixed block weights not syncing to client on a dedicated server. Can be disabled in the server config if need be
- Fixed buttons/pressure plates getting "stuck down" on assembly
- Fixed carpets not having their mass specified
- Fixed carved pumpkins (and other potentially entity-spawning blocks) causing issues when assembled
- Fixed compasses in item frames on ships not pointing the right direction
- Fixed crashes when mods added/removed dimensions at unusual times
- Fixed datapack dimension properties needing a world reload
- Fixed doppler affect for sounds on moving ships
- Fixed double projectile velocity for "owned" projectiles leaving a ship
- Fixed Dripleaves not working on ships
- Fixed entities getting unseated on cross-dimension ship teleporting
- Fixed entities not rendering their shadows on ships
- Fixed getting on a lander on a ship
- Fixed how explosion forces act on ships
- Fixed light block `block_marker` particles on ships
- Fixed lighting striking ships
- Fixed lodestones on ships
- Fixed many entity-dragging desync and smoothness issues
- Fixed networking not updating ships at 60Hz
- Fixed performance bottlenecks even when no ships were present
- Fixed player being frozen when VS2 is used on a proxy lobby like Velocity that doesn't have VS server side
- Fixed Portuguese language file being mistakenly disabled
- Fixed randomly-rotated blocks (e.g. grass, sand) changing to a different look after assembly
- Fixed reach checks on extremely scaled-up ships
- Fixed rendering and raycasts using the non-interpolated ship transform on client
- Fixed sculk sensor behaviour on ships
- Fixed ship collision and sneaking not using forge step height attribute
- Fixed ships sometimes getting blocks wiped when moving between dimensions with different world heights
- Fixed sneaking on ships
- Fixed some directional block placement issues on ships
- Fixed some HitResult methods not having the right context (fixes both AE2 and EnderIO issues)
- Fixed standing and sneaking on scaffolding blocks on ships
- Fixed the ability to place blocks in the world that are colliding with ships. This fix is disabled by default! Enable it in the server config
- Fixed visual issues with sleeping on a bed on a ship

### Compatibility

- Added Botania compatibility (visual affects on ships)
- Added collision to Create Contraptions for ships. Can be disabled in server config
- Added Connectable Chains compatibility
- Added Distant Horizons compat, allowing ship chunks to render in/as lods
- Added Enhanced AI compatibility
- Added Fairy Lights compatibility
- Added Immersive Paintings compatibility (staying on ship walls and staying on during assembly/splitting)
- Added JEI compatibility to search by block properties. See [#1934](https://github.com/ValkyrienSkies/Valkyrien-Skies-2/pull/1934) for more details
- Added Leawind's Third Person compatibility
- Added Legendary Survival Overhaul compatibility (temperature and humidity on ships)
- Added mode selector to Create hose pulleys on ships
- Added ParCool compatibility
- Added Power Grid compatibility (wires and such on ships)
- Added Re-Connectable Chains compatibility
- Added TFC Ambiental compatibility (temperature on ships)
- Added Theatrical compatibility
- Added Vampirism compatibility (ships acting as roofs)
- Added Vista compatibility
- Fixed a crash with TFC
- Fixed a crash with Weather2
- Fixed Amethyst Gravity: Reattracted field ranges on ships
- Fixed an outdated "67" log by removing it, Create compatibility has now stabilized for 6.0.7+
- Fixed Ars Nouveau Scryer's Oculus on ships
- Fixed broken Create crushing wheel compatibility
- Fixed CBC: Modern Warfare cannons lacking recoil
- Fixed CC modems range working on ships <-> world
- Fixed CC turtles not being able to place blocks on VS ships
- Fixed CoFH and NTM machine UIs on ships
- Fixed crashing with GroovyModLoader
- Fixed crashing with SpoornPacks
- Fixed Create chain conveyor outline rendering on ships
- Fixed Create fan particles getting culled slightly wrong when on a ship
- Fixed Create frogport tongue not rendering smoothly for world <-> ship interactions on a moving ship
- Fixed Create kinetic network not always being handled correctly on assembly
- Fixed Create mechanical saw and drill behaviour on rotated ships
- Fixed Create packages gaining too much upwards momentum when a ship moved upwards at high speed, and looking weird
- Fixed Create schematic and quill resizing not working on ships
- Fixed Create schematic cannon not rotating smoothly to face a schematic on a ship
- Fixed Create: Crafts and Additions Redstone Relay not working on ships
- Fixed entities "sliding" on Create contraptions on rotated ships
- Fixed footstep sounds with Presence Footsteps
- Fixed footstep sounds with Sound Physics
- Fixed frogports having infinite range from world -> ship
- Fixed GregTech covers on ships
- Fixed GregTech tools on ship blocks
- Fixed GregTech UI machine previews on ships
- Fixed Immersive Portals compat culling ships outside of world height (fix by XyzaGames)
- Fixed Mahou Tsukai staff not damaging ships
- Fixed many AE2 interaction issues on ships
- Fixed Nvidium compatibility fully
- Fixed Project Red visual issues on ships
- Fixed PSI and Refurbished Furniture wrenches on ship blocks
- Fixed PSI spell casting and CAD Assembler on ships
- Fixed shipyard entities getting mistakenly culled when Sodium Extras was installed
- Fixed some issues with Create outlines and setting boxes on ships
- Fixed some render issues when Litematica is installed
- Fixed sounds on ships with Nostalgic Tweaks
- Fixed storage drawer slots on ships
- Fixed Supplementaries globe to display worldspace coordinates
- Fixed Thermal Expansion machines on ships
- Fixed various issues with Create: The Air War weapons on ships
- Fixed vivecraft misalignment when seated on ships
