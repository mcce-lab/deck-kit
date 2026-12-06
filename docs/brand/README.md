# The icon family

The kit's icon belongs to the MCCE icon family. The family starts from the organization's icon, the plain one, and the MCCE site (<https://mcce.khaledsaeed.tech>) and each project take their own variant. Every member keeps the same frame and changes only its hub and, if it needs one, a corner mark. Seen side by side, they read as one family; at a glance, each one is its own.

## What every member keeps (the frame)

- A 512 × 512 view box with a cream tile (`#fff7e8`): 480 wide, corner radius 70, with an ink outline (`#1a1815`) 18 units wide.
- The four-node cross. The spokes are 16 units wide. The nodes are 70 units square, with corner radius 14 and a 12-unit outline: red `#e63946` at the top, yellow `#ffdc58` on the right, mint `#01ffcc` at the bottom, purple `#c4a1ff` on the left.
- Ink outlines on every shape. No gradients, no shadows, no text.

## What each member changes

| Part | Says | Organization | MCCE site | agentic-thesis-kit | This kit |
|---|---|---|---|---|---|
| Hub | what the project is about | a plain orange square (`#ff9f1c`) | an orange browser window: the website | an orange page with a folded corner: the thesis | an orange 16:9 slide: the deck |
| Corner mark (top right, optional) | what kind of project it is | none | a purple globe: the web | a yellow spark: the agents | a mint play triangle: presenting |

## Files

- `deck-kit-icon.svg`: the source.
- `deck-kit-icon.png`: 1024 px, made from the source.
- `social-preview.png`: 1280 × 640, for the repository's social preview (Settings, General, Social preview). It is `../media/hero.png` on a cream band.

The icon is for the kit's own identity: the README, the repository and the organization. It is not part of a deck. Decks built from this template carry no favicon, so a talk shows nothing of the kit in the room.

To remake the PNGs after changing the source or the hero:

```sh
rsvg-convert -w 1024 docs/brand/deck-kit-icon.svg -o docs/brand/deck-kit-icon.png
magick docs/media/hero.png -resize 1220x -background '#fff7e8' -gravity center -extent 1280x640 docs/brand/social-preview.png
```

`pnpm media` re-renders `hero.png`, which shows the icon beside the eyebrow.
