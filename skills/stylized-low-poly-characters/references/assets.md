# Asset sources for low-poly characters

Checked 2026-12-29. Local/offline first: free download is fine, account-
gated and cloud generation are downgraded. License is **per item, not per
site** — the single most common trap. "Free" usually means "embed in a
product", not "redistribute the raw file".

## First choices (CC0, rigged, consistent style)

| Source | Use it for | License | Traps |
| --- | --- | --- | --- |
| [Kenney](https://kenney.nl/assets/category:3D) | Mini/Blocky Characters, Cube Pets, kits (~50 3D packs) | All CC0, no account, redistribution OK | Color lives in a shared colormap atlas — recolor means editing the atlas. Some animated packs are FBX-only. Automated download may 403; plan manual zip |
| [Quaternius](https://quaternius.com/) | Universal Base Characters, [Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) (120+ clips), Ultimate Monsters, **Animated Animals (12 species — the main CC0 animal source)** | Mostly CC0, no account | Newer packs are moving to QAL (own license: commercial OK, no credit, but no redistribution/resale of the assets). Check per pack. Older packs lack glTF; downloads route via Drive/itch |
| [KayKit](https://kaylousberg.itch.io/kaykit-adventurers) | Adventurers + Skeletons, [Character Animations](https://kaylousberg.itch.io/kaykit-character-animations) (161 clips), Dungeon | Free tier CC0, commercial OK, no account needed (itch) | Character GLB contains no clips — extract them from the separate animation GLB (mannequin included). Color is UV position on one gradient atlas. .blend is paid tier. Rated 4.9/5 (305 ratings) on itch |

Independent comparisons in late 2026 consistently converge on these three.
Animals: Quaternius is close to the only CC0 option with rig + clips; beyond
it, expect paid samplers or AI-generated packs of unclear provenance.

## Search-wide sources (verify every item)

| Source | Strength | License shape | Traps |
| --- | --- | --- | --- |
| [Poly Pizza](https://poly.pizza) | 10,700+ single models, API with GLB links, no login to download | Per item CC0 **or** CC-BY | Same author splits licenses; Quaternius work may be CC-BY here but CC0 on the author's site — fetch from the source when CC0 matters |
| [Polyfork](https://polyfork.dev/) | ~5,000 models, characters on a shared skeleton (idle/walk/run), parametric variants, vertex colors, GLB/FBX/USDZ | Free meshes CC-BY 4.0 **or** own license (no credit, no redistribution) | New since ~2026-11, longevity unknown; faceted look only; recoloring limited |
| itch.io (general) | Personal packs beyond the big three; game-jam standard | Per pack, CC0 to custom no-resale | 2026 brought a flood of AI-generated packs; CC0 label says nothing about provenance or quality. Filter by author track record |
| [OpenGameArt](https://opengameart.org/) | ~5,000 3D items since 2009, license filter | CC0/CC-BY/CC-BY-SA/OGA-BY/**GPL** per item | GPL/SA can conflict with closed commercial distribution. Style and quality vary wildly. CC0 filter is mandatory |
| [Sketchfab](https://sketchfab.com/) | Largest volume, best preview, animation filter | Per item CC0/CC-BY/NC/ND/SA/Standard; **account required to download** | NC/ND mixed in; a CC label on fan art / brand models is void (uploader isn't the rights holder); Standard = no redistribution |
| [Blendkit](https://www.blendkit.com/) (ex-BlenderKit) | In-Blender search, ~24k free models | Royalty-Free or CC0; RF forbids reselling the asset itself | Realistic-leaning, .blend-centric; distributing in extractable form is restricted |
| [Poly Haven](https://polyhaven.com) / [ambientCG](https://ambientcg.com) | CC0 textures/HDRI/realistic props, API, no account | All CC0, redistribution OK | No low-poly characters; realistic PBR fights flat-color art direction. Use for environments, not characters |
| [Lospec palettes](https://lospec.com/palette-list/tag/cc0) | Thousands of pixel-art palettes | **No site-wide grant**; most palettes carry no license statement | Only cc0-tagged palettes are explicit. For commercial work use those, or author your own palette "inspired by" |
| [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) | Fox (Survey/Walk/Run), CesiumMan — pipeline test fixtures | Per model CC0/CC-BY mix (Fox: mesh CC0, rig/anim CC-BY) | A validation set, not an asset library; logos are trademarks |
| [Babylon.js Asset Librarian](https://doc.babylonjs.com/toolsAndResources/assetLibrarian) | Official CC0 library, raw files on GitHub | All CC0 per official docs | Thin on animated characters. Note: three.js example models (Xbot etc.) are Mixamo-derived — repo MIT does not make the model MIT |

## Animation-only sources

| Source | Terms | Traps |
| --- | --- | --- |
| Quaternius Universal Animation Library / KayKit Character Animations | CC0 | Retargeting still required; check rest pose and bone names |
| [CMU Mocap Database](https://mocap.cs.cmu.edu/) (2,605 trials; converted packs on itch) | Commercial embedding OK, **resale of the data forbidden even after conversion** | Early-2000s quality: foot sliding, jitter, finger noise, not in-place, skeleton differs per subject. Budget cleanup |
| [Rokoko free mocap packs](https://www.rokoko.com/resources/rokoko-mocap-16-free-walk-and-run-cycle-animations) | Commercial use stated; name/email form to download | FBX 30 fps, Mixamo/UE/HIK skeletons. Their video-to-motion generation is cloud — excluded by the local-first rule |
| Mixamo (Adobe) | Free, commercial OK, no credit; **raw-file redistribution, asset packs and AI training forbidden** | Adobe ID + cloud upload of your mesh; biped humanoid only; FBX/DAE only, no glTF; terms can change. The de-facto standard, but it breaks offline and public-repo workflows |
| [Bandai Namco Research Motiondataset](https://github.com/BandaiNamcoResearchInc/Bandai-Namco-Research-Motiondataset) | **CC BY-NC 4.0 — non-commercial only** | Stylized BVH (energetic/tired…) is tempting and well-regarded (★3.5k); reference/non-commercial use only |

## Parametric bases

| Source | Terms | Traps |
| --- | --- | --- |
| [MPFB](https://github.com/makehumancommunity/mpfb2) (MakeHuman for Blender) | Code GPL, core assets **CC0**, commercial OK, no credit | Dense realistic base — stylize + decimate yourself; community asset packs mix CC0/CC-BY. Prefer MPFB over standalone MakeHuman (AGPL bulk-export clause) and over MB-Lab (AGPL base) |
| VRoid Studio / VRoid Hub / BOOTH | Free, commercial use and sales allowed, but **not CC0** (pixiv retains copyright; per-model VRM conditions on Hub/BOOTH, mostly no redistribution) | Dense anime-uniform base; building a character creator on it needs separate permission |
| [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) | MIT (keep copyright notice), 115 rigged avatars, 4 LODs, 417 animations, facial blendshapes | Repo archived 2022-10; realistic, FBX, Bip01/Bip02 skeletons. Useful as animation/LOD reference |

## Excluded or caution

- **AMASS / SMPL family** — non-commercial research only; restrictions
  propagate into trained weights.
- **Unity Asset Store free / Fab free** — commercial embedding OK, raw-file
  redistribution and extractable formats forbidden; account required.
  Conflicts with public repos and sample distribution.
- **TurboSquid free** (non-commercial), **CGTrader free** (royalty-free terms
  clash with shipping an extractable GLB on the web; Editorial mixed in),
  **Free3D** (personal-use mixed in), **3DModelsCC0 / CGDuck** (license
  provenance unverifiable).
- **Smithsonian Open Access / NIH 3D** — legitimate CC0 scans, but dense and
  unrigged; shape reference only.
- **Godot Asset Library** — mostly add-ons/templates; GPL mixed in; check
  whether the code license statement covers the assets.

## Adoption checklist (per item)

1. License read on the item page, from the rights holder — not the site
   banner, not a re-upload.
2. Redistribution: may the raw mesh/clip ship in a repo, sample or mod?
3. How is color stored (baked texture / shared atlas / gradient atlas /
   vertex colors) and can it be re-paletted?
4. Rig and clips actually present, in which file, rest pose, bone names,
   in-place or traveling?
5. Format path to glTF without losing skin/morphs; separable parts (head,
   accessories) or one fused mesh?
6. Record source URL, version, date, terms next to the asset in the project.
