### Initiation
`button = Button(id, x, y, w, h, normalColor, highlightColor)`
* id - ID of the Element.
* x - x coordinate of the Button.
* y - y coordinate of the Button.
* w - The width of the Button.
* h - The height of the Button.
* normalColor - A tuple containing the RGB value. Used when the mouse is NOT hovering over the Button.
* highlightColor - A tuple containing the RGB value. Used when the mouse is hovering over the Button.

### Basic Usage
`setNormalColor(normalColor)`\
Set the normalColor of the Button. This value must be a RGB tuple.

`setHighlightColor(highlightColor)`\
Set the highlightColor of the Button. This value must be a RGB tuple.