# Globe Asteroid Portfolio

A mobile-first React portfolio concept with a glowing 3D globe, orbiting technology belt, exploded navigation state, and automatic reassembly.

## Stack
- React
- React Three Fiber
- Three.js
- GSAP
- Framer Motion
- Tailwind CSS
- Vite

## Run
```bash
npm install
npm run dev
```

Open the local Vite URL shown in the terminal.

## Interaction
- The globe slowly rotates while idle.
- Tap/click the globe or **Explore globe** to scatter the belt.
- The exploded state exposes the portfolio navigation.
- After ~8 seconds the belt begins reassembling and returns to idle at ~10 seconds.
- Layout is mobile-first and expands for tablet/desktop.

## Performance notes
The scene uses a capped device pixel ratio, lightweight procedural geometry, a modest star/particle count, no continuous post-processing, and no expensive physics engine. This keeps the animation budget suitable for 60 FPS on modern devices.
