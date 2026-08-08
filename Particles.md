A particle is a collection of shapes that is displayed to the screen.
Add new particles in `data/dandelion/particles.json`

## Cheat Sheets
### Particle
```json
{
    "name": string, REQUIRED
    "duration": number or chunk, in seconds | default 1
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
    "dx": number or chunk, in pixels | default 0
    "dy": number or chunk, in pixels | default 0
    "color": number or chunk, gfx color constant | default gfx.COLOR_TRUE_WHITE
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
    "rotation": number or chunk, in radians | default 0
    "scale": number or chunk | default 1
    "align": "left|center|right" | default "left"
}
```
### Circle Config
```json
{
    "radius": number or chunk, in pixels | default 1
    "outline": number or chunk, in pixels | default nil
}
```
### Triangle Config
```json
{
    "size": number or chunk, in pixels | default 1
    "rotation": number or chunk, in radians | default 0
    "hollow": boolean | default false
}
```
```
### Line Config
```json
{
    "length": number or chunk, in pixels | default 16
    "thickness": number or chunk, in pixels | default 1
    "rotation": number or chunk, in radians | default 0
    "centered": boolean | default false
}
```
### Rectangle Config
```json
{
    "width": number or chunk, in pixels | default 16
    "height": number or chunk, in pixels | default 16
    "outline": number or chunk, in pixels | default nil
    "rotation": number or chunk, in radians | default 0
}