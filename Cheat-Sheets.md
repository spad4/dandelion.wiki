## Particle
```json
{
    "name": string, REQUIRED
    "duration": number or chunk, in seconds | default 1
    "group": string | default "none"
    "dx": number or chunk, in pixels | default 0
    "dy": number or chunk, in pixels | default 0
    "rotation": number or chunk, in radians | default 0
    "rotate_shapes": boolean | default false
    "create_on_death": string | default nil
    "shapes": [
         ...
    ]
}
```
### Shapes
#### Global Properties
These are available to every shape, regardless of type.
```json
{
    "type": pixel|text|circle|triangle|rectangle|line | REQUIRED
    "dx": number or chunk, in pixels | default 0
    "dy": number or chunk, in pixels | default 0
    "color": integer or chunk, gfx color constant | default gfx.COLOR_TRUE_WHITE
    "alpha": number or chunk, in range 0-1 | default 1
}
```

### `pixel`
```json
{
    "type": "pixel"
}
```

### `text`
```json
{
    "type": "text"
    "text": string or chunk | default '.'
    "shadow": number or chunk, gfx color constant | default nil
    "outline": integer or chunk, color constant | default nil
    "rotation": number or chunk, in radians | default 0
    "scale": number or chunk | default 1
    "align": left|center|right | default "left"
}
```
### `circle`
```json
{
    "type": "circle"
    "radius": number or chunk, in pixels | default 1
    "outline": number or chunk, in pixels | default nil
}
```
### `triangle`
```json
{
    "type": "circle"
    "size": number or chunk, in pixels | default 1
    "rotation": number or chunk, in radians | default 0
    "hollow": boolean | default false
}
```
### `line`
```json
{
    "type": "line"
    "length": number or chunk, in pixels | default 16
    "thickness": number or chunk, in pixels | default 1
    "rotation": number or chunk, in radians | default 0
    "centered": boolean | default false
}
```
### `rectangle`
```json
{
    "type": "rectangle"
    "width": number or chunk, in pixels | default 16
    "height": number or chunk, in pixels | default 16
    "outline": number or chunk, in pixels | default nil
    "rotation": number or chunk, in radians | default 0
}
```

### Emitter
```json
{
    "name": string | REQUIRED
    "duration": number or chunk, in seconds | default 0
    "dx": number or chunk, in pixels | default 0
    "dy": number or chunk, in pixels | default 0
    "particles": [
       ...
    ]
}
```
### Emitted Particle (one object in `particles` array)
```json
{
    "name": string, particle or emitter name | REQUIRED
    "count": number | default 1
    "frequency": number, in seconds | default 1
    "shape": rectangle|line|circle | REQUIRED
    "delay": number, in seconds | default 0
    "overrides": {
        ...
    }
}
```
### `circle`
```json
{
    "shape": "circle"
    "radius": number or chunk, in pixels | default 16
    "distribution": random|even | default random
    "outline": boolean | default false
    "rotation": number or chunk, in radians | default 0
    "motion": number | default 0
    "direction": number or chunk, in radians | default 0
}
```
### `rectangle`
```json
{
    "shape": "rectangle"
    "width": number or chunk, in pixels | default 16
    "height": number or chunk, in pixels | default 16
    "outline": boolean | default false
}
```
### `line`
```json
{
    "shape": "line"
    "length": number or chunk, in pixels | default 16
    "thickness": number or chunk, in pixels | default 16
    "distribution": random|even | default random
    "rotation": number or chunk, in radians | default 0
    "centered": boolean | default false
    "motion": number | default 0
    "direction": number or chunk, in radians | default 0
}
```