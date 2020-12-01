### Usage
`def nameOfMyKeyListener(event):`\
Note: The parameter `event` is necessary. 

### Event
The `event` parameter carries import information about the event which occured.
* `event.type` - Type of the event: `"PRESS"`, `"TYPE"` and `"RELEASE"`.
* `event.key` - The key which got pressed. To detect special keys like `space` or `ctrl` you must use `event.keyCode`.
* `event.keyCode` - The unicode character of which key got pressed.

### Examples
Listen for all keystrokes and prints them. Because we are NOT checking `event.type` the keys will get printed three times.
```python
def keyListener(event):
    print(event.key)

element = layer.createElement("my_element", 0, 0)
element.registerKeyListener(keyListener)
```

Listens for all keystrokes and prints them. This time we are only listening for typed keys.
```python
def keyListener(event):
    if event.type == "TYPE":
        print(event.key)

element = layer.createElement("my_element", 0, 0)
element.registerKeyListener(keyListener)
```

Listens for the `spacebar` keystroke. Also unregisters the key listener to only allow the code to be executed once.
```python
def keyListener(event):
    if event.type == "PRESS" and event.keyCode == 32:
        print("Spacebar got pressed.")
        element.unregisterKeyListener(keyListener)

element = layer.createElement("my_element", 0, 0)
element.registerKeyListener(keyListener)
```