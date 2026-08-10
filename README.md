# Alpha Rekindled

<p align="center">
  <img src="images/logo.png" alt="Minecraft Rekindled">
</p>

Alpha Rekindled is my personal SP (i don't forsee atm any MP release\*) modded
alpha 1.1.2_01 client.

## Installation

Use either the jar by creating a new a1.1.2_01 on Multimc/PrismLauncher and "Add to Minecraft" the jar. Or
use the import option and use the instance zip in the release page of this repo

## Features

Feature list from Alpha Rekindled and its bundled Alpha QoL baseline.

### Gameplay & Items

- **Fix:** Improved mob wandering, pursuit, jumping, and melee reach.
- **Feat:** Golden tools gain special harvesting("Silk Touch"): hoes extract seeds when tiling soil, shovels find flint when digging gravel, pickaxes preserve the mined block, and axes fell the entire tree trunk.
- **Feat:** Quiver stores up to 512 arrows. Recipe: 8 leather surrounding 1 arrow.
- **Tweak:** Food heals gradually, cannot be eaten at full health, and stack up to 4.
- **Tweak:** Wooden doors, iron doors, and signs stack up to 16.
- **Tweak:** Tools and armor have double durability and correct harvesting strengths.
- **Tweak:** Furnaces drop their contents and return buckets used as lava fuel.
- **Tweak:** Saddled pigs drop their saddle when killed.
- **Tweak:** Cacti no longer destroy dropped cactus items.
- **Feat:** Farmland above fences cannot be trampled (backported from beta -- may change to requiring leather boots instead).
- **Fix:** Chicken and stair collision/bounding boxes are corrected.

### Inventory & Controls

- **Feat:** Modern Shift-click transfers for inventories, chests, crafting, and furnaces.
- **Feat:** Hold Shift+left-click and sweep across slots for rapid transfers or armor equipping.
- **Feat:** Press `1`–`9` over an item to move or swap it with that hotbar slot.
- **Feat:** Middle-click the player inventory or a chest to sort.
- **Feat:** Right-click hotbar armor to equip or swap it; Shift-click inventory armor to equip it.
- **Tweak:** Closing a crafting screen returns leftover ingredients to the inventory.
- **Fix:** The 2×2 crafting grid can no longer be used as persistent storage.
- **Tweak:** Items of the same type can be swapped normally.
- **Fix:** Furnace output slots reject manually placed items.
- **Feat:** Item tooltips show names, durability, damage, and quiver capacity.
- **Feat:** Shift+right-click a sign with an empty hand to edit it.
- **Fix:** Middle-clicking a targeted block (pick block) now also swaps it into your current hotbar slot when you have it in your inventory.
- **Feat:** `Q` drops one item from the hovered inventory/container slot, matching the held-item behavior; `Ctrl+Q` drops the whole stack, either hovered or held.

### Building & World

- **Tweak:** Increased world height to 256 (no changes to worldgen).
- **Tweak:** Fences improved placement/rendering allowing, side placement, solid-block connections, and torch support.
- **Tweak:** Stairs support all directions and upside-down placement.
- **Fix:** Stair drops themselves and not cobblestone.
- **Fix:** Dropped stair items in the world no longer render at double the size of other dropped blocks.
- **Tweak:** Slabs support top/bottom placement and are still mergeable; double slabs drop both halves.
- **Fix:** Pressure plates, bookshelves, furnaces, chests, and double chests also place (orietation) or drop correctly.
- **Fix:** Doors no longer allow clicks through their upper half.
- **Fix:** Torch placement works correctly around snow and ledges.
- **Fix:** Block interaction no longer accidentally places liquids.
- **Fix:** Leaf decay works correctly.
- **Feat:** Dropped items fall through leaves to the ground.
- **Feat:** Fences, stairs, and bottom slabs accumulate a decorative snow cap during snowy weather (and the ground beneath them, when a real snow block can't fit); melts/vanishes with no drops, just like regular snow.
- **Fix:** Top/double slabs and tree-leaf tops can now hold a real snow block, like other full blocks.
- **Tweak:** Snow follows a 40-day cycle: 20 snowy days, then 20 clear days.
- **Tweak:** Clay is 10% more common.
- **Fix:** Ore distribution, cave seams, slime chunks, and mob spawning are no longer directionally biased (no more positive (x,z) quadrant bias).
- **Fix:** Placing signs on cacti no longer crashes the game.
- **Fix:** Source water block becomes flowing when removed from a pool deeper then 1 block [MC-916](https://bugs.mojang.com/browse/MC/issues/MC-916).
- **Fix:** Removed Herobrine.

### Interface & HUD

- **Feat:** Optional HUD coordinates and expanded F3 data: position, facing, seed, and day.
- **Feat:** `F3+G` toggles chunk borders and `F3+B` toggles entity hitboxes with look-direction lines, matching modern Minecraft's debug overlays.
- **Feat:** FOV, GUI scale, V-Sync, fullscreen, FPS limit, snow style, and version-overlay settings.
- **Feat:** Optional "3D Items" video setting extrudes dropped item entities into a thin 3D block instead of a flat billboard sprite, matching how items already look when held.
- **Feat:** `F1` toggles the HUD; `F2` takes screenshots.
- **Feat:** Added a front-facing third-person camera through `F5` cycling.
- **Tweak:** Singleplayer text chat is available.
- **Tweak:** Modern and slim player skins are supported.
- **Feat:** Main menu adds Quit and animated custom mod branding.
- **Tweak:** Removed the play demo button.
- **Fix:** Correct mob models appear inside spawners.
- **Fix:** Corrected stair inventory rendering, overlapping inventory blocks while dragging.
- **Fix:** Blocks underside proper lighting, and item/mob shadows.
- **Tweak:** Music plays more often.
- **Fix:** Delayed footsteps (accumulated when crouching or going down stairs) no longer play all at once.
- **Fix:** The death screen's score displays correctly instead of showing a broken color code.
- **Feat:** The player inventory screen shows the score at the top, with correct white/yellow text instead of a faded double-drawn overlay.
- **Feat:** Killing a mob awards score points: 5 for zombies, skeletons, creepers, and spiders, 1 for cows, pigs, sheep, and chickens, and 1/2/4 for small/medium/large slimes.

### Technical

- **Tweak:** Expanded the block-ID limit to 256.
- **Fix:** Removed area-dependent stuttering (the "void" bug).
- **Tweak:** Throttled background chunk updates.
- **Fix:** Improved UI input responsiveness and fixed stuck movement keys.
- **Fix:** Prevented world-data resets, session-lock failures, and recursive chunk-generation crashes.
- **Fix:** Fresh spawn generation no longer recursively drains large lighting queues and overflows the Java stack.
- **Fix:** Instantly broken blocks no longer trigger after leaving the pause menu.
- **Tweak:** Replaced legacy math lookup tables with faster native calculations.
- **Tweak:** Inventory, chest, armor, and sign actions retain Alpha's multiplayer synchronization.

## Changelog

### Rekindled 1.2.1

- Fix: Autosaving no longer causes a lag spike every 2 seconds. Saving used to force an immediate disk sync on every autosave and on every chunk evicted from the cache while walking around; it's now only forced when the world is actually being closed (quitting, switching worlds, or the dedicated server shutting down).
- Fix: Dying far from spawn and respawning no longer causes a major freeze. Most of that stall came from the same forced-disk-sync behavior above, hitting all at once as the chunk cache jumps to the world spawn point.
- Fix: Creating a fresh world could freeze and then crash out to an error screen. A chunk that failed to save or load because of a transient disk hiccup — now retries or falls back to a safe placeholder instead of ending the session.
- Fix: A lighting-update code path had a misplaced brace that could skip queuing and draining pending light updates under certain conditions.
- Tweak: Rekindled branding spacing

### Rekindled 1.2

- Tweak: Increased world height to 256 (no changes to worldgen)
- Fix: The death screen's score showed a literal `&e` instead of coloring the number yellow.
- Added: A centered `Score: X` display at the top of the screen while the player inventory is open (not shown for chests, the crafting table, or the furnace). Score points based on b1.7.3 mob killing points.
- Tweak: Updated the in-game version string to `Alpha Rekindled v1.2`.
- Fix: Middle-clicking a targeted block (pick block) only worked if it was already in your hotbar; it now swaps the block in from your main inventory too.
- Added: Optional "3D Items" video setting extrudes dropped item entities into a thin 3D block (front, back, and 16 edge segments sampling the icon's own pixel colors) instead of a flat sprite, reusing the same technique already used for held items.
- Fix: Improved light system to handle edge cases related with top slabs, upside-down stairs and any adjancentt full block to prevent weird dark faces
- Added: `F3+G` toggles chunk borders with subchunk highlights. `F3+B` toggles entity hitboxes.
- Fix: Slab items in the inventory and hotbar randomly displayed as a top or bottom slab instead of always showing the bottom-slab look, since the icon reused whatever bounding-box orientation the shared slab block last had from rendering top/bottom slabs in the world.
- Fix: Dropped stair items in the world rendered at roughly double the size of other dropped blocks; they're now excluded from the scale-up rule meant for thin/non-cube blocks like torches.
- Improved: Expanded `Q` and `Ctrl+Q` to work on hover and on held. Backported from modern.
- Feat: Fences, stairs, and bottom slabs can accumulate a decorative snow cap on their exposed top surfaces during snowy weather.
- Fix: Top/double slabs(internally they were not considered full blocks) and the tops of tree leaves can now hold a real snow-layer block on top, like any other full block. Leaves snow accumulation was based on graphics types.
- Fix: Source water block becomes flowing when removed from a pool deeper then 1 block [MC-916](https://bugs.mojang.com/browse/MC/issues/MC-916).

### Rekindled 1.1.1

- Fix: The `REKINDLED` wordmark receives its animated lava texture on first launch instead of initially appearing flat red.
- Fix: Fresh world creation no longer crashes when initial spawn lighting exceeds the queue backpressure threshold.
- Fix: Dying far from the world spawn no longer relocates the spawn or preloads empty placeholder chunks, preventing apparent terrain resets and mismatched chunks after respawning.
- Fix: New worlds, loaded worlds, and respawns center the chunk provider before terrain preload, preventing invisible spawn chunks outside the initial cache window.
- Fix: Structurally incomplete world metadata now falls back to `level.dat_old`; existing world directories refuse to generate a replacement seed when neither metadata file is valid.
- Fix: Chunk saves are written and synced through per-chunk temporary files, retain the previous valid save, recover from valid temporary or backup copies, and refuse to regenerate over unreadable chunk data.
- Tweak: New worlds begin in Spring while existing worlds retain their current seasonal phase.
- Tweak: F3 now toggles the debug overlay persistently and shows the current `Season: Spring` or `Season: Winter`.
- Tweak: Updated the in-game version string to `Alpha Rekindled v1.1.1`.

### Rekindled 1.1

- Feat: Silk Touch (Hoes drop seeds when tilling, shovels drop flint when digging gravel, pickaxe drops the block, axe cuts all tree logs -- uses only 1 durability making it a viable option for tree farming/use of gold)
- Tweak: Try to return items from crafting grids back to player inventory instead of dropping them on the floor when closed.
- Feat: Item Entities now fall through leaf blocks
- Fix: Proper mob model not rendering inside mobspawner
- Fix: Items cannot be stored in the 2x2 player grid
- Fix: Natural passive-mob meandering with explicit walk/look/rest tasks, modern collision-box-aware hostile melee reach, stuck-route recovery, independent pursuit movement and player-facing, partial-block-aware waypoints, validated jumps, and fence avoidance
- Tweak: Changed in-game version string to `Alpha Rekindled v1.1`
- Feat: Added optional `Pos: X, Y, Z` HUD overlay, togglable in settings
- Tweak: Remove of the unused tutorial/demo main-menu button
- Fix: Inventory blocks overlapping when dragging items
- Fix: Inventory rendering of stair blocks in inventory
- Fix: Removed Alpha's area-dependent "stuttering zone" bug by preventing distant generation and lighting lookups from colliding with active chunks in the fixed-size singleplayer chunk cache.
- Feat: Press `1`–`9` while hovering an item in an inventory or container to move or swap it with the corresponding hotbar slot, with restricted-slot rules preserved.
- Feat: Right-click with an armor item selected in the hotbar to equip or swap it; Shift+left-click armor in the player inventory to equip it when its armor slot is empty.
- Feat: Middle-click the player main inventory or an open chest to sort only the clicked inventory using equipment tier, item category, internal ID, and metadata order. Compatible partial stacks merge; hotbar, armor, crafting, and processing slots are excluded.
- Feat: Added mod Branding to title screen
- Feat: Hold Shift and left mouse while sweeping across inventory slots to perform one normal Shift-click per newly hovered item, enabling for example, rapid chest transfers and armor equipping.
- Feat: Shift+right-click a sign with an empty hand to edit.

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

---

### Baseline changes from [Alpha QoL v1.9.1](https://github.com/Anomalous55/Alpha-QoL#features)

<details>
<summary>Alpha QoL Features</summary>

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

## Disclaimer

Minecraft Rekindled is a standalone mod and not in any way, shape or form affiliated with Mojang
or the Minecraft brand.

<br><br><br>

---

\* Development is still done in a way to try and ensure MP is mostly respect i may at some point take the time to properly test to see if it's releaseable.
