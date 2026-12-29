# Asset sources for photorealistic humans and animals

Checked 2026-12-29. Headline: a finished photoreal character that is free,
commercial **and** redistributable essentially does not exist. What is free
is foundations (parametric bases, specimens) — skin, hair, eyes, clothes
and performance are still yours to make or buy. Paid scans standardly allow
embedding in a product, not redistributing the raw file.

## Free foundations (redistribution OK)

| Source | What you get | License | Traps |
| --- | --- | --- | --- |
| [MPFB](https://github.com/makehumancommunity/mpfb2/blob/master/LICENSE.md) | Parametric human, rig, expressions, clothes in Blender | Bundled assets **CC0**, code GPLv3, no account | Clearest redistribution terms available. Not photoreal as-is |
| [Blender Human Base Meshes](https://www.blender.org/download/releases/5-0/) | Realistic/stylized bodies, heads, hands/feet, skeleton; quads, UV/UDIM, multires | CC0 | Sculpt foundation only: no rig guarantee, skin, hair, clothes |
| [Anny](https://arxiv.org/html/2511.03589) (NAVER, 2025) | Differentiable parametric body, age/sex/height/weight, ~104 bones, local PyTorch | **Apache-2.0 + CC0 assets** | SMPL-X compatibility mode is non-commercial — commercial use is native topology only. No texture/hair/clothes |
| [GNM](https://github.com/google/GNM) (Google, 2026) | Head 17,821 verts, identity 253 + expression 383, eyeballs/teeth/tongue; body preview | **Apache-2.0 code and weights**, no approval gate | Body is preview-grade; vendor-reported accuracy; no hair/clothes/texture. Likeness fitting still needs consent law |
| MHR (Meta Momentum Human Rig, 2025-11) | Parametric body+hands, 18,439 verts, UV, FK | Apache-2.0 per multiple secondary sources — **verify primary license before adopting** | The photo→parameter estimator (SAM 3D Body) is a separate Meta SAM License, gated. A clean model with a locked estimator is half a pipeline |
| [ICT FaceKit Light](https://github.com/USC-ICT/ICT-FaceKit) | Head 26,719 verts, 100 identity modes, 53 ARKit-style expressions | **MIT, Light only** | Light has zero albedo modes (shape only); Full is paid commercial. Don't extend the MIT label to Full |
| [FLAME 2023 Open](https://flame.is.tue.mpg.de/modellicense.html) | Head model from 33k+ scans | **2023 Open only: CC-BY, commercial OK**, registration required | Every other FLAME version is non-commercial; an old file left in a repo is a violation. Coefficient conversion needed |
| [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) | 115 rigged avatars, facial blendshapes, LODs, motions | **MIT** (keep notice) | Repo archived; looks dated against modern hero standards; Unity-leaning |
| [Smithsonian Open Access](https://www.si.edu/openaccess/faq) | Animal specimens, fossils, skeletons, statues; glTF/OBJ | CC0-marked items: commercial + redistribution OK | Specimens/taxidermy, not living animals; fur, muscle, gait rig are yours. CC0 does not erase trademark/likeness rights (their own FAQ says so) |
| [Poly Haven](https://polyhaven.com) / [ambientCG](https://ambientcg.com) | Studio HDRIs to 16K, fabric/leather PBR | **CC0**, no account | No characters. Softbox shapes bake into eye reflections; trademarks/people inside an HDRI aren't cleared by CC0 |

Late-2025/2026 shift worth knowing: Anny, MHR and GNM are Apache-2.0
parametric models, so SMPL-family (non-commercial, registration-gated) is
no longer the only option. They are new — verify primary licenses, and
expect no texture/hair/clothes from any of them.

## Paid scans and stores (embed yes, redistribute no)

| Source | Strength | Terms | Traps |
| --- | --- | --- | --- |
| [Renderpeople](https://renderpeople.com/free-3d-people/) | 5,000+ rigged/posed/animated/4D people; **free samples are commercial-OK**, no registration | No redistribution or extractable delivery | Rigged 10–15k quads, 8K textures: archviz/crowd/mid-distance. Close-up face/hands/hair insufficient; clothes baked into scan |
| [3D Scan Store / Ten24](https://www.3dscanstore.com/terms-and-conditions-licensing) | Hero heads/bodies, hands/feet, skin detail | Personal / Business R&D / Business Commercial Single Project tiers | **Free head is personal-use only.** No character-maker embedding, OSS release or AI dataset use; likeness/trademark clearance is on you, per their terms |
| [HumanAlloy](https://humanalloy.com/pages/3d-people-for-archviz) | 4,700+ posed people, ~€10.40 each | Commercial license included; AI training separate | Model releases + 180-camera capture claimed. Current line is **fixed pose, no rig** — don't confuse with older rigged stock |
| [AXYZ metropoly/anima](https://api.axyz-design.com/en/metropoly) | Archviz crowds, posed/rigged/4D | Standard is render-centric; **game/interactive/AI needs Extended** | anima is subscription + encrypted assets — hard to keep as an offline asset. Crowd-optimized, not hero |
| [Reallusion ActorCore / Character Creator](https://www.reallusion.com/license/content.html) | Scanned rigged people, parametric generation, FBX/USD | iContent (internal render only) / Standard (export, game) / Enterprise | **Cheap iContent cannot leave the building.** Editorial items may include real people without model releases, by their own EULA definition |
| [DAZ Genesis](https://www.daz3d.com/blog/daz-3d-interactive-license) | Parametric body, huge morph/clothing ecosystem | Standard = commercial 2D render/video only; game/app embedding needs per-item Interactive License | "Free base" ≠ free game asset; some items have no Interactive License at all. Clothes/hair follow the same structure |
| [MetaHuman](https://www.metahuman.com/faq) | High-end digital human, face/body rig | UE license (free under $1M revenue); other-engine use allowed per FAQ since UE 5.6 | Creation is UE-only and autorig/texture synthesis needs internet — fails a strict local/offline rule |
| [Massimo Righi](https://www.massimorighi.com/license-agreement/) | Photoreal animals (horse, wolf, dog…), quads, UV, rig, 8K | Commercial film/game/ads OK; no redistribution, no AI training | Animal specialist with clear terms, but the core is **Maya/Arnold/XGen groom** — move to Blender/UE and the fur falls off |
| [PROmax3D Animals](https://www.promax3d.com/collections/animal) | Rigged/game-ready/fur animal catalog | Royalty-free; no raw redistribution/AI training; Editorial = non-commercial | Fur version and game-ready version are different products (Ornatrix/XGen assumed). Thin independent evaluation |
| [TexturingXYZ](https://texturing.xyz/) | Scanned skin/face displacement, pores, wrinkles, eyes, 8–16K | Paid, personal/commercial tiers, no raw redistribution | VFX/cinematic standard. UV layout, scale, mid-level and subdivision must match or it's noise. Their SKAP tool is cloud processing — excluded under local-first, and it uploads geometry |
| [3D.sk](https://www.3d.sk/site/help) | Photo reference, head/body/hand scans, eyes/skin/hair, some animals | Hobby non-commercial / Commercial production / AI training separate | Raw heads ~1.6M tris, 8K, no retopo, baked lighting. A reference photo's model release does not necessarily cover a recognizable digital double, ads, avatars or training |
| [Fab / Quixel Megascans](https://quixel.com/news/update-megascans-are-going-free-again) | ~23,000 scanned assets (leather, imperfections, environment) | Free library since 2026-11 under Fab Standard: commercial embedding, **no standalone redistribution**; Epic account | "Free ≠ CC0." Never put raw files in a public repo |
| Clothing: Poliigon, Blendkit, CONNECT (Marvelous), CGTrader | Fabric/leather PBR, Blender clothes/hair, pattern garments | Per-item; raw sharing forbidden; Basic/Extended tiers | Clothing is a trap field: render-only, unrigged, unsimulatable, brand/Editorial items, .zpac/.zprj lock-in (no refit/resim without MD/CLO; OBJ/FBX export loses sewing data). A preview proves neither rig, UV nor fit |
| Hair card/groom packs (Gumroad etc.) | Card atlases (4K, hair types 1A–4C), beard/brow, Blender grooms | Legacy ArtStation Standard capped commercial use (1 project, sales/view limits); Extended unlimited; marketplace wind-down announced 2026-12 — verify per item | Quality is decided by alpha sorting, overdraw, root darkening, LOD popping — not atlas resolution. "Free" is not CC0 |

## Research datasets (assume: cannot enter a product)

| Source | Content | Terms & traps |
| --- | --- | --- |
| [SMPL / SMPL-X](https://smpl-x.is.tue.mpg.de/modellicense.html) | De-facto standard parametric body | **MPI non-commercial** (research/education/art), registration, no redistribution, commercial NN training explicitly banned. Commercial via Meshcapade, pricing unpublished. Only the shape-blendshape-free Body subset is CC-BY. MIT-licensed methods still need the non-commercial model file to make a mesh |
| [AMASS](https://is.mpg.de/ps/code/amass-dataset) | 45 h mocap as SMPL-H/X parameters | Non-commercial, no redistribution, no commercial training; NC propagates into weights (WHAM etc.). For commercial motion use CMU directly |
| [BEDLAM / AGORA](https://bedlam.is.tuebingen.mpg.de/license.html) | Synthetic RGB/depth/seg video, SMPL-X ground truth | **Synthetic ≠ license-clean**: rendered from MPI assets, non-commercial, no redistribution. The recipe (Anny/MHR + CMU + cloth sim + HDRI) is reproducible; the data is not |
| [FaceScape](https://github.com/zhuhao-nju/facescape) | 847 people × 20 expressions, isomorphic mesh, 4K + displacement | Non-commercial, license-key application; only allow-listed IDs may appear in papers, some eyes mosaicked. Consent scope does not cover product use |
| [THuman2.0/2.1](https://github.com/ytrock/THuman2.0-Dataset) | 500→2,500 clothed body scans | Non-commercial (game/film/app and commercial training explicitly excluded), encrypted, email application, static pose, no rig |
| [Multiface](https://github.com/facebookresearch/multiface) / Ava-256 / NeRSemble | Meta face capture (13 / 256 / 222 people) | CC-BY-NC-class, research consent only; practical wall is size (65 TB / up to 32 TB / 1.5 TB+); GDPR withdrawal can remove subjects |
| [SMAL](https://smal.is.tue.mpg.de/) / BARC / AniMer / AnimalAvatar | Quadruped parametric (3,889 verts, 35 joints), dog avatars | SMAL/BARC MPI non-commercial; AniMer is MIT code that **requires the non-commercial SMAL file**. Shape space from **41 toy figurines**; no fur/texture prior; non-dog species are extrapolation |
| StanfordExtra / APT-36K | Dog / 30-species 2D keypoints | Annotations MIT, but source images are Stanford Dogs / YouTube — image rights remain. Pose reference/evaluation only, no 3D |
| [CMU Mocap](https://mocap.cs.cmu.edu/) | 2,605 trials | **Commercial embedding OK**, resale of data banned, no account. Safest commercial motion source; no fingers, noisy, retargeting required |
| Mixamo / Rokoko free packs / [Bandai Namco](https://github.com/BandaiNamcoResearchInc/Bandai-Namco-Research-Motiondataset) | Humanoid motion | Mixamo commercial-OK but Adobe ID + cloud; raw files in a public repo = redistribution violation. Rokoko packs commercial-OK, email form. Bandai Namco **CC-BY-NC**, non-commercial |

Excluded: Basel Face Model (non-commercial, derivative limits — FLAME Open/
GNM/ICT replace it), BU-3DFE/4DFE, Bosphorus, FaceWarehouse (2006–2014,
professor-email applications, quality), Human3.6M/3DPW (evaluation; NC
propagates), CustomHumans/DNA-Rendering/ActorsHQ (institutional email
required, silent rejection otherwise), Animal Kingdom (YouTube-sourced),
Scan The World/MyMiniFactory (NC-heavy, STL, unrigged), MorphoSource
(specimen repository, approval, non-commercial), NIH 3D (anatomy reference),
Eisko free digital double (CC BY-NC-ND, look-dev only), FreePBR (free =
non-commercial), Substance 3D Assets (subscription, no extractable
redistribution), AI-generated "CC0" skin/fur textures (no provenance).

## Likeness notes (summary, not legal advice)

- **File copyright and model release are different things.** Buying a scan
  does not necessarily permit a recognizable digital double, avatar,
  advertising use or AI training. If the result is identifiable, get written
  purpose-specific consent: 3D reproduction, still/video/game, ads,
  merchandising, AI training, term, territory, sublicensing, sensitive
  contexts, name use.
- **Japan:** no comprehensive publicity-rights statute; case law (Supreme
  Court 2012-02-02, Pink Lady) recognizes publicity rights in name/likeness
  with customer-attracting power, derived from personality rights. Ordinary
  people's portrait rights exist separately — "not famous" ≠ "free to scan
  and publish". Post-mortem scope/term is less clear than copyright.
- **US:** no general federal right of publicity; state law (California Civ.
  Code §3344, post-mortem §3344.1 ~70 years; Tennessee ELVIS Act for voice;
  Illinois, New York…). "US cleared" as a blanket claim is false precision.
  NO FAKES Act was still a bill at end of 2026.
- **EU:** a face photo is personal data; processing that uniquely identifies
  someone can become GDPR Art. 9 biometric data needing explicit consent or
  another exception. AI Act Art. 50 transparency (deepfake disclosure,
  applying 2026-08-02) substitutes for none of consent/GDPR/trademark.
- **Editorial = warning label:** likeness/trademark/property not cleared.
  Free, educational, OSS or demo use can still count as commercial when it
  promotes or ships a product. Logos, team kits, uniforms, tattoos and
  copyrighted characters likewise.
- **Animals:** usually owner/property permission plus trademark. Famous
  animals, zoo animals, racehorses and brand pets are not generic wildlife;
  get the owner's written permission for someone else's pet.

## Adoption checklist (per item)

1. Four separate answers: file copyright / likeness consent / allowed
   outputs & media / raw redistribution. If any is "probably fine", stop
   and confirm in writing.
2. What does setup download, and under what license (model file, weights,
   dataset)? Does NC propagate into your weights/outputs?
3. Posed or rigged? Hero resolution or crowd? How is color stored, and is
   lighting baked in?
4. Groom dependency: strands/cards/shells, which DCC, what survives export?
5. Registration reality: instant account, manual application (days–weeks),
   or institutional-email-only? Design around Anny/MHR/GNM/CMU if schedule
   matters.
6. Record source, version, date, terms and consent scope next to the asset.
