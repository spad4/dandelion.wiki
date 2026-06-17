# Particles
A particle is a single instance of a string, line, circle, or triangle.
The template for particles is as follows:

## Cheat Sheets
### Particle
```json
{
    "name": string, REQUIRED
    "duration": number, in seconds | REQUIRED
    "dx": number or chunk, in pixels | default 0
    "dy": number or chunk, in pixels | default 0
    "color": color or chunk| default 'COLOR_TRUE_WHITE'
    "type": text|triangle|circle|line, REQUIRED
    "config": {
        ...
    }
}
```
### Text Config
```json
{
    "text": string or chunk | default '.'
    "alpha": number or chunk, range 0-1 | default 1
    "shadow": color or chunk | default 'COLOR_TRUE_WHITE'
}
```
### Triangle Config
```json
{
    "size": number or chunk, in pixels | default 1
    "rotation": number or chunk, in radians | default 0
    "outline": boolean | default false
}
```
### Circle Config
```json
{
    "radius": number or chunk, in pixels | default 1,
    "outline": number or chunk, in pixels | default nil
}
```
### Line Config
```json
{
    "length": number or chunk, in pixels | default 16,
    "thickness": number or chunk, in pixels | default 1,
    "rotation": number or chunk, in radians | default 0,
    "centered": boolean | default false
}
```
