# Map Rendering
Currently "cells" are rendered, with one cell being the stored format of the map. This could be a problem for larger maps, however the renderer only needs to know what character, foreground color, and background color to render at each location. The World object will determine this using a combination of Map, Entity, and Item data. Different games will have different rules for this, so it must be overridable.

Additionally, no assumptions should be made about how the data is stored. Terrain data will likely be a bitmap, but Entity and Item data may, for example, be stored in spatially partitioned lists. Because the latter would be inefficient to poll on a tile-by-tile basis, before rendering the World should be called telling it the region (x, y, w, h) that will be getting rendered. This will allow, e.g., in the case of spatially partitioned lists, a single rectangle query rather than many cell queries-

Whoops, gotta run.