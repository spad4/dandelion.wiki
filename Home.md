## About
Dandelion provides ease of access to two basic components: particles and emitters.

A `particle` is a composition of shapes which wrap or expand on existing `gfx` API functions. All shapes (`px`, `tri`, `rect`, `circ`, `line`, and `text`) are supported. Some provide additional functionality (such as rotatable rectangles, or text shadow). Particles can be animated by providing chunks in place of values. [More on that here.](https://github.com/spad4/dandelion/wiki/Home/#whats-in-a-chunk)

An `emitter` is an invisible, continuous source of particles. Emitters are also composed of shapes (like circle or rectangle): each shape defines an area where a certain particle may spawn. The rate at which each shape creates particles can be controlled, as well as how many are created each time the shape tries to spawn some. Emitters also support chunks, so the shape it spawns particles in can change over time.

This repository acts as a playground for designing particles. [See controls here.](https://github.com/spad4/dandelion/wiki/Playground)

## General Usage
Dandelion uses JSON to read custom particles. The only files that will be read are `data/dandelion/particles.json` and `data/dandelion/emitters.json`. Add to these to implement new particles.

Particles and emitters can be spawned by running `dandelion.Spawn(<particle_name>, x, y)`, where particle name is identical to the one you provide in JSON.

> [!NOTE]
> One of `dandelion.DrawExcept` or `dandelion.DrawGroups` must run each frame for particle to be emitted. Particles are NOT emitted by default! Multiple calls to either of these functions will NOT emit particles more than once per frame- call them as many times as you like.

## API Functions
### `dandelion.Spawn(particle_name: string, x: number, y: number, vars?: table): table`
Use anywhere. Creates a new particle or emitter at the provided `x, y` screen coordinates.
Vars is an optional table which overrides the particle's properties. It can also be used to pass information to the environment used to run chunks.
Returns a reference to the particle/emitter created.

### `dandelion.Kill(reference: table)`
Use anywhere. Immediately removes the passed particle/emitter. References come from `dandelion.Spawn()`.

### `dandelion.DrawExcept(...groups)`
Use in `_draw`. Draws every particle, except ones that belong to any of the passed groups. If no groups are passed, every particle is drawn. What are particle groups?

### `dandelion.DrawGroups(...groups)`
Use in `_draw`. Draws every particle which belongs to any of the passed groups. If no groups are passed, nothing is drawn.

### `dandelion.ClearAll()`
Use anywhere. Removes all particles and emitters.

### `dandelion.ClearEmitters()`
Use anywhere. Removes all emitters.

### `dandelion.ClearParticles()`
Use anywhere. Removes all particles.

### `dandelion.ClearGroups(...groups)`
Use anywhere. Removes all particles which belong to any of the passed groups. If no groups are passed, no particles are removed.

### `dandelion.Particles()`
Returns a table of the names of all available particles.

### `dandelion.Emitters()`
Returns a table of the names of all available emitters.

### `dandelion.Debug(dt: number)`
Placed in `_draw`. Displays the number of emitters, the size of the particle cache, the number of living particles, and an FPS counter with a bar graph.

## What's in a chunk?
Dandelion allows some values to be replaced with chunks (i.e. an expression which must be evaluated). **Fields that allow chunks will be labeled in cheat sheets. Fields that do not allow chunks cannot receive chunks, and will throw an error if one is provided. A chunk must return the same value as the one the field expects.**
Chunks run in the global environment; they only have access to global variables, not local ones. This means that libraries like `math` and `util` are available to use, but variables initialized using the `local` keyword will not be. If you define global variables in `main.lua`, they will be available.

Chunks receive an additional table, `self`, which is a reference to the particle/emitter. This table has several special fields intended for use in chunks:
- `self.born` - `usagi.elapsed` timestamp taken when the object was created
- `self.duration` - how many seconds from `self.born` the object will last
- `self.age` - seconds the object has been alive
- `self.random_1` - a random number in the range [0, 1), generated using `math.random()`
- `self.random_2` - unique random number [0, 1)
- `self.random_3` - unique random number [0, 1)
- `self.random_4` - unique random number [0, 1)

Particles are also provided with a reference to the emitter which created them, `emit`. Any `vars` passed to an emitter via `dandelion.Spawn(name, x, y, vars)` will be available to any particle created by that emitter. Remember that particles do not have to created by an emitter, so always include an alternative when checking an emit field (ex. `emit.age or 1`).

> [!NOTE]
> This DOES mean that you can call functions from ANY object available from the global environment. Putting `usagi.quit()` in one of your chunks will quit the game when that particle is rendered.

