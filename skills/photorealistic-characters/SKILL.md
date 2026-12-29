---
name: photorealistic-characters
description: >-
  Build or source photorealistic humans and animals — close-up faces, skin,
  hair/fur, gaze and expression, continuous situational performance — without
  uncanny-valley, license or likeness traps. Use for digital doubles,
  realistic game/film/web characters, facial/body capture, parametric body
  models, and choosing scan/asset sources.
---

# Photorealistic characters: believable in motion, clean on paper

Goal: a subject that survives three gates in order — still, silent video,
video with sound — at the closest camera distance actually used, under
lighting you did not cherry-pick, with rights you can state in one sentence.
A perfect portrait that moves like a corpse has failed; so has a beautiful
mesh whose model file may not enter a product.

Fix first: species, camera distance and lens, still vs real-time vs offline,
how close the face gets, and the rights question — whose likeness, what
consent, may raw files be redistributed? Catalogs with licenses, evaluations
and traps: [assets](references/assets.md), [tools](references/tools.md).
Prefer local/offline; uploading a likeness to a cloud service is a rights
decision, not just a technical one.

## Pick a route by purpose, not by habit

| Route | Choose when | Watch out |
| --- | --- | --- |
| CC0/Apache parametric base (MPFB, Blender Base Meshes, Anny, GNM, FLAME 2023 Open) | Original character, redistribution needed, fitting pipeline | Shape only: no skin texture, hair, eyes detail or clothes — budget those separately. Check which version: older FLAME and SMPL/SMPL-X/SMAL model files are registration-gated non-commercial, whatever the code license says |
| Purchased scan (Renderpeople, 3D Scan Store, HumanAlloy, animal specialists) | Crowd/archviz/mid-distance, or hero head reference | Standard terms: embed in product yes, redistribute raw file no; free samples are often personal-use only. Posed scan ≠ animatable; rigged crowd scan ≠ close-up hero. Model release may not cover a recognizable digital double |
| Hand sculpt + hand-keyed performance | Exact identity/style, full rights | Slowest; the only route with zero provenance risk. Your own hands/face in a mirror are free reference |
| Photogrammetry (COLMAP/OpenMVS, Meshroom) | A specific real subject with consent | Hair, skin specularity and micro-motion break reconstruction; a phone orbit video is not a scan. Cleanup, retopo, groom are the real work |
| Capture (MetaHuman Animator, MediaPipe, FreeMoCap, Audio2Face SDK) | Performance faster than keyframing | Capture is input, not product: cleanup, contact locking, retargeting are the job. ARKit-52 is an interchange format, not a quality guarantee — tongue, gaze, wrinkles die in conversion |
| Local AI generation/reconstruction (TRELLIS.2, Hunyuan3D, Gaussian avatars) | Blockout, prop, silhouette reference | Generic image-to-3D has no identity/hand/face prior: fused fingers, dissolved ears/teeth, invented backs. Gaussian/NeRF avatars are the photographed person in the photographed clothes, not editable meshes, and usually non-commercial-licensed underneath |
| Animal parametric (SMAL/BARC/AniMer) | Dog-shaped prior for fitting research | Non-commercial model files; shape space learned from 41 toy figurines; no fur/texture prior. There is no free photoreal quadruped solution — realistic route is a quadruped rig + hand skinning + groom, or a paid DCC-locked model |

## Anti-patterns to check, by symptom

### Alive or not

- **Still perfect, moving corpse.** Uncanny failure is mostly prediction
  mismatch in motion, invisible in stills. Gate separately: still → 10 s
  silent video (blink, gaze, breath only) → with sound. Never approve video
  from a portrait.
- **Eyes parked.** Real gaze makes 1–2 microsaccades/sec and scans
  eyes→mouth in conversation; random gaze aversion is worse than none.
  Every gaze shift needs a target (person, object, thought), fast transit
  (~20–80 ms), irregular dwell. Count shifts and destinations over 5 s.
