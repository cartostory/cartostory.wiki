# Goal
* When we scroll the text, the map scrolls accordingly. [(MVP goal)](https://github.com/cartostory/cartostory/wiki/Prototype-a.k.a.-MVP)
* When we scroll the map, the text scrolls accordingly. When we get lost, the text fades and warns us we lost our path :).
* When we hover over the text, the map scrolls accordingly. When we click hovered text, the map stays where it was, it goes to the previous state otherwise (and so does the text?).
* When we hover over the map, the text scrolls accordingly. When we click hovered map feature, the text stays where it was, it goes to the previous state otherwise (and so does the map?).

# Binding the text to the map
## Assumptions
* Only polygons, lines and markers are clickable/hoverable in the map. All these might overlap as well.
* All the text is scrollable/hoverable, the *keywords* might be nested.

Goal: We write a story. While writing, we highlight the text, set the map zoom and bounding box and *magically* bind the two parts together.

## Implementation

### Binding the story to the map
We highlight the text, set the map, click *magic* button and the current map state is saved with ID that's given to the highlighted text as well.

### Binding the map to the story
Is this way even useful/necessary?

### Pitfalls
* What happens if there are nested parts of story that are bound to the map?
* What if the story is too short to be scrollable? How does all the map panning happens?