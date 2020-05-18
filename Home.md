Welcome to the sweep-south-technical-test wiki!


## Styling philosophy

> "The Media Object pattern is: image thingy on the left, heading and text on the right." - Chris Coyer

I follow Nicole Sullivan Media Object pattern. This suggests that every UI element can be represented in a card box layout. Primary an image (hero media), context (body copy) and interactive elements(forms) can be shown in a layout that is infinitely recursive and illustration many different roles UI elements play on the canvas.

https://css-tricks.com/media-object-bunch-ways/

Styling components should be done within component isolation in mind. Any CSS overrides `important!` are intentional and actually leverage cascading.