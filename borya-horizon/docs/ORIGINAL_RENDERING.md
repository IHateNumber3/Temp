# Original Borya rendering notes

Source classes were inspected with `javap` directly from `mcfriend-1.0.0.jar`. No Horizon Translator output was used.

## Renderer chain

- `BoryaRenderer extends WalkerRenderer`.
- Its skin resource is `assets/mcfriend/textures/entity/borya2.png`.
- It constructs `BoryaModel` from the standard humanoid/player model layer.
- It attaches the custom `FaceLayer`.
- It also attaches the standard humanoid armor rendering layer.
- During render it copies the entity's special pose flag into the model and then delegates to `WalkerRenderer`.
- It can draw the speech bubble overlay through `Bubbles.draw`.

## Model behavior recovered from bytecode

- `BoryaModel` extends the humanoid model for `WalkerEntity`.
- `prepareMobModel` updates the arm-pose fields before the normal humanoid preparation.
- `setupAnim` delegates to the vanilla humanoid animation, then applies Borya/Walker-specific pose adjustments.
- One branch clears the four limb rotations and copies the matching pose from the humanoid body model when the entity is in a special movement pose.
- Another branch adjusts the right arm for a Borya-specific state.

## Face layer

`FaceLayer` is not baked into the skin. It reads the entity's `Faced` interface, then its `Eyes` and current `Face` state. It draws the eyes as a separate layer and updates gaze, blink, pupil and eyelid animation from the face state. It also has an optional visual debug toggle.

This matters for the Horizon port: copying `borya2.png` alone will not reproduce Borya's face behavior. The face layer needs its own renderer implementation and per-entity face state.

## Horizon mapping

Horizon supports a client `register_entity_renderers` hook. A living entity renderer receives `EntityRenderState` / `LivingRenderState` and a draw context, and replaces the template's whole model and its vanilla layers. Horizon also supports `register_entity_layers` for layers over a living renderer, but the renderer itself is the closer match because Borya's humanoid body model is custom.

Planned mapping:
1. Replace the temporary wandering-trader renderer for `mcfriend:borya`.
2. Rebuild the humanoid body geometry using the original 64×64 skin layout.
3. Port the independent face layer and its saved/runtime state.
4. Preserve the armor layer behavior only after the base model is correct.

No generic trader model is being treated as the final Borya appearance.
