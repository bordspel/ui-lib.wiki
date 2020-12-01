### Usage
`def nameOfMyMouseListener(event):`\
Note: The parameter `event` is mandatory.

### Event
* `event.type` - The type of the event: `"PRESS"`, `"CLICK"`, `"RELEASE"`, `"DRAG"`, `"WHEEL"`, `"MOVE"`, `"ENTER"`, `"EXIT"`
* `event.button` - The button of the event: `"RIGHT"`, `"LEFT"`, `"CENTER"`. This will be empty when not applicable.
* `event.x` - The x coordinate of the mouse relative to the window.
* `event.y` - The y coordinate of the mouse relative to the window.

### Examples
Listens for clicks and prints the x and y coordinate of the mouse.
```python
def mouseListener(event):
    if event.type == "CLICK":
        print(event.x, event.y)

element = layer.createElement("my_element", 0, 0)
element.registerMouseListener(mouseListener)

```

Listens for when the mouse exits or enters the screen.
```python
def mouseListener(event):
    if event.type == "EXIT":
        print("EXIT")
    if event.type == "ENTER":
        print("ENTER")

element = layer.createElement("my_element", 0, 0)
element.registerMouseListener(mouseListener)
```

Listens for clicks in a specific x and y area. Unregisters the listener when a click occurs to only allow the code to be executed once.
```python
def mouseListener(event):
    if event.type == "CLICK":
        if event.x > 300 and event.y > 300:
            print("BUTTON PRESSED")
            element.unregisterMouseListener(mouseListener)

element = layer.createElement("my_element", 0, 0)
element.registerMouseListener(mouseListener)
```