# Horizon API notes for the Borya port

These notes describe the inspected upstream source at commit `1981cdbe44a40e07bafbec3882e78fd25ef683e5`; they are not guesses based on Fabric APIs.

## Entity types

Horizon content entity type files live under:

`data/<mod-id>/horizon/entity_type/<name>.json`

The inspected entity type schema supports a copy of one of the listed vanilla templates. The current living templates include:

- `minecraft:cat`
- `minecraft:parrot`
- `minecraft:villager`
- `minecraft:wandering_trader`
- `minecraft:wolf`
- `minecraft:zombie`

The first Borya definition uses `minecraft:wandering_trader` because the upstream docs describe it as the neutral goal-based template. It is a temporary engine-compatible base, not a claim that the original Borya is a wandering trader.

## Native AI parts

The upstream example API shape is:

```rust
#[mod_api::horizon_part]
impl EntityPart for SomePart {
    fn register_goals(&self, goals: &mut GoalRegistrar<'_>) {
        // Add the mod's goals to the entity type.
    }
}
```

Attach a part during `Hooks::register` using `Registrar::entity_part`. Goal objects are constructed per mob and are not persisted; data that must survive unload/reload belongs in entity Part state/attachments.

`GoalContext` provides:
- `mob()` and `host()` for the ticking mob and its read view;
- `move_to(position, speed)`;
- `move_to_path(path, speed)`;
- `stop_navigation()`;
- `look_at(position)`;
- `jump()`.

The API explicitly limits what a goal can read from other entities: the tick's entity snapshot may not carry every field. This must be respected when translating Borya's perception and target-selection code.

## Custom renderer

Horizon exposes `register_entity_renderers` on the client. An `EntityRenderer::submit` receives an `EntityRenderState` and draw context. For living types it can replace the model/layers and draw custom geometry using the mod's texture resources.

The renderer should be implemented after the original model structure and UV layout have been extracted from the JAR assets/classes.

## Persistence

Use `EntityPartState` with `entity_part_with_state` for per-instance state that must persist with the entity. Goal instances themselves are recreated on load, so they must not be used as durable memory.

## Version pinning

A native mod manifest pins:
- Horizon game version `26.3`;
- the exact Horizon commit;
- the exact `horizon-mixins` commit.

Current pins recorded for this checkpoint are in `horizon-mod.toml` once the native crate is introduced.
