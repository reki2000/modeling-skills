# Local tools for photorealistic humans and animals

Checked 2026-12-29. Local/offline first; paid and cloud marked. Stars are
approximate at check date. The license column separates **code / weights /
model files / bundled assets** — in this field the model file, not the code,
is usually the binding constraint.

## Conclusions first

1. **The chokepoint is the model file, not the code.** SMPL/SMPL-X/MANO/
   older FLAME/SMAL are registration-gated non-commercial. MIT code on top
   does not make the generated mesh shippable; that single fact makes most
   monocular HMR and Gaussian-avatar work non-commercial.
2. **Generic image-to-3D ≠ human reconstruction.** TRELLIS.2/Hunyuan/TripoSR
   have no identity, hand or face prior: fused fingers, dissolved ears and
   teeth, invented backs. Blockout/props/animal silhouettes only; retopo
   and rig by hand.
3. **ARKit-52 is an interchange format, not quality.** MediaPipe, Live Link
   Face and Audio2Face all emit it; tongue, gaze and wrinkle detail survive
   only in MetaHuman RigLogic or Audio2Face mesh output.
4. **No photoreal animal solution exists off the shelf.** Realistic routes:
   quadruped rig + hand skinning + groom, or generic generation for
   silhouette. SMAL-family research is license-locked like SMPL.
5. **Cloud/app routes die.** Audio2Face's desktop app and Omniverse Launcher
   ended 2025-10-01; only SDK/plugin paths remain. Label cloud steps as
   dependencies, especially where a likeness gets uploaded.

## First choices

