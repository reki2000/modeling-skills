---
name: photorealistic-characters
description: >-
  Create ultra-photorealistic human and animal models, close-up faces,
  facial expressions, and continuous context-sensitive performance with or without Blender.
  Use for anatomical sculpting, skin and fur, facial capture, gaze, and realistic
  transitions between locomotion and interaction.
---

# Direct a photorealistic character performance

Keep reconstruction, inference, animation and rendering local. Cache permitted
inputs first. Record source, version, date, consent for likeness and footage,
and terms for code, weights, base meshes and exported assets separately.
Use manual sculpting and keyframes when rights or hardware rule out a model.

## Choose a local toolchain

Read [Local character tools and Blender alternatives](references/tools.md)
for MakeHuman or Dust3D bases, SculptGL studies, Mitsuba 3 portrait renders
and Filament previews. Keep an editable rig for continuous motion.

## Establish the shot and build the body

1. Write down species, age, proportions, camera distance, lens, frame rate,
   ground plane, stimulus position and what the subject knows. Match a neutral
   front, profile and three-quarter view at the same scale. Solve perspective
   before reshaping a nose or muzzle. For a still, pose the moment of interest
   and check it from the adjacent angles.
2. Block skull, rib cage, pelvis and load-bearing joints. For humans,
   [SMPL-X](https://github.com/vchoutas/smplx) supplies a coupled body,
   hand and face template when licensed. For a dog, place scapula, elbow,
   carpus, stifle, hock and pads from side footage. Allow scapular travel and
   keep the heel elevated in stance. For birds rebuild around keel, folded
   wing, ankle and toes using species references.
3. For a filmed animal evaluate [Animal Avatar](https://github.com/facebookresearch/AnimalAvatar)
   against held-out silhouettes. Check template coverage before fitting.
   Use [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) for visible
   landmarks such as paws and nose. Inspect low-confidence frames by hand.
   A single 2D track leaves depth ambiguous. Check another view or constrain
   ground contacts and fixed bone lengths.
4. Retopologize for deformation. Wrap loops around lids and mouth, carry
   cheek flow toward the jaw, and add space at flexing joints. Test a squat
   or crouch, neck twist and jaw opening before UVs and grooming.
   Preserve topology and vertex order across all shape keys.

## Build the face from the inside out

- Seat spherical eyes in sockets. Fit lid margins against the globes across
  gaze extremes, including a closed blink. Add a tear line and corneal
  highlights. Place teeth, gums and tongue behind lips with real thickness.
  Rotate the jaw near its condyles and add translation for wide opening.
- For a human portrait, [DECA](https://github.com/yfeng95/DECA) can initialize
  facial detail from an image. Verify profile depth, remove baked shadows,
  and transfer deformations to the working topology. Calibrate neutral
  offset and range per performer before mapping capture channels.
- Separate left and right brow raise, brow knit, lid closure, cheek lift,
  corner pull, lip press, funnel and jaw open. Use FACS movements as
  observations. For a restrained smile ease in corner pull (AU12), then
  cheek raise (AU6) if visible. Preserve lower-lid compression. Test smile
  plus blink and smile plus speech at half and full strength. Sculpt the
  residual distortion as a corrective driven by both inputs.
- For speech mark closures on M/B/P and lower lip to upper teeth on F/V.
  Blend toward the next vowel while retaining cheek intent. Give jaw travel
  one owner to avoid doubling it in the lip shapes.
- For dogs use [AnimalFACS](https://www.animalfacs.com/) species guidance.
  Track ear base rotation, inner brow, lid tension, nose and lip movement
  separately. Compare with the individual's resting ears and breathing.
  For a cat also check whisker pad and ear swivel. Infer intent from the
  whole sequence and surroundings. Avoid transferring human smile shapes.
- Separate broad skin color, roughness, subsurface scattering at scene scale,
  and fine displacement. Drive compression wrinkles locally. Groom fur along
  growth direction with shorter strands near lids and lips. Review under
  diffuse light and a moving rim light for waxy skin, flicker and clipping.

## Animate cause, contact and recovery

Mark the stimulus frame, target, support limbs, expected outcome and exit
action. Block root and contacts first, then layer gaze, breath and expression.
Use the following 24 fps timings as editable staging examples.

| Frames | Walker hearing their name | Dog hearing a latch |
| --- | --- | --- |
| 0–11 | Continue stride, cue at 10 | Sniff ground, cue at 10 |
| 12–18 | Shift eyes toward speaker, start head turn | Swivel near ear, interrupt sniff, lift muzzle |
| 19–32 | Shorten next step, plant, turn chest over support | Orient head, shift weight off the paw that will step |
| 33–48 | Recognize friend, soften lids and smile, step toward them | Familiar handler appears, release tension and approach |
| Alternate exit | If mistaken, break gaze and resume from the planted foot | If source stays hidden, hold distance and sample the air |

For a moving target update the gaze point in world space. Share large turns
between eyes, neck, spine and a repositioning step. For repeated transitions
match incoming velocity and support phase using the principles in
[Motion Matching](https://github.com/orangeduck/Motion-Matching).
Lock each planted sole or pad to its contact surface until lift-off. Adjust
pelvis and stride if IK overextends. Preserve the observed paw order for the
chosen gait. Let ears, tail and loose tissue settle after the torso.

## Review and deliver

Render neutral, peak and recovery close-ups plus a full-body real-time
playblast. Scrub across every cut between actions. Trace foot drift, gaze
jumps, lip leaks, silhouette changes and fur intersections. Check the first
and last velocities of loops. Deliver editable rig, named controls, clips,
cue and contact markers, reference log and tested render settings. For
runtime export bake constraints and verify corrective shapes and groom
substitutes in the target viewer.
