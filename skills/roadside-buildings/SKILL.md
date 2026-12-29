---
name: roadside-buildings
description: >-
  Make hundreds or thousands of extruded city buildings look real from a road,
  rail or low flight path without modeling them one by one. Use for facades,
  window layout, wall materials, rooftops and billboards on footprint data
  (PLATEAU, OSM) or placeholder boxes in three.js/WebGL and similar engines,
  or when buildings look like boxes with a window texture.
---

# Roadside buildings: believable at speed, thousands at a time

Goal: from the real camera path, no building reads as a box with a picture of
windows on it. The method is one shared shader plus a small amount of merged
roof geometry, so it applies to every footprint at once.

It comes from a real-time drive along Tokyo's elevated expressways (about
4,300 scanned buildings plus filler boxes). Dimensions fit Japanese cities;
collect local references elsewhere. For terrain, sky and import of real places
see [realistic-3d-landscapes](../realistic-3d-landscapes/SKILL.md).

Fix four facts first: eye height and nearest distance to a wall, speed,
which times of day and weather exist, and the frame budget on the target GPU.
From an elevated road the eye is level with floors 3-5 and **sees roofs**;
from a street it sees shop fronts instead, which this skill does not cover.

## Decide shader or geometry by what breaks the outline

| Part | Do it in | Why |
| --- | --- | --- |
| Window and balcony recess, reveals, cast shadow, rooms behind glass | Shader, on flat walls | Never touches the silhouette; costs no vertices |
| Tile joints, brick, concrete, siding | Scanned texture shared by all | Shading in the photo is enough at road distance |
| Rain streaks, soot, street-lamp glow | Shader, noise and height | Breaks repetition for free |
| Lift tower, plant screen, tank, billboard, parapet | Merged geometry | Seen against the sky, a flat roof line gives it away |
| Louvre blades, fan grilles, tank ribs | Shader on those boxes | One box can carry a whole row of units |
| Railings, billboard frames | Cut-out shader in a **separate** material | `discard` can slow down every wall that shares it |
| Projecting balconies or signs beside the camera | Geometry, near buildings only | A recess shader cannot stick out of the wall |

Formulas: [facade shader](references/facade-shader.md).
Parts, sizes and frequencies: [rooftops](references/rooftops.md).

## Work in this order

1. Fix 6-8 cameras on the real path, by day, dusk and night. Keep the
   "before" shots; every later step is judged against them side by side.
2. Lay out windows from the width of each wall (rules below).
3. Add recess, reveals and shadow. This is the largest single gain.
4. Put scanned walls under a separate paint colour, then grime.
5. Make glass reflect a skyline and tilt each pane slightly.
6. Study photographs of real roofs in the area, then furnish the roofs.
7. Measure cost on a real run, not only on still frames.

## Anti-patterns to check, by symptom

### Windows look wrong

- **A single column of windows in the middle of a wall.** Real walls do not
  look like that. It appears when a fixed margin and bay size are applied to a
  narrow wall. Derive the layout from the wall: apartments and hotels take two
  bays or more across the full width, or none if the wall is under about
  4.4 m. Curtain walls and ribbon windows run through on any width. Scale the
  corner margin with the width (about 7 %, capped at 0.75-1.9 m).
- **Windows cut by corners or by the roof line.** Fit a whole number of bays
  and floors between the margins and stretch the cell, never crop it.
- **Margins in the middle of a flat or curved wall.** Footprints split
  straight walls and turn curves into facets. Join edges whose directions
  differ by less than about 30 degrees into one run and lay out the run.
- **Windows printed on the wall.** Trace the eye ray into the opening. Useful
  depths: curtain wall 0.13 m, hotel 0.26 m, ribbon window 0.34 m, apartment
  balcony 1.15 m. Add the shadow of the opening's edge from the real sun
  direction and darken the inner corners.
- **Rooms slide the wrong way when the camera moves.** The tangent has the
  opposite sign on one of the mesh types (merged versus instanced). Check
  parallax on both with two shots a few metres apart.
