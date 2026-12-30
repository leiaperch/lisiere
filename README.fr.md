<p align="center"><a href="https://leiaperch.github.io/lisiere/"><img src="docs/images/forest.jpg" alt="Soleil bas entre les arbres, à la lisière de la forêt" width="100%"></a></p>

<h1 align="center">Lisière</h1>

<p align="center">Une balade dans les forêts du Sud-Ouest, du coucher du soleil au lever de la lune.<br>
<a href="https://leiaperch.github.io/lisiere/">Démo en ligne</a> · <a href="https://www.altaxia.fr/projets/lisiere/">Page du projet</a> · <a href="README.md">Read in English</a></p>

Faire défiler la page fait marcher, à hauteur d'yeux, de 19 h 40 à la nuit. On part de rangs de vigne, on entre dans la forêt de pins, puis le sentier se sépare et on choisit où finit la soirée.

Aucune image et aucun modèle 3D ne sont chargés. Le relief, les arbres, l'herbe, le ciel et l'eau sont calculés dans le navigateur.

| | |
|---|---|
| ![Rangs de vigne au soleil couchant](docs/images/vines.jpg) | ![La fourche du sentier, au crépuscule rose](docs/images/fork.jpg) |

## Les deux chemins

| Chemin | Ce qu'on traverse | Où il finit |
|---|---|---|
| Vers la côte | La dune, l'océan, puis les prés salés du bassin | Une cabane tchanquée, au milieu de l'eau |
| Dans les terres | Une craste franchie sur un caillebotis, le marais, l'étang et le delta | Une maison landaise sous les chênes, la lampe allumée |

Les paysages sont ceux des Landes et du bassin d'Arcachon : pins gemmés avec leur pot de résine, palombière, esteys et pignots.

## En chemin

- Les oiseaux s'envolent quand on approche, et les aigrettes décollent du marais
- Les pissenlits perdent leurs aigrettes sous le curseur
- Les lucioles tournent autour de la lanterne à la nuit
- Un clic sur l'étang fait un ricochet

## Fonctionnement

- [`light.ts`](src/world/light.ts) décrit la lumière de chaque moment de la soirée. La scène et la page passent de l'une à l'autre en continu : soleil, ciel, brouillard, étalonnage, et jusqu'à la couleur de l'interface.
- [`forest.ts`](src/world/forest.ts) place des milliers d'arbres selon des règles, à partir d'une graine fixe. La forêt est la même à chaque visite et tient en deux appels de dessin.
- [`grass.ts`](src/world/grass.ts) dessine des dizaines de milliers de brins, agités par le vent dans le shader et éclairés à contre-jour.
- [`terrain.ts`](src/world/terrain.ts) donne la même hauteur au sol, aux plantes et à la caméra, donc rien ne flotte.
- [`sound.ts`](src/sound.ts) synthétise le vent, les oiseaux, les grillons, la chouette et l'eau. Une boucle de musique enregistrée joue par-dessous, chargée seulement si on active le son.

## Lancer le projet

```bash
npm install
npm run dev
```

La balade s'ouvre sur http://localhost:5194. Il faut WebGL 2.

Fait avec three.js, GLSL, TypeScript, GSAP, Web Audio et Vite.

## Droits

Conçu et codé par Altaxia. Ce dépôt n'a pas de licence libre. Le code peut être lu et la démo lancée ; pour réutiliser quelque chose, musique comprise, merci de demander.
