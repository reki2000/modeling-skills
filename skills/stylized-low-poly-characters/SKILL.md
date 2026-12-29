---
name: stylized-low-poly-characters
description: >-
  Build or source lightweight stylized low-poly humans and animals that read
  at gameplay size and deform without surprises. Use for game/web characters,
  GLB delivery, three.js/Godot crowds, economical rigs, palette/vertex-color
  art direction, and choosing asset packs or local tools without license traps.
---

# Low-poly characters: readable in motion, boring to ship

Goal: identity, facing, attention and action read at the smallest
on-screen size actually used; bends happen where the design says; license
and runtime cost are known numbers. Triangle count is rarely binding —
silhouette, joint placement, draw calls, skinning updates, provenance are.

Before modeling anything, fix four facts: closest and typical screen height
(px), how many are visible at once, which actions must branch or interrupt,
and whether the raw mesh may be redistributed (public repo, sample, mod).
The last one silently disqualifies most "free" sources; see
[assets](references/assets.md).

## Pick a route by purpose, not by habit

| Route | Choose when | Watch out |
| --- | --- | --- |
| Existing CC0 pack (Kenney / Quaternius / KayKit) | Style match matters less than speed; animals especially | Recolor method is pack-specific (colormap atlas, gradient atlas, vertex colors); clips may live in a separate file from the mesh |
| Kitbash / blockout tool (Blockbench, Dust3D, voxel) | Original silhouette, rigid-segment style acceptable | Export triangulates; keep the editor project as the editable source, not the GLB |
| Parametric base (MPFB/MakeHuman, VRoid) | Human proportions or anime face needed fast | Base is dense and realistic/anime-uniform; stylizing and decimating is still your work, and VRoid output is not CC0 |
| Hand-built primitives + hand-keyed clips | Exact style, tiny budget, full redistribution rights | Slowest; the only route with zero provenance risk |
| Local AI generation (TRELLIS.2, Hunyuan3D, TripoSR) | A rough shape reference or prop, never a deforming hero | Output is dense triangle soup: retopology is mandatory before rigging, and weight licenses differ from code licenses (Hunyuan region exclusions, MeshAnything non-commercial). "Clean topology" variants are cloud-only so far |
| Auto-rig / mocap library (Mesh2Motion, Mixamo, CMU, Rokoko packs) | Biped clips needed faster than hand-keying | Mixamo is cloud + Adobe ID; mocap is rarely in-place and skeletons differ per subject; check who owns root motion |

Catalogs with licenses, evaluations and traps:
[tools](references/tools.md), [assets](references/assets.md). Prefer
local/offline; a cloud step is a dependency that can disappear (Ready
Player Me shut down 2026-01-31; only downloaded GLBs survived).

## Anti-patterns to check, by symptom

### Reads wrong

- **Detailed at 800 px, mush at 80 px.** Judge only at target size: render a
  contact sheet at closest/typical/farthest screen height, flat color, side
  and three-quarter. Spend geometry on silhouette breaks (hair, jaw,
  shoulder slope, ear/muzzle/tail for animals), not interior detail.
- **Creepy minimal face.** White sclera + iris at realistic proportions on an
  otherwise stylized head is the classic mismatch. Match eye realism to the
  head's stylization level; test by swapping in plain dark bead eyes — if it
  calms down, the eyes were the problem. Below ~24 px face height, drop the
  mouth and read attention from head tilt and ear angle.
- **Identical crowd / color-only identity.** Same clip+phase+palette reads
  as clones; vary phase, palette, one accessory first. Identity coding must
  survive grayscale and color-vision simulation (lightness + shape, not hue).

### Bends wrong

- **Candy-wrapper twist, pinched elbow, collapsed shoulder.** This is linear
  blend skinning math (radius shrinks as cos(θ/2)), not bad weights. Blender
  Preserve Volume / dual-quaternion does not export to glTF. Split twist
  across helper bones; put three loops at a joint (pivot ± ~10% of limb).
  Test with an extreme-pose sheet: shoulder 170°, elbow/knee 140°, wrist
  ±90° twist, deep squat — measure silhouette width, don't eyeball rest pose.
- **Smooth in the DCC, hard seams in engine.** glTF carries 4 influences per
  vertex set; three.js ignores extra sets, and unnormalized weights distort
  silently. Audit influence count and weight sums by script before export.
- **Joint in the wrong place.** A pivot at the surface instead of inside the
  limb volume, or a jaw/ear pivot at its tip instead of its root, cannot be
  fixed with weights. Bend-test before mirroring details.
- **Auto-retopology on a deforming character.** QuadriFlow/Instant Meshes/
  Quad Remesher produce even quads, not joint/eye/mouth loops. Fine for
  props and scans; bending parts need hand-placed loops.
- **Decimation ate the face.** Changing the vertex list destroys morph
  correspondence and can tear UV seams and weights. Exclude the head, protect
  seams, and replay blink/mouth/extreme poses at every LOD. Judge LOD by
  silhouette difference at its screen size, not triangle ratio; for an
  already-low-poly hero, no LOD may be the right answer.

