# Voxel Sandbox (WebGL2)

**▶ Play in your browser:**

1. **Built by Claude Opus 5.5:** https://davepae.github.io/voxel-game-webgl2/
2. **Built by Qwen4-35B-A3B:** https://davepae.github.io/voxel-game-webgl2/models/qwen4-35b-a3b-balanced/ ([source](https://github.com/davepae/voxel-game-webgl2/blob/main/models/qwen4-35b-a3b-balanced/index.html))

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

## Original prompt

This game was built with Claude Code from the prompt below, which is reproduced word for word.

```text
Build a playable, Minecraft-inspired 3D voxel game as ONE self-contained `index.html` using vanilla HTML, CSS, JavaScript and raw WebGL2.

## Hard constraints
- No external libraries, CDNs, fonts, images or network requests (no Three.js, Babylon.js, gl-matrix, etc.). Write all WebGL2 setup, GLSL shaders, mat4/vec3 math, PRNG and noise yourself.
- Must run by opening the file directly (file://) in current Chrome, Firefox and Safari.
- Output the complete file: no placeholders, `// TODO`, "..." or "rest unchanged". If length becomes a problem, simplify a feature rather than truncate. A smaller game that fully works beats a bigger one that is cut off.

## Priority tiers (if you must trade off, keep earlier tiers solid)
1. Rendering, terrain, movement, collision, break/place.
2. HUD, hotbar, target highlight, save/load, error handling.
3. Survival systems, crafting, day/night, mob.

## 1. World & rendering
- World: fixed 8×8 chunks of 16×16 columns, 64 blocks tall. Bedrock floor; invisible walls at world edges.
- Deterministic terrain from a numeric seed (default fixed; override via `?seed=` URL param) using your own seeded PRNG and 2D value or simplex noise. At least 2 biomes (e.g., plains and desert/beach), water at sea level, and trees.
- Blocks: grass, dirt, stone, sand, wood, leaves, water, planks, bedrock.
- Textures: generate a 16×16-pixel-per-tile texture atlas procedurally on a 2D canvas at startup; upload with NEAREST filtering.
- Shaders: perspective projection, yaw/pitch view matrix, and model transforms from your own mat4 functions (multiply, perspective, translate, scale). Fragment shader: directional sun + ambient light, per-face shade factors, and distance fog that matches the sky color. Sun direction and brightness follow the time of day.
- Meshing: one VBO/IBO per chunk. Emit only faces that border air or transparent blocks, including across chunk borders. On a block change, rebuild that chunk plus any neighbor chunk the block touches.
- Transparency: leaves use alpha-test (`discard`) in the opaque pass; water renders in a second blended pass with depth writes off.

## 2. Player & controls
- A "Click to play" overlay requests pointer lock. Losing pointer lock (Esc) opens a pause menu with Resume, Save, Load, Export, Import, Mode toggle and a controls list.
- WASD move, Space jump, mouse look with pitch clamped to ±89°.
- Physics: fixed 60 Hz timestep with an accumulator; clamp frame delta so tab-switching can't cause tunneling. Player AABB 0.6×1.8×0.6, eye height 1.62. Resolve collisions one axis at a time (X, Y, Z). Spawn on the surface at world center.
- HUD: center crosshair; 9-slot hotbar showing block swatches (and counts in Survival); health and hunger bars in Survival.
- F3 (call preventDefault) toggles a debug overlay: FPS, XYZ, chunk, biome, targeted block and face, seed, mode, time of day.

## 3. Interaction & gameplay
- Raycast with Amanatides & Woo grid traversal from screen center, reach 6 blocks, returning the hit block and face normal. Draw a slightly enlarged wireframe outline (GL_LINES) around the target. Water is not targetable.
- Left click: break the block (never bedrock). Right click: place the selected block on the hit face; reject it if it would overlap the player AABB; placing into water replaces the water. Disable the context menu.
- Hotbar: keys 1–9 and mouse wheel.
- Mode toggle: G key and a pause-menu button.
- Creative: unlimited blocks, no damage, double-tap Space toggles flight (Space up, Shift down).
- Survival:
  - Breaking adds the block to the inventory; placing uses one up; empty slots can't place.
  - Health 20, hunger 20. Hunger drains slowly; at 0 hunger, health drains. Fall damage above 3 blocks. On death, respawn at spawn and clear the inventory.
  - Food: leaves sometimes drop an apple; press F with the apple selected to eat it and restore hunger.
  - Crafting: C opens a recipe list panel (not a grid): 1 wood → 4 planks; 2 planks → 4 sticks; 3 planks + 2 sticks → pickaxe. Gray out recipes you can't afford. Stone can only be mined while holding a pickaxe.
  - Day/night cycle (about 10 minutes per full day) driving sky, fog and sun light.
  - One mob: a box creature that spawns at night, walks toward the player using the same AABB collision, deals damage on contact, and dies after 3 hits.

## 4. Save/load & resilience
- Save only changed blocks as a diff from generated terrain, plus seed, player position and orientation, mode, health, hunger, inventory, time of day, and a `version` field.
- Save/Load use localStorage; Export downloads a .json file; Import uses a file input. Validate data on load and show an on-screen message on failure.
- Check that `getContext('webgl2')` succeeds, and check shader compile and program link status, showing the info logs. Wrap init and each frame in try/catch; on error, stop the loop and show a readable on-screen error panel. Handle `webglcontextlost`.

## Output format
1. An architecture plan under 150 words covering shaders and matrix math, meshing and raycasting, and physics and collision.
2. The complete `index.html` in a single code block.
3. A brief controls list and a note on anything you simplified.

## Self-check before finishing
Confirm that: the file opens with no console errors; the player can't fall through or walk through terrain; chunk borders have no missing or extra faces; placing a block inside yourself is rejected; and save → reload page → load restores edits, inventory and position.
```
