# LayerManager

The `LayerManager` Class manages all the Layers.
### Initiation
`LayerManager(this)`

### Basic Usage
`Layer#getActiveLayer()`\
Returns the current active `Layer`. Returns `None` if there is no active layer.

`#hasActiveLayer()`\
Returns if there is an active `Layer`.

`Layer#createLayer(name)`\
Creates a `Layer`.

`#removeLayer(layer)`\
Removes a `Layer`.

`#removeLayerByName(name)`\
Removes a `Layer` by name.

`#setActiveLayer(layer)`\
Sets the active `Layer`.

`#setActiveLayerByName(name)`\
Sets the active `Layer` by name.