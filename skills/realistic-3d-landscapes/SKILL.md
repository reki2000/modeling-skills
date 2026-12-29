---
name: realistic-3d-landscapes
description: >-
  Build realistic 3D landscapes using local AI models and procedural tools
  (Blender, Infinigen, Blosm, BlenderGIS, Depth Anything 3, TRELLIS.2,
  Poly Haven, ambientCG, three.js, Babylon.js). Use when creating 3D terrain,
  natural environments, real-world geographic scenes, photo reconstructions,
  or web-ready landscape assets locally without cloud generation APIs.
---

# Build realistic 3D landscapes with local AI and procedural tools

## Apply the local-only rule first

- Keep generation, inference, and rendering on the local machine. Exclude cloud generation, hosted APIs, and hosted demos even when a tool offers them as a feature, such as the cloud generation tools inside Blender MCP or the image and video generation skills inside Open 3D Skills.

- Allow one-time downloads of free code, model weights, and free assets. Poly Haven and ambientCG assets, free geographic data, and published model weights are acceptable inputs, and the work after download must run offline.

- Judge the license by the actual checkpoint and dependency models you will run, not by the repository badge. Several tools split licenses by weight size or bundle non-commercial components, and Tencent-derived code can carry region restrictions.

- Record the source, license, and download date of every asset and weight you use, so a later commercial or regional use can be checked without re-researching.

- Read [the tool catalog](references/tools.md) before choosing tools. It lists repository URLs, external evaluations, hardware weight, license traps, and lighter alternatives for each tool, checked on 2026-12-29. Re-check stars, releases, and licenses before relying on them later.

## Choose by the kind of landscape

- Start from what the scene is, not from a favorite tool. A real place, an invented natural scene, a prompt-generated world, a photo reconstruction, and a web scene each have a different default path below.

- For a real place, import geography into Blender with Blosm when appearance matters, or BlenderGIS when coordinate fidelity and offline files matter. Start with a small area, confirm the data terms, and treat API key setup as a user step.

- For invented nature rendered as stills or synthetic data, use Infinigen and budget time and memory for seed trials and decimation. For a background that only needs to read well, use A.N.T. Landscape with EZ-Tree and finish in minutes instead of hours.

- For a world generated from text or one image, use HunyuanWorld locally after checking its regional license limits and GPU budget. Check for a newer successor version before installing, since this line moves fast.

- For a landscape reconstructed from photos or video frames, estimate cameras and depth with Depth Anything 3 or VGGT, fall back to COLMAP for long sequences or metric scale, and treat meshing or Gaussian splatting training as a separate step. Calibrate scale with a known dimension before claiming real-world size.

- For single props such as rocks, trees, or building parts from one image, use TRELLIS.2 when a 24 GB GPU is available and a PBR mesh is the goal. Drop to TripoSG, Stable Fast 3D, or TripoSR as VRAM shrinks, and say plainly which quality and license tradeoffs that drop causes.

## Build the scene in layers

- Set the sky and light before detail. On the web, use Three Geospatial when physical sky, sunset, and volumetric clouds are the point, and the three.js Sky shader when a gradient sky and sun are enough. In Blender, light from a Poly Haven HDRI and match sun direction to it.

- Take surface materials from free scanned assets first. Use the Poly Haven API rather than scraping, fill gaps from ambientCG, and generate textures with Dream Textures or Material Maker only for what scanned assets do not cover.

- Prefer deterministic procedural detail over generated detail where tiling and repeatability matter. Material Maker graphs and Geometry Nodes scatter can be edited, diffed, and re-run, while generated textures cannot.

- Clean every generated or scanned mesh before placing it. Repair holes and normals with PyMeshLab, inspect and convert with trimesh, and compress web delivery assets with gltfpack or glTF-Transform.

- Add people and animals last. Apply existing CC0 clips from Mesh2Motion when a standard motion suffices, and generate controlled motion with Kimodo only when path or pose constraints justify its GPU cost. Budget retargeting and foot-slide cleanup either way.

## Operate Blender and the web safely

- Drive Blender through headless Python scripts by default, so runs are reproducible and batchable. Use an MCP connection only for interactive look-and-fix work, with telemetry off, cloud generation tools unused, and no port exposed beyond localhost.

- Treat arbitrary code execution in Blender as a real risk. Work on a copy of the scene, review skill scripts before installing them, pin versions, and never open untrusted blend files in an environment where an agent can execute code.

- Pick the web runtime by weight. Use three.js for a lightweight landscape viewer and as the base for Spark splats, Babylon.js when physics, GUI, or XR are part of the product, and Filament when embedding consistent glTF PBR rendering in an app.

- Render stills with Blender Cycles by default. Reach for MoonRay only for a USD based film pipeline, and LuxCoreRender when caustics, glass, or water dominate the shot.

## Verify what was actually drawn

- Render several labelled variants from the same camera angles and ask the user which looks most natural before finalizing. Numeric checks and successful generation logs do not prove the scene looks right.

- Check scale, horizon, sun direction, shadow direction, and material tiling in the rendered image, not only in scene parameters. Generated backsides and relative depth are estimates, so inspect the angles the audience will actually see.

- Measure the delivered weight. Report polygon counts, texture sizes, splat counts, and frame cost on the target device class, and decimate or compress before calling a web scene done.

- Report which tools ran locally, which free assets or weights were downloaded, and which license conditions apply to the result. Name anything excluded because it needed a cloud service.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Poly Haven](https://polyhaven.com) for free CC0 HDRIs, PBR textures, and models through its API. Verify the license page and use a distinct user agent, and never scrape the site.

- [ambientCG](https://ambientcg.com) for free CC0 materials and HDRIs that fill Poly Haven gaps. Cache downloads, since its API is not enterprise grade.

## Alternatives for better results

- Combine a heavy generator with a light finisher instead of forcing one tool to do everything. Generate shape with a model, texture from scanned assets, scatter procedurally, and compress for delivery.

- Prototype the composition with lightweight stand-ins first, such as Sky shader, noise terrain, and instanced trees, and spend GPU hours only after the camera and light already work.

- Keep a seed and parameter log for procedural and generated steps, so a good result can be reproduced and a bad one can be varied deliberately instead of by luck.
