<show-structure depth="2"/>

# How to migrate to VS 2.5

Valkyrien Skies 2.5 introduced a few breaking API changes. Addon developers and other mod developers with
VS integration may need to update their mods.

> **Are you a player or modpack developer?**
>
> You might need to update your addons to the latest version, or wait until their authors update them to be compatible
> with VS 2.5
>
{style="tip"}

## Required changes

These changes are required for your mod or addon to continue functioning with VS 2.5.

### Update ShipTeleportData

The import path of `ShipTeleportData` has changed. 

Instead of importing it from:

`org.valkyrienskies.core.internal.ShipTeleportData` 

Use the new import instead:

`org.valkyrienskies.core.api.ships.ShipTeleportData`

### Update ICopyableBlock method signatures

The `onPaste` method in `ICopyableBlock` has changed. It now gives you an extra parameter for joint migration (`oldJointIdToNewId`).

You will need to add the extra parameters, or your code will fail to compile. You don't have to _use_ it though.

The old signature:

<tabs group="ktj">
<tab title="Kotlin" group-key="kotlin">
<code-block lang="Kotlin">
override fun onPaste(
    level: ServerLevel,
    pos: BlockPos,
    state: BlockState,
    oldShipIdToNewId: Map&lt;Long, Long&gt;, 
    centerPositions: Map&lt;Long, Pair&lt;Vector3dc, Vector3dc&gt;&gt;, 
    tag: CompoundTag?
): CompoundTag?

</code-block>
</tab>
<tab title="Java" group-key="java">
<code-block lang="Java">
@Override
public @Nullable CompoundTag onPaste(
    ServerLevel level, 
    BlockPos pos, 
    BlockState state, 
    Map&lt;Long, Long&gt; oldShipIdToNewId, 
    Map&lt;Long, ? extends Pair&lt;? extends Vector3dc, ? extends Vector3dc&gt;&gt; centerPositions, 
    @Nullable CompoundTag tag
)

</code-block>
</tab>
</tabs>

The new signature:

<tabs group="ktj">
<tab title="Kotlin" group-key="kotlin">
<code-block lang="Kotlin">
override fun onPaste(
    level: ServerLevel,
    pos: BlockPos,
    state: BlockState,
    oldShipIdToNewId: Map&lt;Long, Long&gt;,
    centerPositions: Map&lt;Long, Pair&lt;Vector3dc, Vector3dc&gt;&gt;,
    oldJointIdToNewId: Map&lt;Int, Int&gt;, 
    tag: CompoundTag?
): CompoundTag?

</code-block>
</tab>
<tab title="Java" group-key="java">
<code-block lang="Java">
@Override
public @Nullable CompoundTag onPaste(
    ServerLevel level,
    BlockPos pos,
    BlockState state,
    Map&lt;Long, Long&gt; oldShipIdToNewId,
    Map&lt;Long, ? extends Pair&lt;? extends Vector3dc, ? extends Vector3dc&gt;&gt; centerPositions,
    Map&lt;Integer, Integer&gt; oldJointIdToNewId, 
    @Nullable CompoundTag tag
)

</code-block>
</tab>
</tabs>

## Recommended changes

These changes aren't strictly required, but they will make your life easier during future updates and improve the
quality of your code.

### Replace all usage of VSGameUtilsKt with ValkyrienSkies

This was initially recommended in the 2.4 migration, however at that time `ValkyrienSkies.kt` was actually lacking some of the functionality of `VSGameUtils`.
Now this is no longer the case. Everything has been moved to `ValkyrienSkies`, and `VSGameUtils` is marked as deprecated and will no longer be maintained.

This applies to both Kotlin (change your extension function imports) and Java (change the class you are calling the functions from).

You should also replace other utils like `VectorConversionsMCKt` with `ValkyrienSkies`.

### Migrate VS networking to new system

The old `SimplePacket` networking system described [here](How-to-use-the-VS-networking-system.md) is now deprecated.
Instead, you should setup your own codecs for more efficient packets. See the KDoc for the `SimplePacket` class for a full migration guide.

### Replace addon-specific schematic systems with VDex

With 2.5 comes a new unified schematic system called VDex. It supports saving multiple ships, their blocks, attachments, joints, etc. 

VDex also properly handles all ICopyable... interactions on saving and loading.

You should strive to replace addon-specific schematic systems (like Valkyrien Ship Schematics, used by VMod) with VDex instead, for a more unified player experience.

### Make use of ICopyable interfaces for VDex compatibility

VS 2.4 already included [ICopyableBlock](How-to-use-ICopyableBlock.md), but with the release of 2.5 there is now `ICopyableEntity` and `ICopyableAttachment` as well.

You should use these whenever possible in your addon so VS can properly handle your features when assembling/schematic-ing/splitting ships.