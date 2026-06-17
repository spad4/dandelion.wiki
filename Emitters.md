Emitters can spawn groups of particles over time in a variety of shapes. Emitters can reference one another; an emitter can be used to spawn more emitters.

## Cheat Sheets
### Emitter
```json
{
    "name": string | REQUIRED
    "duration": number | REQUIRED,
    "particles": [
       ...
    ]
}
```
### Emitted Particle
```json
{
    "name": string, particle or emitter name | REQUIRED
    "count": number | REQUIRED
    "frequency": number | REQUIRED
    "shape": rectangle|line|circle | REQUIRED
    "config": { | REQUIRED
        ...
    }
    "overrides": {
        ...
    }
}
```
### Circle Config
```json
{
    "radius": number or chunk, in pixels | default 16
    "distribution": random|even | defaultrandom,
    "outline": boolean | default false
    "rotation": number or chunk, in radians | default 0,
    "motion": number | default 0
    "direction": number or chunk, in radians | default 0
}
```
### Rectangle Config
```json
{
    "width": number or chunk, in pixels | default 16
    "height": number or chunk, in pixels | default 16
    "outline": boolean | default false
}
```
### Line Config
```json
{
    "length": number or chunk, in pixels | default 16
    "thickness": number or chunk, in pixels | default 16
    "rotation": number or chunk, in radians | default 0
    "centered": boolean | default false
    "motion": number | default 0
    "direction": number or chunk, in radians | default 0
}
```
## Examples
### `dandelion`
```json
{
    "name": "dandelion",
    "duration": 0.05,
    "particles": [
        {
            "name": "dandelion_seed",
            "count": 3,
            "frequency": 0.05
        },
        {
            "name": "dandelion_stem",
            "count": 1,
            "frequency": 0.05
        }
    ]
}
```
### `fire_flower`
```json
```