- **Timer blinks.** Rate is situational (~17/min rest, ~26 conversation,
  ~4.5 reading, as rough guides) and clusters at phrase boundaries; closing
  is faster than opening. Tie blinks to speech and gaze shifts, vary gaps.
- **Head and eyes rotate as one rigid piece.** Real eyes counter-rotate
  against head motion (VOR) and lead head turns by ~20–50 ms. Hold the gaze
  target in world space; let the head follow.
- **No breath, or 8–12 Hz tremor.** Stillness reads dead; generated
  micro-tremor reads synthetic. Low-frequency breath (ribcage + shoulders +
  nostrils coupled), no high-frequency noise. Check a 10 s still shot
  sped up / differenced.
- **Mirror-symmetric face, expression, coat pattern.** Real asymmetry in
  bone, onset timing and amplitude (~5–15% as a guide) and markings.
  Flip-compare the face; break mirrored UVs for animals.

### Face close-up

- **Iris painted on a sphere.** Real iris sits mm behind a bulging cornea;
  parallax and a small sharp catchlight sell it. Test near-profile: iris/
  sclera relative shift. Cornea dome + recessed iris + tear meniscus are
  separate elements.
- **Pure-white sclera, paper eyelids.** Sclera is warm, veined, shadowed by
  the upper lid; lids have thickness and fold on closing. If sclera is the
  brightest thing in grayscale, suspect it.
- **Fluorescent teeth, glowing mouth.** Teeth are translucent off-white with
  per-tooth variation; mouth interior is dark with wet highlights; a missing
  tongue is itself an uncanny cue. Compare tooth vs sclera brightness.
- **Lips never meet on /p b m/.** Viewers detect missing bilabial closure
  fastest; permanent tight closure reads as rigor. Force closure frames,
  keep a small individual rest gap.
- **Face capture over-smoothed.** Saccades are <50 ms, lip-sync error is
  detectable around ~70 ms; uniform smoothing kills both. Filter per region
  (gaze/lids fast, cheeks/forehead slow); separate owners for lips, lids,
  gaze, emotion.
- **Camera distance blamed on sculpting.** At 30 cm the nose measures ~30%
  wider relative to the face than at 1.5 m. Standardize evaluation distance
  before reshaping anything.

### Skin, hair, fur

- **Lighting baked into albedo.** Photo-derived textures bake shadows in as
  pigment; SSS then smears them darker. Test under uniform environment
  light only — remaining shadow is baked. Good albedo alone looks flat and
  slightly lifeless; redness belongs at ears, nose, cheeks, knuckles.
- **SSS radius vs model scale.** Skin scattering is mm-scale (red ~3.6 mm,
  green ~1.1, blue ~0.7 as guides); cm-vs-m units make the same number 100×
  off. Fix real-world size first (head height ~0.2–0.25 m), judge SSS in
  backlight: ears glow warm, cheeks don't. In frontal light SSS is nearly
  invisible — and in three.js there is no true SSS; transmission is
  refraction, raising it makes a glass doll. Fake with wrap diffuse +
  thickness map, and label it a fake.
- **Pore normals shimmer at mid-distance.** Sub-pixel normal detail averages
  into *more* gloss; MSAA doesn't fix shading aliasing. Pan slowly and watch
  cheek/forehead highlights blink. Fade micro-detail with distance, convert
  lost normal variance to roughness; vary roughness T-zone vs cheek.
- **Hair cards sort wrong, shine like ribbon.** Transparency sorts per
  object; real hair has a sharp primary and a shifted colored secondary
  anisotropic highlight. Orbit the head for front/back flips; default to
  alpha cutout, flow-map anisotropy, dark roots → lighter tips.
- **Helmet hairline, glowing scalp.** Density drops expose the cap; real
  hairlines are irregular, peach fuzz changes the rim. Check parting and
  hairline from above in backlight; tint the scalp cap toward hair color.