| Tool | Stage | License / weight | Evaluation & traps |
| --- | --- | --- | --- |
| Blender Sculpt + Hair Curves + Rigify + Cycles | Sculpt → retopo → groom → rig → render | GPL; output is yours; no weights | Best free all-in-one in 2026 comparisons. Traps: mistaking dyntopo for final topology; Rigify does not skin (clean DEF bones before export); groom guides 150–600 → interpolated 40k–120k strands, don't sculpt render density directly |
| [COLMAP](https://github.com/colmap/colmap) (★13.5k) + [OpenMVS](https://github.com/cdcseacave/openMVS) (★4.4k) | SfM/MVS photogrammetry | COLMAP BSD / OpenMVS **AGPL-3.0** (embedding/hosted caution) | OSS photogrammetry reference, standard 3DGS front end. Humans break it via hair, skin specularity, micro-motion; a phone orbit is not a scan. Dense step wants CUDA |
| [Meshroom / AliceVision](https://github.com/alicevision/Meshroom) (★13.2k) | Node-graph photogrammetry | MPL-2.0 | 2025.1.0, Win/Linux, CUDA required, no macOS binary. Friendly GUI, deep node tuning when it fails; one-click defaults don't produce likeness |
| [RetopoFlow](https://github.com/CGCookie/retopoflow) (★3.4k) | Hand-drawn retopology | GPL-3.0, source free, sold build $59.99 | Strip/patch standard; edge flow is a human decision. Automatic tools (Instant Meshes ★6.4k, stalled since 2022; Quad Remesher $59.90/$109.90) must not decide face/joint topology |
| [MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe) | Face tracking | Apache-2.0 code **and** weights; 3.76 MB model | 478 landmarks + 52 blendshapes, on-device. No tongue; lip closure weaker than depth capture; left/right are subject-relative (selfie mirroring); retargeting/filtering is yours to write |
| MetaHuman Animator + Live Link Face (UE) | Face/body capture | UE license (free under $1M revenue); since UE 5.6 usable in other engines, but DNA/RigLogic itself is not redistributable | iPhone TrueDepth / stereo HMC solving tongue, wrinkles, gaze — the current front-runner. Markerless body experimental in 5.8. Dropping to ARKit-52 loses jaw rotation and wrinkle maps; quality is bound to MetaHuman topology |
| [Audio2Face-3D SDK](https://github.com/NVIDIA/Audio2Face-3D-SDK) | Speech → facial animation | SDK/plugins MIT; model under NVIDIA Open Model License (commercial OK); Audio2Emotion weights restricted | Open-sourced 2025-09; the desktop app is gone — don't write "download the app". v3.0 is 725 MB, ~4.4 GiB GPU, CUDA 12.8+, NVIDIA GPU required; maintenance quiet |
| [FreeMoCap](https://github.com/freemocap/freemocap) (★11.2k) | Markerless multi-view mocap | **AGPL-3.0** (propagates to distribution); tracker weights per-component | 2–3 cameras + ChArUco calibration → 3D skeleton. v2 alpha; retargeting is the reported hard part. Not a photoreal face/hand solution |
| [ArmorPaint](https://github.com/armory3d/armorpaint) (★5.5k) / [Material Maker](https://github.com/RodZill4/material-maker) (★6.2k) | PBR painting / procedural materials | ArmorPaint zlib (binary $19); Material Maker MIT | ArmorPaint closest to Substance Painter, thin library, no .spp import. Material Maker is a Designer alternative — projecting hero skin with it is an anti-pattern; use for procedural breakup |
| Cycles Principled + Random Walk SSS / OpenPBR + MaterialX | Skin/eye/hair shading, material exchange | GPL / Apache-2.0 | Waxiness = SSS radius oversized vs scene units (default 0.005 = 5 mm; a 30 m head destroys it). Random Walk needs a closed mesh and doesn't exist in Eevee (viewport ≠ render). OpenPBR still evolving; rasterizers can't reproduce volumetric SSS — same material ≠ same image |
| three.js MeshPhysicalMaterial (Babylon PBR similar) | Real-time skin/eye approximation | MIT / Apache-2.0 | **No true SSS.** Transmission is refraction, not diffusion — raising it on skin makes a glass doll. Clearcoat = cornea/tear line, sheen = peach fuzz, iridescence is not skin. Fake with wrap diffuse + thickness map, label the fake |
| Marvelous Designer (paid) | Pattern → sewing → cloth sim | Individual $39/mo, $280/yr; asset library separate terms | Cheapest professional pattern-based route; MetaHuman DNA import, USD export. Individual tier is personal; small studios get pushed to Enterprise. Cancellation = tool loss, export early. Style3D Atelier ($35/mo) is the budget alternative, cloud-leaning |

## Situational

| Tool | Stage | Terms | Traps |
| --- | --- | --- | --- |
| [FLAME 2023 Open](https://flame.is.tue.mpg.de/) | Parametric head | **CC-BY 4.0, commercial OK** (2025-11 release, registration, no porn/fake clause); older FLAME non-commercial | Mistaking a local `flame2020.pkl` for the CC-BY release is the classic accident. Expression basis differs from old versions; official converter required |
| [3DDFA_V2](https://github.com/cleardusk/3DDFA_V2) (★3.2k, ECCV 2020) | Face fit, landmarks | Code MIT, weights 3.7–13.7 MB, CPU OK; **bundled BFM2009 is academic-only** | Don't ship commercially on the MIT badge. Face only — no scalp, ears, neck. Fine as a light initial fit |
| Hair Tool (Blender add-on, ~$52) | Card/shell conversion, baking | One-time; bound to Blender LTS; presets not redistributable | Gumroad 4.9★, 1,000+ buyers, game-industry standard. A converter, not a sculptor; card alpha sorting, silhouette edges and flow-map errors show immediately in close-up |
| Auto-Rig Pro ($25/$50) | Rig + retarget | GPL add-on, output yours, fully offline | 73,000+ sales, UX rated above Rigify. Smart auto-placement is biped-only; animals are manual. Face rig ≠ ARKit-52 |
| Cascadeur (Indie $96/yr, Pro $396/yr) | Physics-assisted keyframing / mocap cleanup | Proprietary; AI generation is credit-based (cloud element) | For fixing foot skating, center of mass and timing *after* capture. Free tier can't export FBX, so it can't validate a pipeline |
| [GarmentCode](https://github.com/maria-korosteleva/GarmentCode) (★~0.5k, ACM TOG 2023) | Patterns as code | MIT; data CC-BY 4.0; SMPL examples bound by SMPL terms | Emits patterns, not finished garments; cloth solver and material parameters are separate, research-grade UX |
| [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut) (★5.9k, LGPL-3.0) / [SLEAP](https://github.com/talmolab/sleap) (★0.6k, Nature Methods 2022) | Animal pose estimation | DeepLabCut SuperAnimal weights research/non-commercial | Keypoints ≠ photoreal mesh. Use as observation input for rig driving/fitting |
| [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) (★14.1k) | Image → PBR mesh (generic) | Code/weights MIT, but standard pipeline needs non-commercial parts (nvdiffrast, RMBG-2.0) | Officially Linux + 24 GB VRAM. Identity, hands, face and deformation topology are hand rebuilds |
| [TripoSR](https://github.com/VAST-AI-Research/TripoSR) (★7.8k) | Fast blockout | MIT (cleanest in class), ~6 GB VRAM | Previous-generation quality, vertex colors only, invented backs. Don't let speed talk you into shipping it; InstantMesh/Unique3D/Wonder3D/LGM are the same generation, same demotion |
| [Filament](https://github.com/google/filament) (★~19.7k) / [Mitsuba 3](https://github.com/mitsuba-renderer/mitsuba3) (★2.7k, BSD-3) / [OpenMoonRay](https://github.com/dreamworksanimation/openmoonray) (★4.8k, Apache-2.0) | Real-time PBR / research rendering / film path tracing | OSS | Filament itself lists SSS as TODO/approximation — steal its BRDF math, not the engine, for skin. Mitsuba is for BSDF validation/inverse rendering, not production. MoonRay has DreamWorks pedigree; integration is a project |

## Caution / avoid (state your reason if you use them)

| Tool | Problem |
| --- | --- |
| SMPL/SMPL-X/MANO/STAR/SUPR/SKEL (MPI family) | Model files registration-gated, non-commercial (research/education/art); commercial via Meshcapade separately. Exception: shape-blendshape-free Body subset is CC-BY — i.e. without the part that changes body shape. "pip install works" ≠ commercial |
| MICA (ECCV 2022) / SMIRK (CVPR 2024) / DECA / EMOCA | MICA gives metric neutral faces, SMIRK handles extreme expression, but the FLAME/weights terms dominate. EMOCA's own repo says deprecated. Separate identity from expression ownership or you get "expression right, person wrong" |
| SMAL / BARC / AniMer / AnimalAvatar | Quadruped parametrics are MPI research assets; AniMer's MIT code still requires SMAL, so effectively non-commercial. A dog prior does not generalize to cat/horse/bird — outside the shape space it breaks |
| [GVHMR](https://github.com/zju3dv/GVHMR) (★2.4k, SIGGRAPH Asia 2024) and monocular HMR generally | Research/non-profit only + SMPL registration. WHAM/4D-Humans/SMPLer-X/PromptHMR/EasyMocap same verdict. FBX/BVH export undocumented; retargeting is DIY |
| Hunyuan3D-2.1 (★4.9k) | Custom license **void in EU/UK/Korea**, separate contract above 1M MAU; 10 GB shape / 21 GB texture / 29 GB both VRAM; 3.x is cloud-only. Regional exclusion alone removes it from defaults |
| PSHuman (CVPR 2025, ★0.5k, stalled since 2024-12) | Best-in-class identity retention for single-image clothed humans, but 768px needs **>40 GB VRAM** (doesn't fit an RTX 4090). Hands unsolved; retopo/rig separate |
| GaussianAvatar and Gaussian/NeRF avatars | CVPR 2024; identity excellent only for the photographed person in the photographed clothes. SMPL/FLAME + INRIA rasterizer non-commercial terms stack into a commercial lockout. Not an editable mesh, no PBR relighting; loose clothing fails in their own supplementary |
| GaussianHaircut (ECCV 2024) / Neural Haircut (ICCV 2023) / USC-HairSalon | Hair reconstruction is a stack of CC-BY-NC terms. USC-HairSalon is non-commercial, no redistribution, and conditions propagate to derivatives (fitted parameters, trained weights) — silent contamination of a commercial asset is the typical accident |
| ZBrush ($49/mo) / Wrap4D (~$7,700) / Ornatrix, Yeti / Faceware, Dynamixyz, JALI / Substance Painter, Mari / TexturingXYZ SKAP | All real, all paid/host-bound/subscription. Wrap doesn't create likeness — it assumes a good scan and a good base mesh. SKAP is cloud/credit-based and uploads geometry (conflicts with local-first, and an IP concern). Ornatrix/Yeti assume Maya, awkward in a Blender-centered pipeline |
| SadTalker / Wav2Lip; Polycam / KIRI Engine; Rokoko Vision / DeepMotion | First pair: 2D video generation, no mesh/rig/relighting (Wav2Lip has no license file and states commercial prohibition). Rest: cloud processing — likeness material leaves the building. Draft/location-scout use only |

## Minimal pipelines (hints, not recipes)

- **Original hero, offline render:** MPFB/Blender Base Mesh or Anny/GNM base
  → sculpt identity → hand retopo → skin via de-lit albedo + roughness
  variation + SSS at real scale → strand groom → Rigify/Auto-Rig Pro +
  correctives → Cycles. Gate still → silent → sound.
- **Real-time character:** same base, decimate with silhouette checks, cards
  for hair, wrap-diffuse fake SSS labeled as fake, ARKit-52 only if tongue/
  gaze/wrinkles are expendable, crowd cost measured with groom substitutes.
- **Animal:** paid specialist model if its DCC groom survives your pipeline,
  else quadruped rig + hand skinning + painted base with cards at the
  silhouette; DeepLabCut/SLEAP keypoints as motion observation, gait phase
  verified by footfall table.
- **Capture-driven:** MediaPipe (local, Apache) for face, FreeMoCap or CMU
  for body, cleanup and contact locking budgeted as the main cost; check
  every model file's license before the first frame, not after delivery.
