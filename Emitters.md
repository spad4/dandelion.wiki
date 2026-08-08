Emitters can spawn groups of particles over time in a variety of shapes. Emitters can reference one another; an emitter can be used to spawn more emitters. 
The configuration for each emitter shape is placed alongside the `type` field. See [examples](https://github.com/spad4/dandelion/wiki/Emitters/_edit#examples-emittersjson).

Add new emitters in `data/dandelion/emitters.json`

## Cheat Sheets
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
## Examples `emitters.json`
```json
[
    {
        "name": "bubble_burst",
        "particles": [
            {
                "name": "bubble_burst_pixel",
                "count": 8,
                "shape": "circle",
                "radius": 6,
                "outline": true,
                "distribution": "even"
            }
        ]
    },
    {
        "name": "rain_emitter",
        "duration": 10,
        "dy": -125,
        "particles": [
            {
                "name": "raindrop",
                "count": 8,
                "shape": "rectangle",
                "width": 400,
                "height": 40,
                "frequency": 0.25
            }
        ]
    },
    {
        "name": "fire_emitter",
        "duration": 1,
        "particles": [
            {
                "name": "flame",
                "count": 2,
                "shape": "rectangle",
                "width": 8,
                "height": 8,
                "frequency": 0.125
            },
            {
                "name": "small_smoke",
                "count": 2,
                "shape": "rectangle",
                "width": 8,
                "height": 8,
                "frequency": 0.125
            }
        ]
    },
    {
        "name": "portal",
        "duration": 5,
        "particles": [
            {
                "name": "portal_pixel",
                "count": 32,
                "shape": "circle",
                "radius": 16,
                "outline": true,
                "motion": 24,
                "direction": 0.5,
                "frequency": 0.1
            }
        ]
    },
    {
        "name": "dandelion_emitter",
        "duration": 3,
        "particles": [
            {
                "name": "dandelion",
                "count": 4,
                "shape": "rectangle",
                "height": 64,
                "frequency": 0.33
            }
        ]
    }
]
```