- **Every window lit, or the same pattern on each building.** Pick lit rooms,
  colour and brightness per room and seed; more at night, few at dusk.

### Walls look wrong

- **One texture means one colour.** Store the scan divided by its mean colour
  and multiply by a paint colour, so 8 scans times 8 paints give 64 walls.
  Eight 512 px layers fit in about 170 KB as WebP.
- **Tiles as big as doors.** Set metres per repeat for each scan (2-3 m for
  typical wall scans), and compare with the 3-4 m storey height.
- **Regular stripes instead of rain stains.** Drive streaks with
  low-frequency noise, strongest below the roof edge, fading within 3-12 m.
- **Lower floors as bright as the top.** Reduce sun and sky towards the
  street by day; at night add warm lamp light from below, otherwise unlit
  walls turn black.
- **Glass is a flat blue.** Reflect a dark skyline in the lower floors and sky
  above it, and tilt each pane by a degree or so. Even reflections look like
  plastic.

### Roofs look wrong

- **Bare flat lids, or one centred box on every roof.** Collect photographs of
  the actual roadside first. In Tokyo: lift tower against one end, louvred
  plant or rows of condensers, a few tanks, masts, low parapets, and a
  louvred crown set in from the glass on towers.
- **Everything on the roof is too tall.** The first version used plausible
  heights (lift tower 3.1-5.4 m, screens up to 7.4 m) and the user rejected it
  as far too tall. Accepted direction: lift tower 2.2-2.9 m, nothing except
  masts 5 m above the roof, and most of it partly hidden by a 1 m parapet.
  Start low. Tall options also stack: a tower on a stepped-back floor with a
  tank on top adds up, so limit the **sum**, not each part.
- **Too many special features.** Billboards on about 5 % of buildings and
  tanks or stepped top floors on a minority look right; more looks like a toy.
- **Floating or overhanging parts.** Fit an oriented rectangle inside the
  footprint and place parts in it. If inset or fit fails on a jagged outline,
  leave that roof plain.
- **Billboard glows from behind.** Give it a plain back, a steel frame and
  legs. Use invented brands, never real ones.

### Costs too much or flickers

- **One mesh per window or roof unit.** Merge per map square (260 m here) and
  carry size, seed and part type in one vertex attribute.
- **Distant facades shimmer.** Fade recess, joints, louvres and lit rooms to
  their mean by pixel footprint (`fwidth`), not by distance alone.
- **Seams of blurry pixels between bays.** Repeating coordinates jump at bay
  edges. Take derivatives from metres and use `textureGrad`.
- **Dotted white lines at opening edges.** The soft edge reaches past the
  opening, so the ray distance turns negative. Clamp the start point inside.
- **Buildings change between visits.** Derive every choice from a seed based
  on the position, never from a running random generator.

## Verification gates

1. Same cameras, before and after, day, dusk and night, placed side by side.
   Look for lone window columns, cut windows and roof silhouettes.
2. Script over **all** footprints: outlines keep their orientation, parts stay
   on the roof, lift towers stay near 1/8 of the building area, total height
   above the roof stays under the limit, vertex count under budget, and the
   same seed gives the same roof.
3. A real run past the buildings with frame-time median and 95th percentile.
   In the source project still frames got 32-54 % slower from the wall shader
   under software rendering, while a run with roofs included got 7 % slower.
   Neither number replaces a test on the target GPU; say so if untested.
4. Show the images to the user early. Proportions that pass every script, such
   as roof heights, were still wrong to the eye.

## Materials and references

- Wall scans: [Poly Haven](https://polyhaven.com) and
  [ambientCG](https://ambientcg.com), both CC0. Search for facade tiles,
  exterior cladding, concrete wall, painted plaster. Record source and licence.
- Footprints with heights: [PLATEAU](https://www.mlit.go.jp/plateau/) for
  Japan, OpenStreetMap elsewhere. Check attribution terms of the dataset.
- Roof references: Wikimedia Commons views from towers next to the road.
  Study them for layout; copying pixels needs a suitable licence.
