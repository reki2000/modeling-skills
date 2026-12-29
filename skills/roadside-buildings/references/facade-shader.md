# Facade shader: the parts that matter

GLSL excerpts for a flat wall. They assume `p` (metres from the lower left of
the wall), `span` (wall width and height), `cell` (size of one bay and storey),
a per-building `seed`, and linear colours. Adapt names to your engine.

## Data per wall

One `vec3` per vertex is enough: run width, wall height, and
`seed + 10 * part`. Part 0 is a wall with windows; the rest are roof parts.
Decode it in the vertex shader. UV runs 0-1 over the whole run, so
`p = uv * span`.

For instanced boxes take the size from the instance matrix and the seed from
its translation.

## Window layout from wall width

`bay` is the preferred bay size, `per` the bays in a group, `pier` the blank
strip between groups. `punched` marks apartments and hotels.

```glsl
side = min(side, span.x * .07);
float bare = punched && span.x < 4.4 ? 0. : 1.;     // too narrow: no windows
if (span.x < 9.) pier = min(pier, .35);
vec2 inner = span - vec2(2. * side, crown);
float groups = max(1., floor(inner.x / (per * bay.x + pier) + .5));
if (groups < 1.5)                                   // never one lone column
  per = max(punched ? 2. : 1., floor((inner.x - pier) / bay.x + .5));
float group = inner.x / groups;
vec2 cell = vec2((group - pier) / per,
                 inner.y / max(1., floor(inner.y / bay.y + .5)));
```

Typical bay and storey sizes in metres: curtain wall 2.95 x 3.87 in sixes,
apartment 4.4 x 3.12 in twos, ribbon office 4.8 x 3.61 in threes, hotel
2.84 x 3.18 in twos. Vary by about 7 % either way per building.

## Recess

`hole` is the opening (left, bottom, right, top) in metres inside the cell and
`front` the pixel in the cell. `ray` is the eye ray in wall space: along the
wall, up, and into it.

```glsl
vec2 enter = clamp(front, hole.xy, hole.zw);        // avoids negative distances
vec2 sides = mix(enter - hole.xy, hole.zw - enter, step(vec2(0.), ray.xy))
           / max(abs(ray.xy), vec2(.0001));
float hit  = min(min(sides.x, sides.y), recess / ray.z);
float deep = hit * ray.z;
vec2 spot  = clamp(enter + ray.xy * hit, hole.xy + .002, hole.zw - .002);
// hit == sides.x: jamb,  hit == sides.y: sill or lintel,  otherwise the glass
```

Shadow: follow the sun back out of the opening and test whether it leaves
through the hole.

```glsl
vec2 leave = spot + sun.xy * deep / max(sun.z, .02);
float shade = step(.001, sun.z) * within(leave, hole, vec2(.02 + deep * .05) + aa);
```

- Shade jambs and sills with their own normals. Between ribbon windows draw
  dark posts, not masonry.
- Darken corners: `1. - .55 * deep / recess * exp(-edge / (.25 * recess + .06))`.
- Balconies: draw the front (slab, smoked glass or bars, chosen by seed) on the
  wall plane, and let it shade the lower metre of the doors.
- Continue the same ray from the glass into a box 2-5 m deep for the room.
- Fade the recess out between about 110 and 240 m, and earlier when a pixel
  covers more than about 0.5 m.

## Scanned walls under any paint

Prepare each scan in linear light: divide by its mean colour, then store
`sqrt(clamp(ratio / 2.5))`. In the shader:

```glsl
vec3 scan = textureGrad(walls, vec3(skin, layer), dFdx(skin), dFdy(skin)).rgb;
vec3 wall = paint(seed) * scan * scan * 2.5;
```

- Use a texture array: repeat wrapping and mipmaps work per layer without the
  bleeding of an atlas.
- Load it as plain data, not sRGB. Show a flat stand-in (value 161 of 255 is a
  ratio of 1) until it arrives.
- Choose layers by building type: tile and brick for apartments, concrete for
  offices, cladding for hotels.

## Grime and light

- Streaks: noise stretched vertically, times `exp(-below_roof / (3. + 9. * n))`.
- Sun and sky fall off towards the street; at night add a warm term such as
  `exp(-height / 13.)` for lamps.
- Glass: tilt the normal per pane by about +/-0.017 sideways and +/-0.025
  vertically, then reflect a skyline whose roof heights come from noise by
  bearing.
- Rain: lower the direct sun and darken the wall a little; do not only add gloss.
