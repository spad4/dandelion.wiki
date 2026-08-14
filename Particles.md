A particle is a collection of shapes that is displayed to the screen. Fields with defaults can be omitted.

Add new particles in `data/dandelion/particles.json`


# Particle Fields
### `name`
`string | REQUIRED`

The name of the particle. Used in `dandelion.Spawn()`, emitter shapes, and `create_on_death`. Valid names start with a lowercase letter, and must be alphanumeric + _. 

The full validation pattern is: `^[a-zA-Z0-9_.-]+$`

### `shapes`
`[...] | REQUIRED`

A list of shapes to draw when this particle is rendered.

### `duration`
`number or chunk, in seconds | default 1`

Number of seconds the particle should last. If a chunk is provided, the value is computed once when the particle is spawned and never again.

### `group`
`string | default "none"`

The group this particle belongs to. Used for fine control over drawing and clearing particles by `dandelion.DrawExcept(...)`, `dandelion.DrawGroups(...)`, and `dandelion.ClearGroups(...)`.

### `dx`
`number or chunk, in pixels | default 0`

Offsets the particle's x position from where it was spawned. Can be used for continuous motion by providing a chunk. Does not affect the actual position of the particle.

### `dy`
`number or chunk, in pixels | default 0`

Offsets the particle's y position from where it was spawned. Can be used for continuous motion by providing a chunk. Does not affect the actual position of the particle.

### `rotation`
`number or chunk, in radians | default 0`

Rotates the particle's shapes around its center (calculated after `dx, dy`). If `rotate_shapes` is `true`, then the particle's rotation propagrates to each of its shapes.

### `rotate_shapes`
`boolean | default false`

Whether or not the particle's rotation should propagate to each of its shapes. Individual shape rotation is not overwritten; the shapes will add their rotation to the particle's rotation.s

### `create_on_death`
`string | default nil`

A particle or emitter to create when this particle dies. The new object is created at the final position of the particle, after `dx` and `dy` are calculated.

# Shape Fields
## Global
### `type`
`pixel|text|circle|triangle|rectangle|line | REQUIRED`

The type of shape to draw. Affects which fields are available. Every shape has access to the following global fields.

### `dx`
`number or chunk, in pixels | default 0`

Offsets the shapes's x position from the center of the particle. This is a component of the `{x, y}` vector that is rotated when `rotate_shapes` is `true`.

### `dy`
`number or chunk, in pixels | default 0`

Offsets the shapes's y position from the center of the particle. This is a component of the `{x, y}` vector that is rotated when `rotate_shapes` is `true`.

### `color`
`integer or chunk, color constant | default gfx.COLOR_TRUE_WHITE (1)`

Base color for the particle.

### `alpha`
`number or chunk, in range 0-1 | default 1`

Alpha value for the particle.

## `pixel`
The `pixel` shape has no special fields.

## `text`
### `text`
`string or chunk | default '.'`

The text to write. Note that the final value must reflect that would be an acceptable argument for `print()`. `"text": "stuff"` WILL cause an error, because `print(stuff)` would throw an error if `stuff` is not defined. The correct format is `"text": "'stuff'"`. Chunks which return numbers don't need quotes, as numbers can be passed to `print()` just fine.

### `rotation`
`number or chunk, in radians | default 0`

Rotates the shape around its center. If `rotate_shapes` is `true`, then this value is added to the particle's rotation.

### `scale`
`number or chunk | default 1`

Scale of the text to write. Integers work best, as this shape uses `gfx.text_ex` to draw text.

### `align`
`left|center|right | default "left"`

Where to align the text in relation to its spawn position.

### `shadow`
`integer or chunk, gfx color constant | default nil`

Creates a shadow of the text using the provided color. The text's shadow is drawn first, beneath the actual text. The shadow's position is offset one pixel on both the x and y axis, adjusted for text scale. Mutually exclusive with `outline`, because the outline covers the shadow.

### `outline`
`integer or chunk, gfx color constant | default nil`

Outlines the text in the provided color by drawing it once in each cardinal and diagonal direction, 8 times total. Outlines are one pixel thick, adjusted for the text's scale. Mutually exclusive with `shadow`, because the outline covers the shadow.

## `circle`
### `radius`
`number or chunk, in pixels | default 4`

Radius of the circle.

### `outline`
`number or chunk, in pixels | default nil`

If present, the circle becomes hollow. The outline is drawn outwards from the circle's radius. For example, a `"radius": 32` and `"outline": 32` produces a ring with a radius of 64 pixels: the hole is 32 pixels, and the edge is 32 pixels. Negative values draw inwards: `"radius": 32` and `"outline": -16` produces a ring with a radius of 32 pixels, where the hole is 16 pixels and the edge is 16 pixels.

## `triangle`
### `size`
`number or chunk, in pixels | default 1`

The distance from the center of the equilateral triangle to one of its corners.

### `rotation`
`number or chunk, in radians | default 0`

Rotation of the triangle, in radians. A triangle with `"rotation": 0` is pointing up. If `rotate_shapes` is `true`, then this value is added to the particle's rotation.

#### `hollow`
`boolean | default false`
If true, only the outline of the triangle will be drawn.

## `rectangle`
### `width`
`number or chunk, in pixels | default 16`

Width of the rectangle.

### `height`
`number or chunk, in pixels | default 16`

Height of the rectangle.

### `outline`
`number or chunk, in pixels | default nil`

If present, the rectangle will be hollow. The outline is drawn using four `gfx.line` calls. As of 2.0.0, thicker outlines may cause overlap and missing corners.

### `rotation`
`number or chunk, in radians | default 0`

Rotates the rectangle. If `rotate_shapes` is `true`, then this value is added to the particle's rotation.

## `line`
### `length`
`number or chunk, in pixels | default 16`

Length of the line.

### `thickness`
`number or chunk, in pixels | default 1`

Thickness of the line. Line thickness is centered; a line with `"thickness": 16` will extend 8 pixels in each direction from its center.

### `centered`
`boolean | default false`

Moves the pivot of the line from one end to its center. A line with `"centered": true` and `"length": 16` will be drawn 8 pixels in each direction from its spawn position.

### `rotation`
`number or chunk, in radians | default 0`

Rotates the line around its pivot. If `centered` is `false`, then the line rotates around its left end. If `centered` is `true`, the line rotates around its center. If `rotate_shapes` is `true`, then this value is added to the particle's rotation.