### Moves wrong

- **Foot sliding.** A clip has an inherent speed (stride ÷ cycle time). If
  code speed differs, feet slide by exactly the difference. Measure both;
  scale playback by the ratio, and distrust scales beyond ±20–30%.
- **Root motion double-owned or unowned.** Mesh walks away from its collider
  and snaps back, or moves at 2×. Decide per state: locomotion usually
  code-owned, attacks/climbs animation-owned. Mixamo has no root bone —
  motion sits in the hips, so enabling root motion makes the capsule bounce.
- **Reaction restarts every frame.** Branching actions need tagged contact /
  decision / release frames and re-arming only after the cue clears; match
  support foot and phase at loop entry, including all four paws (walk is a
  4-beat lateral sequence, trot is diagonal pairs — wrong phase reads as a
  costume, not an animal).
- **Secondary motion changes with frame rate.** Spring-bone damping applied
  per frame behaves differently at 30/60/120 fps and explodes after
  teleport/off-screen return. Use fixed-step or dt-corrected damping and
  re-initialize from the animated pose. Verify by recording at two rates.
- **Blink overwrites walk.** Mask tracks so face, gaze and locomotion have
  separate owners; test two actors in different facial states at once.

### Colors wrong

- **Palette colors bleed at distance.** Mip averaging mixes neighboring
  swatches; 1-px-wide palette strips break under bilinear and block
  compression alike. Pad swatches 2–4 px, keep UV islands off cell borders,
  or disable mips/compression for tiny palettes. Few colors → vertex colors
  may be safer than an atlas.
- **Washed out or oversaturated.** glTF `COLOR_0` is linear; writing sRGB
  values into it double-brightens. Color maps sRGB, data maps linear, vertex
  colors converted before writing. Verify with a known color patch on screen.
- **Baked texture blocks re-paletting.** Check how a pack stores color
  (baked / shared atlas / vertex) before adopting it, not after.
- **Transparent hair/eyes sort wrong and cost fill.** Transparency sorts per
  object, not per vertex, and stacked layers burn mobile fill rate. Default
  to alpha cutout; reserve blending for the outermost sliver. Eye/decal
  z-fighting is usually a near/far ratio problem before it is an offset
  problem.

### Ships wrong

- **Vertex count is 3× the triangle budget.** Flat shading, hard edges and
  UV seams split vertices. Budget and report exported vertices, materials
  (= draw calls, × shadow pass, × outline pass), texture memory and frame
  time on target hardware — with a representative crowd, since per-character
  skinning updates, not triangles, saturate first. Animated crowds need VAT
  or bone-texture instancing, with phase variation designed in.
- **Character vanishes at screen edge.** Culling bounds are computed in bind
  pose; animated limbs leave them. Expand bounds to the worst pose or
  disable culling for heroes. Test by panning until the center is off-screen
  and a limb is on.
- **Mirrored half is invisible or black.** Negative scale flips winding;
  DCC double-sided display hides it, engine backface culling does not. Audit
  node scales, apply transforms, recompute normals. Don't paper over with
  double-sided materials.
- **Retarget offset is constant.** T- vs A-pose rest, cm vs m, bone-name
  prefixes (`mixamorig:`) — rotations are relative to rest pose, so copying
  numbers across skeletons breaks. Probe the actual file: height in meters,
  bone names, rest arm angle. Never guess names.
- **Compression broke the face.** Draco doesn't compress morphs or animation
  and can reorder vertices; tight quantization opens seams and shifts
  palette UVs. Skinning+morph+animation usually prefers meshopt. Compression
  cuts download size, not GPU memory; KTX2 ETC1S crushes small palettes.
  Compare morphs fully open, before vs after.
- **Morphs on the whole body.** Each target is a delta per mesh vertex;
  keep morphs on a separated head, estimate vertices × targets × 12 B first.
- **"Free" but not redistributable.** Mixamo, Unity/Fab free, Blendkit RF,
  Quaternius QAL packs: embed in a product yes, ship the raw file in a
  public repo no. License is per item, not per site — Poly Pizza, Sketchfab,
  OpenGameArt and itch.io mix CC0/CC-BY/NC/GPL under one author. Record
  source, version, date and terms per mesh, texture and clip; check that a
  CC0 claim comes from the rights holder, not a re-uploader. Since 2026,
  assume new itch.io packs may be AI-generated until the author's track
  record says otherwise.

## Verification gates (cheap, in order)

1. Contact sheet at real screen sizes, flat color + grayscale.
2. Extreme-pose sheet; silhouette width at joints.
3. Clip inherent speed vs code speed; interrupt one action mid-step.
4. Export audit by script: vertices, influences, weight sums, node scales,
   bone names, height in meters, material count.
5. glTF Validator **and** a viewer (opens ≠ spec-conformant); two actors,
   different face states; pan test for culling; 30 vs 60 fps recording.
6. Crowd frame time on target hardware; name the bottleneck before cutting
   anything. Label untested targets as untested.

Deliver editable source (not just GLB), the GLB, clip/event map, contact
sheet, measured budget, and the provenance record.
