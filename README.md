# Infinite Zoom System

Zoom from a whole object down to its atoms, in one self-contained WebGL 2 page.

**Play:** https://dstewart3919.github.io/infinite-zoom-system/

## Objects

Butterfly, human eye, leaf, snowflake, microchip and the Mandelbrot set. Past the atom, the first five loop into a new copy of the object. The Mandelbrot set stops at about 10^28x.

## Controls

| Action | Touch or mouse | Keyboard |
| --- | --- | --- |
| Change object | Arrows at the top | Left / Right |
| Zoom | Pinch, scroll or double-tap | Up / Down |
| Automatic zoom | Dive in, Out | Space (dive) |
| Jump to a depth | Slider on the right | |
| Move the light | Light, then drag | |
| Start again | Reset | 0 |

## How it works

- Nothing is a stored image. Fragment shaders calculate each level when it comes into view.
- Structures sit on lattices. The CPU finds the camera's cell in 64-bit numbers and sends the GPU only small offsets, which keeps deep zooms sharp.
- The Mandelbrot set uses perturbation: one BigInt reference orbit, with 32-bit offsets on the GPU.
- Resolution drops while moving, then sharpens over several frames once still.

Sizes are based on real ones, but the structures are simplified drawings.

Everything is in `index.html`. There is no build step; open it in a browser with WebGL 2.
