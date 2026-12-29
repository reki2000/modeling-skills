# Local character tools and Blender alternatives

Choose one authoring path and one viewer for the shot. Download tools,
dependencies, sample assets and browser bundles once, then test offline.
Record versions and asset licenses. Compare startup time, peak RAM, GPU
memory and frame time on the same scene before calling a setup lightweight.

## Shape and rig

| Tool | Good first task | Handoff and limits |
| --- | --- | --- |
| [Blockbench](https://www.blockbench.net/) | Build a faceted animal or human in a Generic Model project. Group limbs, jaw, eyelids and ears around anatomical pivots. | Test glTF export with one animated group first. Rigid segments suit stylized bends. Check project format support before planning smooth skinning. |
| [Dust3D](https://github.com/huxingyi/dust3d) | Sketch a torso and branching limbs with connected nodes. Vary radius to compare silhouettes. | Inspect automatic rigging where supported. Check shoulder collapse, paw placement and joint weights before detailing. |
| [Wings 3D](https://www.wings3d.com/) | Refine polygon loops around the mouth or bevel a hard-edged costume. | Use OBJ for a static mesh. Rig and animate downstream. |
| [MakeHuman](https://github.com/makehumancommunity/makehuman) | Set human proportions and select a skeleton for a reusable base. | Check the selected exporter's bone axes, units and facial targets. Verify rights for add-on clothes and hair separately. |
| [SculptGL](https://github.com/stephomi/sculptgl) | Run a local copy to sculpt a brow, muzzle or cheek study. | Keep a separate high-resolution sculpt. Remeshing changes vertex correspondence, so transfer detail before authoring morphs. |
| [Trimesh](https://trimesh.org/) | Script static mesh creation, dimensions, normals and component checks in Python. | Export a GLB preview. Keep the original animated file, since geometry processing can discard skins, clips or morphs. |
| [Manifold](https://github.com/elalish/manifold) | Use Python manifold3d or JavaScript WASM for solid unions and differences on accessories. | Start from closed manifold solids. Keep boolean operations away from finished facial loops. |

## Render and play motion

| Tool | Choose it for | First check |
| --- | --- | --- |
| [three.js](https://threejs.org/) | A small custom web viewer with GLTFLoader and AnimationMixer | Play named clips and inspect morph weights. Bundle any required decoders locally. |
| [Babylon.js](https://doc.babylonjs.com/) | Web scenes with PBR, cameras and AnimationGroup playback | Load the glTF plugin and test a transition with two independently animated actors. |
| [Filament](https://github.com/google/filament) | Native mobile PBR previews via gltfio | Match exposure and environment lighting. Apply animation and update bone matrices each frame. |
| [pyrender](https://pyrender.readthedocs.io/) | Scripted color and depth checks of static poses | Configure EGL or OSMesa before importing OpenGL on headless hosts. Supply evaluated geometry for each pose. |
| [Mitsuba 3](https://mitsuba.readthedocs.io/) | Offline path-traced portrait studies with controlled cameras and materials | Export posed OBJ or PLY geometry, build a scene and assign materials explicitly. Budget for sampling noise and render time. |
| [Godot](https://docs.godotengine.org/en/stable/) | Interactive decisions, locomotion and transitions in AnimationTree | Import GLB, map clips to states and confirm root displacement has one owner. |

## Try a minimal pipeline

- **Stylized game character.** In Blockbench, key a head turn and an ear
  flick on separate pivots. Export glTF and play it in three.js or Godot.
  Trigger the turn during a walk and inspect planted feet. If optimizing
  with [glTF Transform](https://gltf-transform.dev/), compare clip names,
  duration, pivots and facial poses before and after optimization.
- **Portrait.** Start with MakeHuman for a human or a Dust3D animal study.
  Refine a static copy in SculptGL. Match the profile under side light in
  Mitsuba 3. For motion, retain the rigged master and transfer changes to
  compatible topology in a rigging editor before exporting posed frames.
  OBJ carries neither skeleton nor expression tracks.
- **Unattended preview.** Generate a solid prop with Manifold, inspect
  dimensions with Trimesh, then use pyrender to save front and profile
  images at fixed camera distance. For animated GLB validation use a local
  three.js viewer instead, sampling neutral, peak and recovery times.
  Compare eye direction, contact points and bounding boxes across frames.
