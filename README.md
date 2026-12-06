# Voxel Sandbox (WebGL2)

**▶ Play in your browser: https://davepae.github.io/voxel-game-webgl2/**

A small Minecraft-inspired voxel game in a single self-contained `index.html`. It uses vanilla HTML, CSS, JavaScript and raw WebGL2. There are no libraries, CDNs, images or network requests. Shaders, matrix math, noise, the PRNG and the texture atlas are all written from scratch.

- 128×128×64 world (8×8 chunks of 16×16 columns) with seeded terrain: plains, desert, beaches, lakes and trees
- Procedural 16×16 pixel texture atlas, a day/night cycle, fog, and transparent water
- Creative mode (flying, unlimited blocks) and Survival mode (health, hunger, fall damage, inventory, crafting, a night-time mob)
- Save/Load to localStorage, plus Export/Import as a `.json` file. Saves store only the blocks that differ from the generated terrain.

## Running

Open `index.html` in a current desktop browser; no server is needed. Add `?seed=123` to the URL for a different world. Click the start screen to capture the mouse.

## Controls

| Key | Action |
|---|---|
| WASD | Move |
| Space | Jump / swim up |
| Mouse | Look |
| Left click | Break block / attack mob |
| Right click | Place block |
| 1–9, mouse wheel | Select hotbar slot |
| G | Toggle Creative / Survival |
| Space ×2 | Toggle flying (Creative) |
| Shift | Fly down |
| C | Crafting panel (Survival) |
| F | Eat selected apple |
| T | Skip ahead 3 hours |
| F3 | Debug overlay |
| Esc | Pause menu (Resume, Save, Load, Export, Import, Mode) |

Recipes: 1 wood → 4 planks, 2 planks → 4 sticks, 3 planks + 2 sticks → pickaxe. Stone can only be mined with the pickaxe selected. Leaves sometimes drop apples.

## Simplifications

- Water is static and doesn't flow.
- Breaking is instant, and the pickaxe has no durability.
- Leaves drop an apple 20% of the time and nothing otherwise.
- The mob has no pathfinding. It walks toward you and sidesteps when blocked, and it leaves at sunrise.
- Lighting is per face (directional sun plus ambient), with no smooth lighting or ambient occlusion.

## Browser support

Tested only in Chromium (headless, via Playwright). It's written for current Chrome, Firefox and Safari, but Firefox and Safari have not been tested.
