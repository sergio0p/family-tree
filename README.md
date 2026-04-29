# Orioli–Tavernari Family Tree

Interactive infinite-canvas family tree spanning the Orioli and Tavernari families
from 19th-century Mantova/Modena to the Porto Real colony in Brazil.

Live at https://sergio0p.github.io/family-tree/

## Source

Person records sourced from [FamilySearch](https://www.familysearch.org/);
each PEOPLE entry stores its `fsId`. Historical narrative draws from
Enrico Secchi, *Un sogno: la Merica! I miei 56 anni di Brasile* (Baraldini
Editore, 1998).

## Implementation

Pure browser-side ES modules. Cards are absolutely-positioned HTML overlaying
an SVG that carries elbow paths between parents and children. Library
[`tikz-svg`](https://github.com/sergio0p/tikz-svg) is vendored in `src-v2/`.
