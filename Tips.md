* Draggable items must have class ```.draggr-item```
* Everything inside of the draggr-item (except child draggrs) needs to have ```pointer-events: none;``` set
* use padding in lieu of margin within the draggr component. Since margin doesn't send events, you'll poke into/out of droppable state all over the place.
