<p align="center"><a href="https://leiaperch.github.io/lisiere/"><img src="docs/images/forest.jpg" alt="Low sun between the trees at the edge of the forest" width="100%"></a></p>

<h1 align="center">Lisière</h1>

<p align="center">A walk through the forests of south-west France, from sunset to moonrise.<br>
<a href="https://leiaperch.github.io/lisiere/">Live demo</a> · <a href="https://www.altaxia.fr/projets/lisiere/">Project page</a> · <a href="README.fr.md">Lire en français</a></p>

Scrolling makes you walk, at eye level, from 7:40 pm to nightfall. You leave from rows of vines, enter the pine forest, then the path splits in two and you choose where the evening ends.

No picture and no 3D model is loaded. The terrain, the trees, the grass, the sky and the water are all computed in the browser. The interface is in French.

| | |
|---|---|
| ![Rows of vines under the setting sun](docs/images/vines.jpg) | ![The fork in the path, in pink dusk](docs/images/fork.jpg) |

## The two paths

| Path | What you cross | Where it ends |
|---|---|---|
| Towards the coast | The dune, the ocean, then the salt meadows of the bay | A cabin on stilts, in the middle of the water |
| Inland | A drainage ditch crossed on a boardwalk, the marsh, the pond and the river delta | A traditional house under the oaks, with its lamp lit |

The landscapes are those of the Landes and the Arcachon bay: tapped pines with their resin pots, a pigeon hide, tidal creeks and oyster stakes.

## Along the way

- Birds take off when you come close, and egrets rise from the marsh
- Dandelions lose their seeds under the cursor
- Fireflies circle the lantern after dark
- A click on the pond makes a stone skip

## How it works

- [`light.ts`](src/world/light.ts) describes the light at each moment of the evening. The scene and the page blend from one to the next: sun, sky, fog, colour grading and even the colour of the interface.
- [`forest.ts`](src/world/forest.ts) places thousands of trees by rules, from a fixed seed. The forest is the same on every visit and takes two draw calls.
- [`grass.ts`](src/world/grass.ts) draws tens of thousands of blades, moved by the wind in the shader and lit from behind by the sun.
- [`terrain.ts`](src/world/terrain.ts) gives the same height to the ground, the plants and the camera, so nothing floats.
- [`sound.ts`](src/sound.ts) synthesises the wind, birds, crickets, owl and water. A recorded music loop plays underneath, and is only loaded if you turn the sound on.

## Run it

```bash
npm install
npm run dev
```

The walk opens on http://localhost:5194. It needs WebGL 2.

Built with three.js, GLSL, TypeScript, GSAP, Web Audio and Vite.

## Rights

Designed and coded by Altaxia. This repository has no open source licence. You are welcome to read the code and run the demo; please ask before reusing it, music included.
