# Map Rendering
Currently "cells" are rendered, one at a time, with one cell being the stored format of the map. This could be a problem for larger maps, however the renderer only needs to know what character, foreground color, and background color to render at each location. Most World objects will determine this using a combination of Map, Entity, and Item data. Different games will have different rules for this, though, so it must be overridable.

Additionally, no assumptions should be made about how the data is stored. Terrain data will likely be a bitmap, but Entity and Item data may, for example, be stored in spatially partitioned lists. Because the latter would be inefficient to poll on a tile-by-tile basis, before rendering the World should be called telling it the region (x, y, w, h) that will be getting rendered. This will allow, e.g., in the case of spatially partitioned lists, a single rectangle query rather than many cell queries, with the results being stored in a bitmap... and returned in the per-tile queries that follow.

Actually, perhaps there should be a per-tile vs. rectangle rendering option. That way, as in the example above, the World object could simply return the rectangle that needs to be rendered. This would also allow for rendering optimizations without requiring them.
>sounds like per-tile would just be calling getBmp, or whatever it is, with no params, and getting the default `0, 0, self.w, self.h`... right?

It seems a bit wrong to have rendering logic in the World object, though... Perhaps the default Map element could be generic (i.e., make no assumptions about data storage), while prototype-specific sub-classes could be derived, and be more efficient by taking advantage of the data structuring in World. This would couple derived Map elements to World's data structure, but that seems preferable to having render logic in the World object.

# Events
An event system on game objects (e.g., entities, items) will allow bind-and-forget View elements, that automatically update themselves when the game objects change their state, as well as potentially making complex inter-object interactions more easy to manage.

A simple implementation would have game objects explicitly raise events, e.g., a `trigger('eventName')` method. The object itself should expose enough properties that the listener can get all the information it needs. Or perhaps some events will require more information than just a string constant - experimentation will be necessary here. "Listeners" can simply be callbacks, rather than a class or interface, due to Python's flexibility. There are some issues, however.

One is performance. In rogue-likes with tons of items (e.g., Dwarf Fortress, Cataclysm), simply having a ton of items around can degrade performance. Having every object potentially firing a large number of events to a large number of listeners could be a disaster. For that reason, it would be best if "event generators" could be implemented on a case-by-case basis for game objects. This would either be through base classes (if Python supports multiple inheritance), traits (if Python has those), or whatever the Pythonic way of handling such things is. Also, event triggering should be very quick if the object has no listeners.

Another is possible sequence errors. (I can't think of a concrete example, but I've definitely ran into situations where, if a listener responds to an event by altering its state or the listenee's state, wonky behaviour can result.)

Finally, Python's callback implementation needs investigation. In most languages it's not enough to provide a method as a callback (e.g., `this.doTheThing`), because in addition to knowing what method, you also need an object reference. Since Python allows `self.doTheThing`, under the hood it must be storing an object reference. If that object reference can prevent objects from being garbage-collected, careful binding / unbinding will be necessary to prevent memory leaks.

>check out https://www.huyng.com/posts/python-performance-analysis#wheres-the-memory-leak. This whole page is pretty helpful.

# Input
The standard movements keys (numpad and arrows) will be the same in most games, so they should be easily mapped to a function which receives (dx, dy) as parameters.

Thought will need to be given on how to handle differing input contexts. For example, the player moves around using the numpad keys. But if they hit `[;]` to enter "look at / examine" mode, then those keys now map to moving around a target reticule. This might be managed by having different states (sub-states), which have map rendering in common, but the "look at" mode will also have a text element that describes the cell that you're currently looking at.

# Q's / TODO / Jots
* What is the purpose of keys in the dictionary passed to `View.setInputs()`? Also the 'char' / 'ch' thing for each input (in the demos it's 'ch', in the method doc-comment thing it's 'char').
* It might be nice if states could be bound directly to inputs, e.g. `'fn' : 'inventory'`.
* Current Map implementation in dev.MT (https://github.com/v4nz666/RoguePy/commit/bf27d7dfd8017b5f0cf19bfb6dca9f8aee0e9c78) explicitly enforces one Entity per-cell. (It also handles Entity movement in a haphazard, exposed way that would make it easy to accidentally orphan Entities.) Some games may allow multiple entities per cell, and have rules about what is allowed (e.g., one large and one small creature may be allowed, but two large creatures may not). Engine-level code should allow these scenarios with sane defaults, and an obvious app-space location to specify custom handling rules.
* It would be nice if Elements added to container elements (e.g. Frame) could automatically size themselves to fill the "client rectangle" of the containing element, without having to specify explicitly.
* Useless Fun Fact! GitHub appears to pre-load issues for auto-complete when creating a new issue. E.g., start creating an issue; in a separate tab create a new one; return to the in-progress issue; note that the new issue will not show in autocomplete when you type [#].