# McFriend → Horizon: port status

## Source examined

- Archive: `Боря-бета.zip`
- Mod JAR: `mcfriend-1.0.0.jar`
- Minecraft target of original: `~1.21.1`
- Fabric Loader: `>=0.15.11`
- Java: `>=21`
- Fabric API: required by original metadata
- Mod ID: `mcfriend`
- Author: `DoNila`
- Main entrypoint: `net.donila.friend.McFriend`
- Client entrypoint: `net.donila.friend.client.McFriendClient`
- Mixins: `mcfriend.mixins.json`, `mcfriend.client.mixins.json`

The original JAR contains 747 class files. Its packages include entity, movement, task, perception, home, talk, skills, diary, client UI, rendering and other systems. The seven-page Russian instruction PDF was read.

## Verified original entity registration

`ModEntities` registers three types: `mcfriend:friend`, `mcfriend:walker`, `mcfriend:borya`.

- All three use dimensions 0.6 × 1.8.
- Borya's type additionally sets tracking range to 10.
- `ModEntities.register()` registers attributes for all three types.
- Borya uses `WalkerEntity.createAttributes()`.
- `BoryaEntity extends WalkerEntity`.
- `WalkerEntity` owns the common movement/path state, route, inventory bag and movement implementation.
- `BoryaEntity` adds the friend-specific state and connects to talk, perception, home, tasks, skills, meters and diary systems.

## Horizon target inspected

Repository: https://github.com/horizon-rust/horizon

Pinned source inspected for this first stage:
- Horizon commit: `1981cdbe44a40e07bafbec3882e78fd25ef683e5`
- horizon-mixins commit: `4b21053b491513f3991272cca1898e39889de06c`
- Horizon game version in its native mod format: `26.3`
- Mod API contract: `0.2`

Important compatibility facts from Horizon's current source/docs:

1. Fabric JAR bytecode does not load directly. Horizon is a native Rust game; native mods are Rust crates built against a pinned Horizon build.
2. Current content entity types copy one of Horizon's supported living templates. The inspected templates include cat, parrot, villager, wandering trader, wolf and zombie.
3. Horizon's docs identify wandering trader as the neutral, goal-based template whose behavior can be customized through an `EntityPart`.
4. Native `EntityPart::register_goals` attaches per-mob goals at construction. `GoalContext` exposes the mob's own navigation operations, including `move_to`, `move_to_path`, `stop_navigation` and `look_at`.
5. Horizon has a dedicated entity renderer registration hook. A custom living renderer can replace the template model and draw from mod assets.
6. Per-entity persistent state is available through entity Part state/attachments. It is suitable for Borya's long-lived memory, but its schema must be designed from the original state fields.

## Current files in this branch

- `horizon-mod.toml`: Horizon content-mod manifest.
- `data/mcfriend/horizon/entity_type/borya.json`: first entity type definition.

The entity currently uses the wandering trader's renderer/model and default behavior. This is explicitly a registration checkpoint, not a finished Borya implementation. No fake AI has been added.

## Porting checklist

- [x] Inspect original archive and nested mod JAR.
- [x] Read the original gameplay instruction PDF.
- [x] Inspect `fabric.mod.json`, entrypoints and mixin config names.
- [x] Inspect `ModEntities` bytecode and entity class signatures.
- [x] Find the upstream Horizon repository and inspect its current modding architecture.
- [x] Add the first Horizon content entity type.
- [ ] Port Borya's actual spawn-on-first-world-entry behavior.
- [ ] Replace the template model with Borya's original model/texture rendering.
- [ ] Port the common Walker movement and route planner.
- [ ] Port Borya's non-combat task selection and task state.
- [ ] Port perception (sight, hearing and weather).
- [ ] Port home detection, bed assignment, sleep and rain shelter behavior.
- [ ] Port dialogue, wheel choices and player requests.
- [ ] Port skills, progression and persistent memory.
- [ ] Port inventory, gifts, food and crafting-related non-combat behavior.
- [ ] Port client HUD, status window, skill screen and wheel UI.
- [ ] Add parity tests and verify on the pinned Horizon build.

## Beta behavior that must remain documented

The original author describes the source as a beta, not ready for long-term play. The instruction specifically notes unfinished/buggy mining and crafting behavior, closed or empty skill branches, an unfinished "Finds" skill, and no multiplayer testing. The original companion does not use a neural network or understand free-form chat; its dialogue is authored and selected through the wheel.

Do not silently "fix" these characteristics during the port. Keep their current behavior or mark the exact portion as incomplete.

## Non-commercial attribution

See [NOTICE.md](NOTICE.md). Preserve DoNila's authorship and do not monetize the community port.
