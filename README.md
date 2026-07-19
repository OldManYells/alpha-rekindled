# Alpha Rekindled

Alpha Rekindled is my personal SP (i don't forsee atm any MP development) modded
alpha 1.1.2_01 client.

## Changelog

- All baseline changes from [Alpha QoL v1.9.1](https://github.com/Anomalous55/Alpha-QoL#features)

<details>
<summary>Alpha QoL changes</summary>

### Additions

- Added XYZ and F Coordinates, World Seed, and a Day Counter to F3 Menu.
- Added an FPS Limiter slider to the options menu to set max framerate more accurately (Replaces the 'Limit FPS' option).
- Added the Inventory Shift-Clicking tweaks you are familiar with in modern versions.
- Added a secret method you may be familiar with from Beta to prevent farmland from being trampled.
- Added F1 HUD Visibility Toggle.
- Added Screenshots with F2.
- Added a front-facing third person camera angle.
- Added a new video settings submenu to hold the new graphical options.
- Added an FOV Slider.
- Added a GUI Scale Button.
- Added a V-Sync button.
- Added a Fullscreen Toggle.
- Added a "Quit Game" Button to the main menu.
- Added the ability to toggle the appearance of falling snow to a more unobtrusive texture.
- Added the ability to toggle the "Minecraft Alpha 1.1.2_01" Version Overlay.

### Tweaks

- The game will now use your Minecraft Skin, including those of you with Slim Skins.
- You can now use text chat in Singleplayer Worlds.
- You can now swap items of the same kind in the inventory.
- You can no longer accidentally eat food while your health is full.
- Cacti will no longer destroy dropped Cactus items.
- Doubled the durability of all tools and armor.
- Stack sizes of Wooden Doors, Iron Doors, and Signs have been increased to 16.
- Pickaxes, axes, and spades now correctly break their intended blocks.
- Clay is now 10% more common.
- Saddled Pigs will now drop their saddle when killed.
- Double slabs now drop both slabs when broken.
- Pressure Plates, Bookshelves, and Stairs now properly drop themselves when broken.
- Made the UI a little bit snappier (by fixing a bug where player inputs were skipped).
- Music now plays more often (Music is still semi-random with intervals of about 10-15 minutes instead of 20-25 minutes).
- Furnaces will now drop their contents when broken.
- Furnaces will not consume the bucket when lava is used as fuel.
- Throttled Chunk Updates when new chunks are not being rendered to prevent the main thread from overloading
- Replaced the lookup table used to calculate certain values with Java's built-in mathematical functions, as it is now faster for modern CPUs to calculate them than to look them up.

### Bug Fixes

- Fixed the Leaf Decay Bug.
- Fixed a bug where Ore Generation is biased towards the positive coordinates.
- Fixed caves being cut off along Chunk Borders.
- Fixed the placement orientation of stairs, furnaces, chests, and double chests.
- Fixed Mob Spawn Behavior, no longer biased towards the southeast of a chunk.
- Fixed Slime Chunk generation.
- Fixed a bug where multiple item shadows would render while Fancy Graphics are enabled.
- Fixed a bug where pressing a movement key and the Inventory key at the same time would cause you to move until the game is paused.
- Fixed a bug where liquids would be placed when interacting with a block.
- Fixed a bug where instantly breakable blocks would be broken open returning to game from pause menu.
- Fixed a bug where your footsteps all play at once after sneaking.
- Fixed a bug where mob shadows would render in a grid after disabling the 3D Anaglyph Setting.
- Fixed the hitbox of stairs.
- Fixed a session.lock bug on OS's with aggressive CPU Schedulers.
- Fixed a crash when placing a Sign on a Cactus.
- Fixed torch placement when snow and a ledge are present.
- Fixed a rare bug where world NBT Data resets upon rejoining a world.
- Fixed a rare bug that caused infinite chunk generation recursion when creating a new world.
- Removed Herobrine.

</details>

### Rekindled 1.0

- Tweak: Increase max number of supported blocks to 256
- Fix: Prevent player from placing items in furnace output slot
- Added: Usable Quiver (256 arrows)
- Added: Item tooltips
- Fix: Chicken bounding boxes
- Tweak: Reduce fences bounding box + allow more flexible placement
- Tweak: Allow torches to be placed on top of fences
- Tweak: Allow fences to connect to solid blocks
- Tweak: Stair Blocks can now be placed upside down and sideways
- Tweak: Food does not heal instantly. 1 point per 4 ticks (Pork and Break stack size increased to 4)
- Fix: Dark underside rendering on blocks whose bounding box doesn't reach the bottom of the block (e.g. upside-down stairs resting on a solid block)
- Tweak: Slabs can now be placed on either the bottom or top half of a block
- Tweak: Slabs do not merge down but you can still merge two slabs by placing them on top of each other.
- Tweak: Replaced the fixed 1-in-4 chance for a world to permanently generate as snow-covered with a 40 day cycle (20 days snowy, 20 days clear) that applies to every world.
- Fix: Player able to click through to top block door when pressed against it
