---
name: stylized-low-poly-characters
description: >-
  Build lightweight stylized low-poly humans and animals with readable
  faces, expressive poses and continuous situational animation. Use for
  game assets with or without Blender, mobile and web GLB delivery, three.js crowds,
  economical rigs, facial morphs and animated texture swaps.
---

# Design a low-poly character that reads in motion

Work offline after downloading permitted tools and assets. Record source,
version, date and redistribution terms for each mesh, texture, font and clip.
Use original primitives and hand-keyed clips as the baseline.

## Choose a local toolchain

Read [Local character tools and Blender alternatives](references/tools.md)
for Blockbench or Dust3D modeling, scripted mesh checks and GLB playback.
Use the export steps below with the chosen editor’s glTF exporter.

## Spend geometry where the camera sees it

- Set target hardware, frame time, closest and typical screen height, number
  visible, art direction and engine. If unspecified, prototype a single
  3,000-triangle character with a 512 px palette atlas, one opaque material
  and four influences per vertex or fewer. Measure a representative crowd
  before fixing budgets. These are trial values.
- Sketch three black silhouettes. Pick a rhythm of large, medium and small
  masses and repeat a bevel angle. For a human, distinguish hair, jaw,
  shoulder slope, negative space at elbows and the direction of shoes.
  For a dog, separate rib cage, tucked belly, muzzle, ear triangles, hock
  and tail. For a cat emphasize the flexible spine, shorter muzzle and
  long balancing tail. Preserve species-specific stance through exaggeration.
- Start with tapered prisms. Keep broad planar cheeks, wedge noses and
  deliberate facet breaks. Spend extra rings at shoulders, elbows, knees,
  mouth corners and tail base. Test bends before mirroring final details.
  Compare side and three-quarter silhouettes in flat color at gameplay size.
- Use vertex colors or a padded palette atlas with a consistent lightness
  hierarchy. Reserve highest contrast for eyes and the action prop.
  Check mip bleeding, dark backgrounds and bright skies. Count exported
  vertices too, since hard normals and UV seams can split them.

## Pick a face by projected size

Render a contact sheet at the target resolution. Start with these bands
and move the thresholds if the expression gets lost.

| Face height | Controls | Test |
| --- | --- | --- |
| Under 24 px | Head tilt, ear angles, large eye marks, whole-body pose | Read attention direction without a mouth |
| 24–80 px | Pupil offsets, brow wedges, open/half/closed eyes and mouth tiles | Read blink, doubt and delight from three-quarter view |
| Above 80 px | Jaw pivot and sparse blink, corner pull, press and round morphs | Mix speech and emotion without gaps |

Place facial patches just above the cheek planes and check depth fighting
and profile views. For an atlas, define tile IDs and switch UV offsets in
the runtime shader using discrete events. Give each instance its own state.
For portable core glTF animation use bone transforms or morph weights.
Custom atlas events need application code and a sidecar or engine metadata.

- Human example: lower one brow, shift pupils to the object, compress the
  mouth, hold, then release into a broad asymmetric grin on recognition.
  For dialogue layer closed, wide and round mouth poses. Preserve the
  brow pose when switching vowels.
- Animal example: pivot ears at their roots and hinge the jaw under a rigid
  upper muzzle. Pair a dog's forward lean with a raised head for attention.
  For floppy ears emphasize the base and delay the tips. For a bird use
  beak angle, head turns and chest silhouette. Check against footage of
  the species before exaggerating a cue.
- Keep blink independent of gaze. Try one frame down, one closed, two up
  at 24 fps. Hold readable poses longer than transitions. Offset accessory
  motion by a few frames and remove it when it obscures intent.

## Connect actions through decisions

Author locomotion on the root, attention on neck and eyes, expression on
the face. Choose either clip displacement or controller displacement.
For in-place clips match playback speed to travel speed. Tag contact,
look, decision and release frames. At a branch retain current support,
facing and speed. Use the following as a 24 fps blocking exercise.

| Beat | Human courier | Dog |
| --- | --- | --- |
| 0–7 | Walk with parcel, hear call on 7 | Trot, hear latch on 7 |
| 8–11 | Snap gaze, raise one brow | Turn ear bases, lift muzzle |
| 12–19 | Brake on next plant, turn torso, keep parcel stable | Shorten stride into stance, tail follows |
| 20–27 | Hold to identify caller | Hold to locate source |
| 28 onward | Friend: grin and pivot toward them. Stranger: glance back to route and continue | Handler: lean and approach. No one: relax ears and resume sniffing |

If the target disappears during approach, finish the loaded step, look at
the last known location and select a stop or search clip. Avoid restarting
the reaction every frame. Rearm after the cue clears. Match left/right
foot phase at loop entry. For quadrupeds mark all four paws from reference
and choose a compatible exit for the gait. Scrub for sliding during blends.
Bake foot corrections when runtime IK is unavailable.

## Export and prove the budget

1. Duplicate the source rig for export. Bake control constraints onto deform
   bones, retain facial shape keys, name clips and record contact events in
   seconds. Use the [Blender glTF exporter](https://github.com/KhronosGroup/glTF-Blender-IO).
   Verify clip grouping and morph tracks after reimport.
2. Load the GLB with [three.js](https://threejs.org/docs/#examples/en/loaders/GLTFLoader).
   Use AnimationMixer actions for clips. Align contact times before fading.
   Mask overlapping tracks or prepare separate clips so a blink cannot
   overwrite a walk. Test two actors with different facial states.
3. Inspect the baseline with [glTF Transform](https://github.com/donmccurdy/glTF-Transform).
   Remove unused data, simplify hidden faces first, then test compression
   supported by the client. Check morph correspondence and joint weights
   after each pass. For distant LODs drop finger and ear-tip detail before
   changing the silhouette. Preserve compatible clip bindings or remap them.
4. Compare bytes, triangles, draw calls, texture memory and frame time on
   target hardware with the same camera and crowd. Play both decision paths
   and interrupt one mid-step. Deliver editable source, GLB, clip/event map,
   contact sheet and measured results. Label untested targets explicitly.
