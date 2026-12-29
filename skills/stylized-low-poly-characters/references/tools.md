# Local tools for low-poly characters

Checked 2026-12-29. Local/offline first; paid and cloud options are marked.
Stars are approximate at check date. License column separates **code /
weights / bundled assets** — conflating them is the standard mistake.

## Conclusions first

1. **AI generation ≠ finished low-poly.** TRELLIS.2 / Hunyuan3D / TripoSR
   output dense triangle soup; independent comparisons state plainly that
   anything animated needs retopology regardless of generator. The few
   systems emitting artist-style low-poly meshes (MeshAnything family) cap
   at ~1,600 faces and are non-commercial-licensed.
2. **Auto-retopology ≠ deformation topology.** Blender's own manual warns
   automatic remesh creates no joint/eye/mouth loops. Automatic for props
   and scans; hand-placed loops for bending characters.
3. **Cloud dependencies die.** Ready Player Me shut its public service
   2026-01-31 after the Netflix acquisition; only downloaded GLBs survived.
   Label Mixamo and friends as cloud + account, every time.

## First choices

| Tool | Stage | License / weight | Evaluation & traps |
| --- | --- | --- | --- |
| [Blockbench](https://github.com/JannisX11/blockbench) (★6.4k) | Blockout → UV paint → bone animation | GPL-3.0; your output is yours. Light, web version exists | The low-poly + pixel-texture specialist. glTF export triangulates quads — keep the project file as source. No sculpting/retopo |
| [Dust3D](https://github.com/huxingyi/dust3d) | Character blockout + auto-rig + procedural animation | MIT (bundled libs differ). Light | Node + radius sketch → watertight mesh; rig templates biped to spider. Fast, but shapes stay within the generator's habits; finish in Blender |
| Blender QuadriFlow + hand retopo ([RetopoFlow](https://github.com/CGCookie/retopoflow) 3 free OSS, 4 paid) | Retopology | GPL / paid | QuadriFlow emits 100% quads but rejects non-manifold input and guarantees no loop placement. Hand retopo remains the standard answer for joints |
| [Mesh2Motion](https://github.com/Mesh2Motion/mesh2motion-app) | Auto-rig + stock animation | Code MIT, assets CC0; browser + offline build, no account | "The open Mixamo", including non-humanoids (fox, bird, dragon, spider). Bones are placed by hand, not AI-fitted. GLB input is safest |
| Rigify (Blender built-in) | Production control rig | GPL, free | Bone placement and skinning are manual (first time: half a day) but IK/FK skills transfer. Compare Auto-Rig Pro only if auto-placement is the bottleneck |
| [xatlas](https://github.com/jpcy/xatlas) (★2.7k) | Auto UV unwrap/pack | MIT, tiny dependency-free C++ | Used by Godot, ArmorPaint, Filament. Built for lightmap/bake UVs — seams won't be artist-intended; fine under palette painting with manual seams |
| [glTF-Transform](https://github.com/donmccurdy/glTF-Transform) | Inspect / optimize / compress glTF (CLI + TS) | MIT, Node | De-facto standard; reported 9.8 MB → 0.45 MB with meshopt+WebP. KTX2 needs KTX-Software separately; over-aggressive quantization breaks UV seams |
| [meshoptimizer / gltfpack](https://github.com/zeux/meshoptimizer) | Simplify, quantize, meshopt compression | MIT, single binary | Faster decode than Draco, web-friendly. npm build can't compress textures — use the native binary. Pair simplification with error checks |
| [Khronos glTF-Validator](https://github.com/KhronosGroup/glTF-Validator) + Babylon Sandbox / model-viewer | Validation, visual check | Apache-2.0 / MIT | Validator is the official referee; "opens in a viewer" ≠ spec-conformant. Run both |
| [MPFB](https://github.com/makehumancommunity/mpfb2) | Parametric human base in Blender | Code GPL, core assets CC0; Blender 4.2+ | Actively developed (2.0.18, 2026-10). Realistic base — stylization is on you; third-party packs vary (CC-BY needs credit) |
| [ArmorPaint](https://github.com/armory3d/armorpaint) (★5.5k) / [Material Maker](https://github.com/RodZill4/material-maker) (★6k) | PBR painting / procedural materials | ArmorPaint zlib (source free, binary $19); Material Maker MIT | ArmorPaint is the closest Substance Painter alternative, thin asset library. Material Maker is a Designer alternative; direct painting is experimental. Both are overkill for flat-color low-poly |
| [trimesh](https://github.com/mikedh/trimesh) (★3.7k) + [manifold3d](https://github.com/elalish/manifold) (★2.4k) | Mesh audit, repair, booleans, simplification (Python) | MIT / Apache-2.0, light | Ideal intake inspection for broken AI meshes. trimesh simplification needs fast-simplification; volume math assumes closed meshes |

## Situational

| Tool | Stage | Terms | Traps |
| --- | --- | --- | --- |
| [Goxel](https://github.com/guillaumechereau/goxel) (GPL-3.0) / MagicaVoxel (free, closed) | Voxel modeling | Light; MagicaVoxel Win/mac only | MagicaVoxel renders beautifully but exports coarse per-color triangles. Goxel exports glTF, runs on Linux. Neither rigs — hand off to Blockbench/Blender |
| [Crocotile3D](https://crocotile3d.com/) | Tile art → low-poly 3D | $29.99 one-time; demo can't save/export; no refunds | Strong for PS1-style tile work, not a general modeler. Demo first |
| [Asset Forge](https://kenney.nl/tools/asset-forge) (Kenney) | Kitbash assembly | $19.95/$39.95, DRM-free; output commercial OK, bundled blocks public domain | Programmer-art and prop volume; everything looks Kenney. Mac build discontinued |
| [Instant Meshes](https://github.com/wjakob/instant-meshes) | Auto quad retopo (standalone) | BSD-3, light; near-unmaintained since 2022 | Isotropic quads ignore body flow; spiral edges, pole chaos. Scan/prop base only |
| Quad Remesher (Exoside) | Auto quad retopo in Blender | $109.90 commercial / $59.90 indie, trial | Best-in-class automatic, density painting — still no guaranteed eye/mouth/joint loops. Budget hand cleanup |
| AccuRIG (Reallusion) | Humanoid auto-rig | Free, commercial OK per FAQ; Windows only, account required | Fallback when Mixamo breaks shoulders/fingers. Free tier: no weight editing, no face bones, motions paid |
| Auto-Rig Pro | Blender rig + retarget + engine export | $50 Full / $25 Lite, 70k+ sales | Buys auto bone placement, remap and export plumbing over Rigify. Unneeded if Rigify suffices |
| [UniRig](https://github.com/VAST-AI-Research/UniRig) | AI auto-rig (skeleton + skin) | MIT, CUDA 8 GB+ VRAM, research code | SIGGRAPH 2025, but the paper-grade checkpoint (Rig-XL) is unreleased; public weights train on other data. Custom skeleton needs retargeting; always visual-QC |
| VRoid Studio | Anime humanoid → VRM | Free; commercial OK but **not CC0** (pixiv copyright, special-terms assets) | Fastest anime face; dense, uniform base. See assets.md |
| [FreeMoCap](https://github.com/freemocap/freemocap) (★11k) | Local markerless mocap | AGPL-3.0, no GPU needed | 2+ cameras + ChArUco calibration, ~30 mm error reported; v2 is alpha, ~10% scale error, some pose paths lack Blender export |
| [PyMeshLab](https://github.com/cnr-isti-vclab/PyMeshLab) | Repair, decimate, remesh (Python) | **GPL-3.0** | Strongest toolbox; if shipping, isolate as subprocess. Reach for it when trimesh isn't enough |
| [Lospec palettes](https://lospec.com/palette-list/tag/cc0) | Color palettes | No site-wide commercial grant | See assets.md — cc0-tagged only |

## Caution / avoid (state your reason if you use them)

| Tool | Problem |
| --- | --- |
| [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) (★11k) | MIT and PBR output, strong on open surfaces — but Linux + 24 GB VRAM officially, voxel-derived topology needs retopo before rigging, and NVIDIA dependencies (nvdiffrast etc.) carry separate licenses |
| Hunyuan3D-2.x (Tencent) | Shape-only fits 6–10 GB, full pipeline up to ~29 GB. Custom license excludes EU/UK/Korea and demands a separate contract above 1M MAU. The quad-generating PolyGen is cloud-API only — clean topology has not come local |
| TripoSR | MIT, ~6 GB, fastest — and coarse: ~98k faces at 256 setting in independent tests, vertex colors only, no UVs, holes/non-manifold reported. Rough-shape checks only |
| [MeshAnything / V2](https://github.com/buaacyw/MeshAnythingV2) | Rare direct artist-style mesh output (V2 ≤1,600 faces, ~8 GB) but **S-Lab License 1.0: non-commercial research only**. Secondary sources often mislabel it MIT |
| Mixamo | Free and commercial-OK, but cloud + Adobe ID, humanoid only, no offline path. Service-termination risk applies |
| Ready Player Me | **Shut down 2026-01-31. Do not adopt.** Keep only as the cloud-dependency cautionary tale |
| DAZ / MetaHuman / Character Creator | Free bases with paid/engine-locked commercial terms; bases far too dense for stylized low-poly. MPFB/VRoid are the straighter path |

## Minimal pipelines (hints, not recipes)

- **Original character, web delivery:** Blockbench or Dust3D blockout →
  Blender hand retopo at joints → Rigify or Mesh2Motion → palette/vertex
  color → glTF-Transform (meshopt) → Validator + viewer → crowd frame-time
  test in three.js/Godot.
- **Fastest playable cast:** KayKit/Quaternius pack + its animation library,
  re-palette via the pack's own color mechanism, verify clip ownership and
  root-motion owner in engine.
- **AI-assisted:** generate for silhouette reference only → trimesh intake
  audit → retopo → treat as hand-built from there. Never ship the raw soup
  as a deforming character, and record the weight license separately.
