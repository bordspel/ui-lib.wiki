### Usage
`def nameOfMyDrawListener(layer, element):`\
Note: the parameters `layer` and `element` are necessary. These can be used to dynamicly identify the `Element` when multiple elements use the same draw function.

### Examples
Creates an `Element` and registers a draw listener to it.
```python
def drawListener(layer, element):
    fill(0)
    rect(element.x, element.y, 100, 100)

element = layer.createElement("my_element", 100, 100)
element.registerDrawListener(drawListener)
```

Creates an `Element` and registers to draw listener to it. Then after 180 frames (3 seconds) it removes the draw listener.
```python
i = 0
def drawListener(layer, element):
    global i
    i += 1
    fill(0)
    rect(element.x, element.y, 100, 100)

    if i > 180:
        element.unregisterDrawListener(drawListener)

element = layer.createElement("my_element", 100, 100)
element.registerDrawListener(drawListener)
```