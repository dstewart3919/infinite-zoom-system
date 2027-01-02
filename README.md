# Infinite Zoom System

Zoom from a whole object down to its atoms, in one self-contained WebGL 2 page.

**Play:** https://dstewart3919.github.io/infinite-zoom-system/

## Objects

Butterfly, human eye, leaf, snowflake, microchip, machine panel and the Mandelbrot set. Past the atom, the first six loop into a new copy of the object. The Mandelbrot set stops at about 10^28x.

## Controls

| Action | Touch or mouse | Keyboard |
| --- | --- | --- |
| Change object | Arrows at the top | Left / Right |
| Zoom | Pinch, scroll or double-tap | Up / Down |
| Automatic zoom | Dive in, Out | Space (dive) |
| Jump to a depth | Slider on the right | |
| Compare with a baked texture | Compare, then drag the divider | |
| Move the light | Light, then drag | |
| Start again | Reset | 0 |

## How it works

- Nothing is a stored image. Fragment shaders calculate each level when it comes into view.
- Structures sit on lattices. The CPU finds the camera's cell in 64-bit numbers and sends the GPU only small offsets, which keeps deep zooms sharp.
- The Mandelbrot set uses perturbation: one BigInt reference orbit, with 32-bit offsets on the GPU.
- Resolution drops while moving. Detail levels and surface slopes are always worked out from the full screen size, and the sharp frame is blended in over several frames, so detail does not shift or snap when you stop.
- Compare bakes the object once at its starting size, then swaps in a version with twice the detail close up. That is the usual approach, and it shows the blur the live side avoids.

Sizes are based on real ones, but the structures are simplified drawings.

Everything is in `index.html`. There is no build step; open it in a browser with WebGL 2.