- **Fur shells everywhere.** Shells look volumetric only face-on; at the
  silhouette they stripe, and triangle count multiplies per shell. Painted
  base (albedo+normal+roughness) + cards where the silhouette breaks +
  shells only on small patches. Groom direction must follow anatomy and
  gravity; wet fur clumps, darkens and glosses — a separate state.
- **Strands assumed always right.** Strand hair is the hero close-up answer
  and unshippable for crowds/GLB/mobile. Hybrid is standard: strands for
  cutscene hero, cards for gameplay, mesh at distance.

### Body and animal

- **Hands like gloves.** Thumb has one fewer bone and sits ~90° rotated from
  the finger plane; knuckles arc; phalanges shorten toward the tip. Your own
  hand, posed and photographed, is the cheapest reference and test.
- **Volume vanishes at joints.** Linear blend skinning doesn't preserve
  volume; real tissue bulges orthogonally and wrinkles. Extreme-pose sheet
  (shoulder 170°, elbow 140°, deep squat), measure silhouette width, add
  pose-dependent correctives; clavicle/trapezius/neck move with the shoulder.
- **Animal eyes in human configuration.** Prey: lateral eyes, horizontal
  pupils, near-panoramic view; predators: frontal, binocular; many mammals
  have eyeshine (tapetum). Eye placement is species identification — decide
  it first, suspect a reused human eye shader last.
- **Quadruped gait phase wrong.** Walk is 4-beat lateral sequence
  (LH→LF→RH→RF, no suspension), trot diagonal pairs, gallop suspension
  during flexion, not extension. Count footfall order and grounded feet per
  frame; head/ears/tail lag a frame.
- **Mocap skating and popping.** Raw capture contains label swaps, gaps,
  noise; retargeting to different proportions reintroduces foot skating.
  Track support points on a floor grid; lock contacts until lift-off,
  hands on props/walls included.

### Rights and evaluation

- **"MIT repo" that downloads a non-commercial model.** The standard trap:
  code is free, the SMPL/SMAL/BFM file fetched at setup is not, and NC terms
  propagate into trained weights and outputs. Read what setup downloads,
  not the repo badge. Same for "synthetic data" rendered from non-commercial
  assets, and "free" scans that are personal-use only.
- **Copyright license ≠ likeness consent.** A purchased scan or CC0 label
  does not grant a recognizable digital double, advertising use, or AI
  training rights. Editorial marking means rights are *not* cleared. Get
  written, purpose-specific consent (3D reproduction, media, ads, training,
  term, territory); deceased/minor/celebrity rules vary by jurisdiction —
  treat "US cleared" as false precision. Famous animals and other people's
  pets need owner permission too.
- **Cherry-picked evaluation.** One light, one angle, one still proves
  nothing; generated identity drifts with pose/expression/repeated edits.
  Evaluate 3 lightings × 3 angles × video, and ask a third party whether it
  is still the same individual. Tone mapping shifts skin hue with exposure —
  judge skin through the final view transform, never albedo alone. TAA/
  upscalers dissolve hair and lashes in motion; stills won't show it.

## Verification gates (cheap, in order)

1. Rights sentence written down: file copyright, likeness consent, allowed
   outputs/media, raw redistribution — four separate answers.
2. Still at standardized distance; uniform-light albedo check; backlight
   SSS and hairline check; grayscale brightest-point check.
3. Silent 10 s: gaze destinations counted, blink placement vs phrases,
   breath present, no tremor; bilabial frames extracted.
4. Extreme poses + gait footfall table + floor-grid contact tracking.
5. Orbit test for hair/fur sorting; slow pan for specular shimmer and TAA
   ghosting; exposure ±2 stops for skin hue drift.
6. 3 lightings × 3 angles × video; identity check by someone who didn't
   make it. Label untested distances/targets as untested.

Deliver editable rig and groom source (not just exports), named controls,
clips with cue/contact markers, reference and consent log, measured cost
(strands/cards, texture memory, morph count, frame time) on target hardware.
