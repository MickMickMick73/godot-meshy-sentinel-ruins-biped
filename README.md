# Meshy Sentinel of the Ruins biped (Godot)

Skinned GLB character from Meshy AI: **all twelve clips**, ready to drop into Godot 4.

**Repo:** https://github.com/MickMickMick73/godot-meshy-sentinel-ruins-biped  
**Visibility:** public

Each file is **mesh + skin + that clip** (not one AnimationLibrary). Same pattern as [godot-meshy-supermodel-biped](https://github.com/MickMickMick73/godot-meshy-supermodel-biped).

## Files (~20 MB each, all included)

| File | Clip |
|------|------|
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_Walking_withSkin.glb` | Walk |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_Running_withSkin.glb` | Run |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_run_fast_7_inplace_withSkin.glb` | Fast run in place |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_Sneaky_Walk_inplace_withSkin.glb` | Sneaky walk in place |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_Punch_Combo_withSkin.glb` | Punch combo |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_Reaping_Swing_withSkin.glb` | Reaping swing |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_Sit_Cross_Legged_on_Floor_withSkin.glb` | Sit cross-legged |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_Sleep_Normally_withSkin.glb` | Sleep |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_Swim_Idle_withSkin.glb` | Swim idle |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_swimming_to_edge_withSkin.glb` | Swim to edge |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_01a0184c-ebc9-7f93-983b-ae714bc91722_withSkin.glb` | Extra Meshy clip |
| `Meshy_AI_Sentinel_of_the_Ruins_biped_Animation_01a02142-5f57-7a53-be15-24d9b3e8d987_withSkin.glb` | Extra Meshy clip |

The original combined zip is 236 MB and over GitHub’s 100 MB file limit, so the repo stores the twelve GLBs as separate files instead.

## Clone

```bash
git clone https://github.com/MickMickMick73/godot-meshy-sentinel-ruins-biped.git
```

## Godot 4

1. Copy the `.glb` files into your project (e.g. `res://characters/sentinel/`).
2. Let Godot import them. Open any clip as a scene.
3. To use several clips on one character: instance one GLB as the mesh, then add the others via **AnimationPlayer** / **AnimationLibrary** (import animation only), or retarget in an `AnimationTree`.
4. If the import looks unlit, enable **Import → Materials** and **Skin** on the `.glb` import dock, then Reimport.

## Origin

Generated with Meshy AI (`Meshy_AI_Sentinel_of_the_Ruins_biped`). Not a Mix-owned original mesh. Use according to Meshy’s licence for your account.
