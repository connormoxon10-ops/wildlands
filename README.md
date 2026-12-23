# Wildlands

An open-world exploration game that runs in the browser, inspired by *Breath of the Wild*. There's no build step: just `index.html` plus a character file in `models/`. Three.js loads from a CDN.

## Features
- **Inventory (I or Tab):** a BotW-style menu with Weapons, Shields, Armor, Materials and Food tabs, a slot grid and a rotating 3D view of the selected item. Eat or drink, equip, unequip and drop items
- **32 detailed items, all built in 3D:** food and potions (apples, mushrooms, meat, honey, health, stamina and swift elixirs), ores, gems and monster parts worth gold, 6 weapons, 4 shields and 5 trinkets (Ring of Vigor, Ring of Fortitude, Amulet of Swiftness, Climber's Gloves, Glider Charm) with real effects
- **Finding things:** about 270 items glint across the island (press E to pick up), 16 treasure chests hold the best gear and gold, and monsters drop loot when defeated
- Realistic trees near you: branching trunks, leafy canopies and pine boughs that sway in the wind, with fluttering leaves and sunlight shining through
- Detailed terrain: textured grass, rock, sand and snow, swaying GPU grass with flowers, realistic water with waves, reflections and shoreline foam (press **G** to change the grass quality)
- **The Paladin:** the hero is a Mixamo Paladin with his sword and shield built into the model, using the Sword and Shield pack for movement and combat
- **Combat:** a 3-hit slash combo, a **jump slash** (attack in mid-air: he leaps and slams down, hitting everything around for triple damage with a shockwave), a kick (R) that knocks monsters back, shield blocking (Q or right-click) with sideways strafing, hit reactions
- **Sneaking (C):** crouch to move quietly. Monsters only notice you at about half the usual distance
- **Zombies:** 16 Parasite zombies shamble around by day and sprint at night. They scream when they spot you and take 4 hits
- **Mutants:** 12 hostile Mixamo mutants roam the island. They roar when they spot you, chase you and swipe. Block a swipe to stagger them. They take 6 sword hits to defeat and respawn later
- Locomotion pack movement for the hero: idle, walk, run, a leaping jump, and sideways strafing while the shield is raised
- A Mixamo character with 30 animations: idle, run, sword run, jump, fall, hard landing, climbing up and down, hanging, gliding, swimming, treading water, two sword slashes, drawing and sheathing the sword, pulling the tower lever, and fainting
- A procedurally generated island with mountains, forests, lakes, beaches and ocean
- Climb any cliff, rock or tower. Glide from high places, swim, and sprint. All of these use a stamina wheel
- A day/night cycle with stars. Blobs get faster at night
- 12 **shrines**, each with a timed trial. Every 4 Light Orbs earns a heart container or a stamina vessel
- 5 **towers**: climb one and activate it to reveal that part of the map
- 80 hidden **Forest Seeds** on boulders, mountain peaks and under trees
- A map with fog of war (press **M**) and fast travel to cleared shrines and towers
- Apples restore hearts. Falls, blobs and drowning hurt you
- Progress saves automatically in your browser

## Controls
| Key | Action |
|---|---|
| WASD / arrows | Move |
| Mouse | Look (click to lock the pointer, or drag) |
| Shift | Sprint / swim faster |
| C | Sneak (crouch) |
| R | Kick |
| Space | Jump · press again in the air to glide · jump while climbing |
| W into a cliff | Climb · X to let go |
| F / click | Swing sword (keep tapping for a 3-hit combo) · in mid-air: jump slash |
| Q / right-click (hold) | Raise shield to block |
| E | Interact · pick up · open chests · altar |
| Esc / P / ☰ | Pause menu: save to 3 slots, load, settings, controls, quit |
| I / Tab | Inventory (Enter use/equip · X drop · Esc close) |
| M | Map |
| G | Grass quality (High / Medium / Off) |
| Scroll | Zoom camera |

## Files
```
index.html        the whole game
models/hero.glb   the Paladin hero and all his animations (about 3.4 MB)
models/mutant.glb the mutant enemy and its animations (about 1.3 MB)
models/zombie.glb the zombie enemy and its animations (about 1.5 MB)
README.md
```

## Put it on GitHub Pages
1. Create a new repository on GitHub, for example `wildlands`.
2. Unzip the project, then drag **everything** (`index.html`, `README.md` and the `models` folder) onto **Add file → Upload files → Commit**. The `models` folder has to stay a folder.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then pick `main` and `/ (root)`, and **Save**.
4. After a minute your game is live at `https://YOUR-USERNAME.github.io/wildlands/`.

To run it locally, start a tiny web server in the folder (`python3 -m http.server`) and open `http://localhost:8000`. If you double-click `index.html` instead, browsers block it from loading the `models` files, so you'll get the simple blocky hero and no mutants.

## Changing the character
`models/hero.glb` was made from Mixamo FBX files: one character plus its animations, with the textures shrunk to 1024 px and the baked-in root motion removed. To use another Mixamo character, download it with the same animations and ask for it to be converted the same way. Animation names the game looks for: `idle run runSword jump fall land climbUp climbDown hang swim tread slash1 slash2 draw sheathe lever die` plus `walk strafeL strafeR` and the combat set `cIdle cWalk cRun cJump cSlash1 cSlash2 cSlash3 cBlock cImpact cDeath`. The mutant uses `idle walk run swipe roar die`; the zombie uses `idle walk run attack alert die`. Each monster's health, speed, damage and count are in `MONSTER_TYPES` in `index.html`.

Shield placement is set by `SHIELD_ARM` and `SHIELD_BACK`.

Sword placement on the hand and back is set by `SWORD_HAND` and `SWORD_BACK` in `index.html`.

## Credits
Character and animations from [Mixamo](https://www.mixamo.com) (Adobe).

## Tweaking
Everything is in `index.html`:
- `mulberry32(1337)` is the world seed. Change the number to get a different island.
- `DAY_LEN` sets the length of a full day in seconds.
- `WORLD` sets the island size. `N` sets the terrain resolution.
- Shrine, tower, seed and blob counts are set in the loops in the STAGE 2 section.

## Bosses: Warrok

Five **Warrok** bosses roam the island. They're huge, have a big health bar, and barely flinch until their poise breaks. Watch for:
- **Swipe and punch combos** that launch you across the field. Blocking still knocks you back and drains stamina.
- **The leap**: from 7–20 m away, Warrok jumps at you and slams the ground with a shockwave. Unblockable at full force, so dodge it.
- **Enrage at half health**: a roar that blasts you away, then he gets faster.

Beaten bosses drop rich loot (elixirs, gems, gold, and a chance at royal gear) and return after 5 minutes.

Defeated monsters **ragdoll**: the killing blow throws the body, which tumbles and settles on the terrain. Kicks (R) send them flying. There are more monsters too (22 Mutants, 30 Zombies), they respawn after 35 s, and they keep finding their way back near you.

## Saving & dying

- **Autosave** runs every 2 minutes, and after activating a tower, finishing a shrine or beating a boss. It only saves when you're safe: on the ground, out of combat, with no menus open. A small "⟳ Autosaved" note appears when it does.
- **If you fall**, you return to your **newest save** (autosave or one of your three slots) with full hearts. Anything since that save is lost, so save before a boss fight.
- **Esc → Load game** lists the autosave plus your 3 slots.

## Shrines

Every shrine is a carved-stone platform with a rune-covered pillar, rune obelisks and a floating crystal; its runes glow orange until you clear it, then blue. Each one has a glowing **lift** on its base. Step onto it and it carries you down into a sealed puzzle dungeon:

1. **Entry hall** with the lift.
2. **Puzzle rooms** (two in shrines 1–4, three in shrines 5–12). The door at the end of each one opens when you solve it. Every shrine has its own mix of:
   - **Weight of Stone:** push stone blocks onto the glowing plates. If a block gets stuck, strike the orange crystal by the entrance to reset them.
   - **Crystal Lights:** strike crystals with your sword. Each hit also flips its neighbours. Turn them all blue.
   - **Drifting Stones:** jump across moving platforms over a chasm.
   - **Swift Descent:** step on the balcony plate, then glide across the chasm before the door shuts.
   - **Trial of Strength:** the door seals behind you and enemies rise from the floor (zombies, Mutants, and a Warrok in the last shrine). Defeat them all.
   - **Whirling Blades:** low spinning blade arms sweep the hall. Jump them; a hit knocks you back.
   - **Rising Pillars:** ride the rising and sinking pillars up to a high ledge and strike the switch.
   - **Echoing Crystals:** crystals light up in a sequence of tones. Strike them back in the same order; hit the eye stone to hear it again.
3. **Reward room** with a treasure chest (gear, elixirs or gems, plus gold) and the **altar**: press E to receive the Light Orb.
4. Ride the lift behind the altar back to the surface. You can also leave anytime from the entry lift.

Shrines 7–12 are harder: two blocks, five crystals, longer sequences, faster blades and platforms, and a shorter timer.

## Hearthmoor village

A farming village sits on open ground near the start; it's the little house icon on your map. Monsters won't come in.
- **Mira** works her fields: digging, watering, pulling weeds, planting and picking apples. Walk up and press **E** to talk. She turns to face you, and the first time you meet she gives you a few apples. In conversation, press **E** (or click) to continue and **1–4** to choose an answer.
- **The Goddess Statue** stands in the square. Shrines give you Light Orbs; offer **4 Light Orbs** at the statue for a **Heart Container** (+1 heart) or a **Stamina Vessel** (+25 stamina). Orbs no longer turn into upgrades automatically.

## Day and night

A full day lasts about 15 minutes: around **12 minutes of daylight** (6:00–18:00) and **3 minutes of night**. The clock speeds up through dusk and slows again at dawn. Zombies are faster at night.

### More villagers
- **Elder Tobin** (bald, white beard) knows the island's history and the shrines.
- **Vesper**, the pale horned wanderer, trades in rumours: hidden seeds, treasure, Warroks.
- **Arissa**, the hooded scout, knows how to survive the wilds: sneaking, climbing, gliding, towers.
- They stroll between stops around the square, stop to look around, and turn to face you when you come close. Press **E** to talk.

### Training yard
- **Sir Rowan** and **Sir Garrick** spar in the fenced ring by the village. They circle each other and take turns attacking; blocks ring out with a clang and a burst of sparks, and sometimes a blow lands and staggers the defender. They carry the Paladin's own sword and shield.
- Walk up and they stop to talk. Ask them for combat advice, or who's winning.

## Armor

Armor goes on your **head**, **body** and **legs**, and you can see it on your character. Each piece is shaped to the Paladin's body and moves with him.

| Set | Head | Body | Legs | Where to find it |
|---|---|---|---|---|
| Leather | Leather Cap (1) | Leather Jerkin (2) | Leather Boots (1) | chests near the start |
| Iron | Iron Helm (3) | Iron Cuirass (4) | Iron Greaves (3) | chests further out |
| Royal | Royal Helm (5) | Royal Plate (6) | Royal Greaves (5) | shrine chests, Warrok bosses |

Each armor point cuts incoming damage (a full royal set takes about half). Your total is shown at the top of the inventory. Equip pieces from **I → Armor**; trinkets (rings, gloves, amulet, feather) still use their own 3 slots.

## Developer mode

Press **`** (backquote) or **F2**, or go to **Esc → Settings → Developer mode**.
- **Cheats:** infinite health, infinite stamina, one-hit kills, freeze the time of day.
- **Give:** any item (with an amount), every item at once, +4 Light Orbs, +500 gold, a full heal, +1 heart, +1 stamina vessel.
- **Summon:** Mutants, Zombies, Warrok bosses or Blobs in front of you (1, 3 or 5 at a time), and **kill everything nearby**.
- **World:** time-of-day slider, teleport to the village or any shrine or tower, reveal all shrines on the map.

A **DEV** badge shows while any cheat is on. Cheats reset when you reload.

## Paraglider

Jump, then press **Space** again in mid-air to open it.
- **The wing:** a ram-air canopy with airfoil cells, 32 suspension lines and risers down to your hands. It unfurls when you open it and collapses when you let go.
- **Flying it:** it keeps its momentum and builds speed gradually. It turns at a limited rate, **banks into turns** (and sinks faster in steep ones), and you swing beneath it. **Pull back (S) to brake.**
- **Sound:** the rush of wind rises with your speed.

## The bigger island & Mount Ember

The island is now **four times the area** (3.2 km across), with 20 shrines, 9 towers, 24 treasure chests and over 7,000 trees.

**Mount Ember**, the volcano in the south-east, is a land of ash plains, lava pools and a smoking crater lake, with falling ash and a red haze.
- **The mountain:** ridged and gullied slopes with stepped lava-flow cliffs, and three smaller side cones with craters of their own.
- **The Ember Trail:** a gravel path lined with edging stones, boulders and cairns. It starts at the foot of the volcano facing Hearthmoor, spirals up the mountain and passes under two natural stone arches, ending at a lookout on the crater rim.
- **Formations:** clusters of hexagonal **basalt columns** (climb and hop across them), towering twisted **rock spires** on the ash plains, glossy **obsidian** crystal clusters by the lava pools, and **steam vents** puffing on the slopes.
- **Heat:** without protection you **catch fire** and lose half a heart every couple of seconds. The HUD tells you whether you're protected.
  - **The slopes and plains:** any **Flamebreaker** piece protects you.
  - **The cone and around lava:** you need the **full Flamebreaker set**.
  - **A Fireproof Elixir** protects you everywhere for 3 minutes.
  - **Lava** always burns you and throws you out.
- **Where to get gear:** **Vesper** in Hearthmoor sells it. Talk to Vesper and choose **Browse wares**:

| Item | Price |
|---|---|
| Flamebreaker Helm (armor 2) | 150 gold |
| Flamebreaker Armor (armor 3) | 260 gold |
| Flamebreaker Boots (armor 2) | 150 gold |
| Fireproof Elixir | 60 gold |

  Vesper also sells elixirs and meat, and buys your materials (gems, ore, horns, claws) for their listed value.
- **Magma Maws** (Maw J Laygo) roam only the volcano. They're big, take a beating, and **roar into a fire burst** that knocks you back and sets you alight. Back off when one rears up.
- **Each Maw has a 45% chance to drop unique gear** (favouring pieces you don't have yet), found nowhere else:

| Item | Type | Stats |
|---|---|---|
| Magmaforged Helm (horned) | head armor | armor 4, heat-resistant |
| Magmaforged Plate | body armor | armor 6, heat-resistant |
| Magmaforged Greaves | leg armor | armor 4, heat-resistant |
| Magma Cleaver | weapon | attack 28, **sets foes on fire** |
| Ember Fang | weapon | attack 23, stuns and sets foes on fire |
| Obsidian Aegis | shield | guard 22 |

  Burning foes take 1 damage a second for 4 seconds and glow orange; Maws are immune. Magmaforged armor counts as heat gear, so wearing the full set protects you even at the crater.

**Every monster has twice the health it used to.**

*Saves from the old, smaller island can't be loaded on the new one (the shrines and chests are in different places), but your inventory carries over.*

## The Molten Depths (final dungeon)
Mount Ember's crater is now a sheer **shaft**. Jump in from the rim and you **skydive** down: belly-down, steering with WASD. Near the bottom you plunge into **the Molten Depths**, a lava dungeon. Bring heat protection: the heat down here is always scorching, so you need the full Flamebreaker set, a Fireproof Elixir, or the Bloodmoon Mantle.

The rooms, in order:
1. **The Descent:** a landing cavern with lava pools.
2. **Bridges of Fire:** zig-zag bridges over a lava lake, with fire jets on a cycle.
3. **Trial of Strength:** two Magma Maws.
4. **The Eruption:** survive about 30 s of telegraphed geysers while a Maw hunts you.
5. **Rising Pillars:** the pillars rise over lava here.
6. **Trial of Strength:** two Maws and two Mutants.
7. **Throne of Lusth:** the final boss.

Falling into lava costs a heart, sets you alight, and returns you to the room's checkpoint.

**Lusth, the Vampire Lord** stands four times your height and fights with real capoeira:
- **Kicks:** armada and meia-lua spinning kicks, a quick martelo, a bênção push kick that sends you flying, and a spinning chapa back kick.
- **Rasteira sweep:** low and unblockable. Jump over it.
- **Movement:** he crosses the arena with an aú cartwheel and dodges your attacks often.
- **Phase 2** (60% health): he gets faster and his sweeps send out fire rings. Jump those too.
- **Phase 3** (30% health): he gets faster still, geysers chase you, and he summons two Magma Maws.

Beat him to win:
- **Eclipse Blade:** 42 attack, sets foes on fire, and every hit heals ¼ heart.
- **Bloodmoon Mantle:** 10 defense and complete heat immunity on its own.
- **+2 heart containers, +1 stamina vessel and 1000 gold.**

Dev mode can teleport you to the crater rim.

## Great swords, bows & rolling
Your inventory starts with an **Iron Claymore**, a **Traveler's Bow** and **20 arrows**.

- **Great swords** (Weapons tab): Iron Claymore, Knight's Greatsword and Emberbrand.
  - They're two-handed, so equipping one stows your shield.
  - The combo is slower but hits harder: two heavy slashes, then a spinning finisher that hits everything around you.
  - They reach about a third farther than a normal sword, knock foes back hard, and let you block with the blade.
- **Bows** (the new Bows tab): Traveler's Bow, Knight's Bow, Royal Bow, and the Ember Bow, whose arrows set foes on fire.
  - **T** readies or puts away your bow. When it's put away, it hangs on your back.
  - Hold **Q / right mouse** to aim: the camera moves over your shoulder and shows a crosshair. Press **F / click** to shoot.
  - A drawn shot flies faster and hits harder. Arrows arc and drop with distance, and stick in walls and trees.
  - **F / click** without aiming fires a quick shot at the nearest foe in front of you.
  - Arrows work on monsters, blobs, dungeon foes and Lusth (he can still dodge them).
- **Arrows:** Vesper sells 10 for 30 gold. Mutants and zombies drop some, and chests hold more.
- **Where to find the gear:**
  - Vesper sells the Knight's Bow, the Iron Claymore and the Knight's Greatsword.
  - Warroks can drop the Knight's Greatsword and the Royal Bow.
  - Magma Maws can drop the Emberbrand and the Ember Bow.
- **Roll:** double-tap **W**. It's a quick forward roll that costs stamina, and you can't be hit while rolling: attacks, fire rings and geysers all miss.
