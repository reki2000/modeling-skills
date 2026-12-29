# Rooftops: parts, sizes, frequencies

Values accepted after a review that found the first version far too tall.
Heights are above the roof surface, which itself lies about 1 m below the
parapet on buildings under 45 m. Random choices come from the building seed.

| Part | Where | Height | How often |
| --- | --- | --- | --- |
| Parapet, 0.32 m thick | Around the roof, under 45 m tall | 1 m | All, unless the inset fails |
| Lift and stair tower | Against one end; area near 1/8 of the roof, at least one lift (about 2.2 x 2.4 m) | 2.2 m; 2.9 m on some buildings over 24 m; 1.3 m on a stepped-back floor | Over 13 m tall or over 90 m2 |
| Louvred plant screen | Clear of the edges, offices and glass fronts with over 130 m2 | 1.5-1.9 m | Those types |
| Condenser rows | One or two rows, 1.35 m per unit | 1.3 m | Other buildings |
| Water tank | On the lift tower, 1.8 m square on a 0.25 m base | 1.1 m | 30 % of apartments, 12 % of others |
| Mast | On the lift tower | 1.5-3 m | 30 % |
| Stepped-back top floor | 14-42 m tall, set in 1.2-1.6 m, with windows | 3 m | 12 %, not glass fronts |
| Billboard on steel frame | Along a long side, 12-42 m tall | Board up to 3.4 m, from 1.2 m up | 10 % of those that qualify, about 5 % overall |
| Roof railing | Inside the parapet | Rises 0.75 m above it | 55 % of apartments, 25 % of others |
| Louvred crown | Towers over 60 m, set in 1.3 m | 2.2-3.5 m plus a 0.8 m rail | About two thirds; the rest get a smaller screen |

## Why these parts

- Photographs from towers beside Tokyo's Route 3 show lift towers at one end,
  flush with the wall, screened plant on mid-rise offices, and louvred crowns
  set in from the facade on towers.
- Japanese practice leaves rooftop structures of up to 1/8 of the building
  area out of the building height
  ([Gifu Prefecture guideline](https://www.pref.gifu.lg.jp/uploaded/attachment/510420.pdf)),
  which is why real lift towers are small. Check local rules elsewhere.

## Geometry notes

- Oriented rectangle: align to the longest edge, start from the bounding size,
  shrink by 12 % steps until points along all four sides lie inside.
- Parapet: offset each edge inwards and join at the corners. Reject the result
  if a corner is too sharp or an edge changes direction, and use a plain lid.
- Lower the roof surface by the parapet height, add the coping ring and the
  inner faces. The outer wall and its windows stay as they were.
- Concave footprints need real triangulation for the lid; a fan spills over.
- Remove older decorative lips and centred boxes, or they poke through.
- Cost in the source project: 4,270 buildings with roofs came to about 375,000
  vertices in 313 meshes, built in about 0.2 s.

## Tuning after feedback

"Too tall" is about the sum seen above the parapet. Lower the lift tower first,
then remove stacked parts, then reduce how often features appear. If it still
feels busy, move parts away from the side that faces the road.
