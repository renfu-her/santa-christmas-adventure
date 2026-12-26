# Santa's Christmas Adventure

[繁體中文說明](README.zh-TW.md)

A 16:9 side-scrolling pixel game: Santa Claus runs, jumps, climbs and
crawls through five randomly generated Christmas scenes, fighting
Christmas objects turned into enemies and a different boss in every
scene, built with the
[pixelcore](https://github.com/xikhar/pixelcore) skill.

Play in the browser: https://renfu-her.github.io/santa-christmas-adventure/

Current version: **v0.1.0** (2026-12-26)

Companion games, each in its own cross-linked repo:
[Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks),
[Taiwan Night Market FPS](https://github.com/renfu-her/taiwan-night-market-fps),
[Taipei 101 Pixel City](https://github.com/renfu-her/taipei-101-pixel-city),
and [Zombie Side-Scroller Adventure](https://github.com/renfu-her/zombie-side-scroller).

## Demo screenshots

![Main menu](screenshots/demo-menu.jpg)

![Gameplay](screenshots/demo-gameplay.jpg)

Browser screenshots of the hosted game: main menu, then level 1 gameplay.

## How it plays

- Santa runs, jumps, climbs ladders and ropes, crouch-crawls through low
  passages, and stomps enemies on the head, Mario-style.
- **5 hearts.** Getting hit knocks Santa back with brief invincibility;
  falling into a pit costs 1 heart and puts him back on a platform.
- **Healing**: cookies (+1♥) and milk (+1♥) appear randomly in every
  scene, always one before the boss, and enemies can drop them.
  Full-health pickups give score instead.
- **One-way floating platforms**: pass under them, jump up through them,
  land on top, and press crouch + jump to drop back through.
- **Random terrain every run**: platforms, ladders, pits, gift boxes,
  weapons, healing items and enemy positions are generated randomly each
  game, always guaranteed passable. Boss arenas also vary per run.
- Muted backgrounds: each scene uses 2–3 low-saturation tones so Santa,
  the enemies, weapons and HUD stay clear.
- Defeated enemies burst into snowflakes and star sparkles — nothing
  gory, no corpses left behind.

## Enemies: Christmas things turned bad (they all attack)

- **Snowman** — walks slowly, throws snowballs
- **Gingerbread man** — fast, charges straight at Santa
- **Stocking monster** — hops around and pounces
- **Gift-box monster** — hops, then self-destruct pounces (snowflakes only)
- **Bell monster** — floats, fires sound-wave bolts
- **Candy-cane monster** — stands on platforms, fires candy shots
- **Christmas-tree monster** — tanky and slow, drops pine cones

## Weapons (random drops)

- Starting weapon: a **candy-cane stick** that never breaks (unlimited
  melee).
- Advanced weapons drop randomly from enemies, gift boxes and scene
  spots, go into a backpack you can switch through, and **every one has
  a cap**: snowball 30, bell shockwave 18, star wand 20, gift bomb 8,
  hot-cocoa sprayer 40, firework rocket 10. When one runs out you
  automatically switch back to the candy-cane stick.
- **Auto attack is on by default** and can be turned off in the menu or
  pause screen. Auto attacks the nearest enemy in range; it never moves
  or jumps for you. Off means manual attack.

## Five scenes, five bosses

1. **Snow Village** — Giant Snowman King (big snowballs, rolling charge, summons mini snowmen)
2. **Gingerbread Forest** — Gingerbread Giant (cookie shards, ground slam, charge)
3. **Christmas Market** — Christmas Tree Demon (ornament bombs, root slam, light-string shockwave)
4. **Toy Factory** — Nutcracker King (jaw-slam shockwave, summons toy soldiers, spin dash)
5. **North Pole Gift Warehouse** — Krampus, the Dark Christmas Demon (coal barrage, chain sweep, low-health enrage)

Each scene has its own background music (original Christmas-bell
chiptune themes; boss fights speed up). **Background music and
character sounds are separate toggles**, both on by default, in the main
and pause menus.

Beating the final boss pops **Congratulations!** from the centre of the
screen, then **Winner** and the staff credits, with your score, the
number of gifts delivered, and play-again / main-menu buttons.

## Controls

| Action | Keys |
| --- | --- |
| Move | A / D or ← / → |
| Jump | W or ↑ |
| Roll (was crouch) | S or ↓ |
| Climb ladder / rope | W / S next to a ladder |
| Attack (manual) | F |
| Switch weapon | Q |
| Pause | Space / Esc |

The game fills about 80% of the browser width at 16:9, centred, and
scales down on phones with touch buttons.

## How to run

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

Or play the hosted version:
https://renfu-her.github.io/santa-christmas-adventure/

## Changelog

- **2026-12-26 (no version change)**: phones are landscape-only.
  On touch devices in portrait (height > width, width ≤ 900px) a
  full-screen prompt 「📱 請將手機橫放，橫向玩起來比較舒服」
  covers the game and play freezes (loop paused, music stopped,
  keys cleared, start blocked); rotating back to landscape dismisses
  it and resumes exactly where things were (playing resumes, menus
  and panels stay as they were). Desktop windows are unaffected.
  Three new screenshots from the real game were added under
  `screenshots/` (start of level 1, the fail panel, and the final
  gift scene) for the release post.
- **2026-12-26 (no version change)**: mobile UI pass. The nine touch
  buttons are now 58px round buttons (52px on very narrow screens,
  54px in landscape) in fixed grid groups that cannot overflow or
  crowd each other: in portrait they sit in their own area below the
  game; in short landscape screens they float semi-transparent at the
  bottom corners while the stage scales by available height, keeping
  16:9 with no page scroll. The HUD wraps on narrow screens (hearts/
  level/score/gifts on one line, weapons as small tags on the next).
  Menus and panels (main, pause, fail, level clear, Winner) become
  full-screen overlays on phones with scrollable content and ≥48px
  buttons. The viewport locks zoom, the canvas and touch area use
  touch-action:none, and play-time swipes, double-taps and long
  presses no longer scroll, zoom or open menus; touch handling uses
  press counting with pointer capture so combined buttons (roll/down,
  climb/jump) do not cancel each other and keys never stick, including
  after switching apps. Desktop keyboard play and game logic are
  unchanged. Verified from source measurements and layout math at
  390px/360px widths; the audit's own portrait/landscape screenshots
  were still to be eyeballed when this entry was written.
- **2026-12-26 (no version change)**: Mario-style death, more
  enemies, style toggle removed. When Santa's hearts reach zero the
  game freezes for about half a second (enemies, boss, bullets and
  music stop, input locks), Santa pops straight up in his jump pose,
  then falls through the platforms and off the bottom of the screen
  while a short descending WebAudio jingle plays (gated by the
  character-sound toggle); a "💔 送禮物失敗了" panel then shows the
  run's score and gifts with buttons to retry the level at full
  health or return to the main menu — no more instant auto-restart.
  Pit falls with hearts left still return Santa to a platform; a pit
  fall at one heart goes to the fail panel. Enemy counts rise by
  roughly half and spread along the whole route (measured: level 1
  24–27 vs about 17 before, level 5 35–39), mixed across all seven
  types, still avoiding the spawn safe zone, ladder centres and
  crawl-tunnel mouths, with the pre-boss heal and passability
  guarantee intact (20/20 seeds). The Pixar-style toggle is removed
  from the main and pause menus: the game is always in the 2D
  Pixar style now.
- **2026-12-26 (no version change)**: climbing is now a true back
  view. The side-angled climb image is replaced by two straight
  back-view frames (hat back, white hair down the back, no side
  angle) that alternate every 13px of vertical travel — left hand/
  left foot, then right hand/right foot — and hold when still. The
  frames are never flipped or rotated, stay centred on the ladder,
  and no weapon is drawn while climbing (both hands on the ladder).
  Verified by recomputing the keying on the embedded frames and a
  composite at real draw size; a live on-ladder capture was not
  obtainable with the probe tools.
- **2026-12-26 (no version change)**: Santa's run cycle redone with
  four distinct key poses. The 8-frame sheet mostly alternated two
  poses, so running looked like two angles flipping; it is replaced
  by four separately drawn frames — stride landing, passing pose,
  opposite stride, airborne — cycled in order, distance-driven (one
  frame every 24px, a full cycle every 96px), sharing one crop box so
  the landing frames touch the ground and the airborne frame floats
  slightly. The 8-frame sheet is removed. Enemy sheets, bosses and
  everything else are unchanged. The four frames were measured
  pairwise-different and the frame order/indexing verified in code;
  mid-run screenshots remain unobtainable with the probe tools
  (cannot hold a key), as before.
- **2026-12-26 (no version change)**: real frame-by-frame run cycles.
  In Pixar style, Santa's run is now the 8-frame run-cycle sheet
  (frame changes are driven by distance travelled, left-facing flips,
  idle holds frame 1; the earlier code sway is removed on this path),
  and all seven small enemies play their own 4-frame sheets (snowman/
  gingerbread/tree walk cycles by distance, stocking/gift-box air
  cycles while pouncing, bell flight cycle looping, candy-cane slow
  idle sway/throw cycle). Sheets are chroma-keyed and sliced at load,
  each frame bottom-aligned to its hitbox so frames do not jump.
  Jump/climb/roll keep the single images, bosses keep their single
  image plus code animation, and pixel style and physics are
  unchanged. Verified by recomputing the exact keying/slicing on the
  embedded images (all 36 frames intact) and by live probes showing
  the sheet artwork in game; a held-key running capture was not
  obtainable with the probe tools, so mid-run frame pairs were not
  screenshot-verified.
- **2026-12-26 (no version change)**: running sway. In Pixar style,
  Santa and moving ground enemies now rock side to side while they
  run — a ±6.6° tilt around the feet, synced to stride and speed,
  with a small horizontal sway and vertical bounce — instead of
  gliding; moving bosses sway ±5.4° while walking. Idle characters
  keep only the gentle breathing bob, the stationary candy-cane
  monster keeps its breathing scale, and the bell keeps its hover.
  Pixel style, physics, collision and speeds are unchanged. Verified
  frame by frame on the live build (rotation values recorded while
  running, idle and boss-walking).
- **2026-12-26 (no version change)**: full Pixar-style conversion and
  control updates. The style toggle is now "皮克斯風" (main and pause
  menus), applies to all five levels and is on by default; turning it
  off restores the pixel look. Santa switches artwork by state: run,
  jump (santa-jump), climbing (santa-climb, with step-by-step sway
  while moving up/down), and **rolling replaces crouching** — press ↓
  to roll (santa-roll, the sprite rotates as it moves; roll height
  matches the old crouch height, so crawl tunnels and drop-throughs
  work as before, and the help text now says 滾動）. All seven enemies
  and all five bosses use illustrated artwork with code animation
  (walking bounce, floating hover, pounce tilts, attack lunges and
  pulses). Each level has its own illustrated background with
  parallax, and platforms/ground are drawn per level theme (snowy
  planks, cookie wood, market boards, factory metal, ice-and-crate).
  The ending DEMO preview button and demo flow are removed: the gift
  scene appears only when the final boss is really beaten, followed
  by the real-score Winner screen. Touch controls are complete on
  handheld devices: nine buttons (left, right, roll, climb down,
  climb up, weapon, attack, jump, pause) in two rows. All gameplay
  guarantees are unchanged (random passable terrain, boss arena lock
  and drops, roughly 30 seconds to the boss, weapon caps and Auto,
  5 hearts, separate music/sound toggles). Verified with live
  screenshots of every state and physics regression (20/20 seeds,
  roll-through tunnels, drop-through, climbing, boss lock, touch
  simulation at 390px with no overflow).
- **2026-12-26 (no version change)**: level 1 Pixar-style DEMO. A
  "皮克斯風 DEMO" toggle in the main and pause menus (off by default)
  reskins level 1 only with drawn 2D Pixar-style artwork: the Snow
  Village background becomes a wide illustrated night scene with slow
  parallax scrolling, and Santa, the snowman enemy and the Giant
  Snowman King use illustrated sprites (magenta-background images
  chroma-keyed to transparency at load, downsized before embedding;
  the game stays a single HTML file). Other enemies and levels 2–5
  keep the pixel look, and turning the toggle off restores the pixel
  look everywhere; gameplay, physics and progress are unaffected.
  Verified on the live build for the menu, Santa and snowman sprites
  and the toggle-off restore; the boss sprite uses the same drawing
  path and was checked as a composite at real draw size, not in a live
  boss fight.
- **2026-12-26 (no version change)**: the gift-ending scene now uses a
  drawn illustration instead of the hand-drawn SVG. Ren asked for a
  comic-style image of the game's own Santa (same red suit, white
  beard and hat design), generated as a picture first and then embedded:
  Santa holding the green gift box with a gold bow against a dark-blue
  night background, inlined as a data URI so the game stays a single
  HTML file. Title, speech bubble, DEMO marker, "收下禮物" button and
  the rest of the ending flow are unchanged.
- **2026-12-26 (no version change)**: comic-style gift ending and an
  ending DEMO preview. Beating the final boss (level 5, Krampus) now
  first shows a comic-style illustration scene, separate from the
  pixel art: a large Santa holding a beautifully wrapped gift box
  with a gold bow, with the speech bubble "這份禮物，送給你！謝謝你陪
  我送完所有的禮物。" Pressing any key or the "收下禮物" button then
  continues into the usual Congratulations! → Winner → credits flow
  with the real score. Levels 1–4 do not show this scene. The main
  menu also has a "🎬 結局 DEMO 預覽" button that plays the whole
  ending flow (gift scene → Winner → credits) with clearly marked
  sample numbers (DEMO), without playing through the game and without
  affecting normal progress.
- **2026-12-26 (no version change)**: full-screen boss arenas, boss
  drops, and longer levels. The boss arena is now one full screen
  (960px): entering a boss fight locks the camera on the arena so the
  whole screen is the boss's territory (red frame and "BOSS 地盤"
  marker, platforms spanning the screen, the ice wall on the left
  edge), until the boss is beaten, in all five levels. Bosses drop
  healing (cookie/milk) and weapons while you fight them: crossing
  75%/50%/25% health always drops one, each hit also has an 8% chance
  (at most one drop per 3 hits), drops land on the arena floor, blink
  and vanish after about 13 seconds, and beating the boss drops one
  more random reward. Levels are longer: the world is 7200px wide and
  the arena starts at 6240, so at normal running speed it takes about
  28.6 seconds of running to reach the boss (within the requested
  roughly 30 seconds, 25–35s range), with gift boxes, weapon spots,
  healing, gifts, crawl tunnels, enemies and platform chains spread
  along the longer route. Random generation, the pre-boss heal and
  passability guarantees are unchanged. Timing is verified by the
  run-speed calculation; per-level bot timing was not separately run.
- **2026-12-26 (no version change)**: boss arena lock and a proper
  climbing state. When a boss spawns, a full-height ice wall seals the
  arena entrance and the player stays inside the arena — walking,
  knockback, jumping, dropping through platforms and pit respawns
  cannot cross the line — until the boss is beaten or the level
  restarts; the pre-boss heal stays outside the wall so it can be
  picked up first. Ladders are now a real climb state: align with a
  ladder (centre within ±16px) and press up/down to climb, including
  climbing down from a platform top level with the ladder top; while
  climbing, horizontal movement and gravity are locked, reaching the
  top steps onto the platform, reaching the bottom lands on the
  ground, and left/right (or jump) leaves the ladder midway. Aligned
  with a ladder, ↓ climbs; not aligned, ↓ keeps the previous
  drop-through behaviour. Santa now has a climbing pose: back to the
  ladder, arms alternately gripping the rungs and feet alternately
  stepping, animated frame by frame. Verified with physics simulation:
  150 level validations, 52 ladders climbed up/down/exited midway,
  boss-lock tests on 3 seeds, plus regression of the earlier
  drop-through and crawl-tunnel fixes.
- **2026-12-26 (no version change)**: fixed three "cannot get through"
  spots found in playtesting. Dropping through a one-way platform no
  longer gets intercepted by the ladder on that platform (about 45% of
  platforms have a ladder in the middle): during a drop-through you
  cannot enter climbing, and platform collision only returns once you
  have fully left the platform top; stacked platforms drop through
  together, and holding ↓ then pressing jump, or pressing both at once,
  both work. Low shelters are now a top beam with a 34px crawl gap
  underneath, so crouch-crawling really fits through (standing is
  blocked, and you cannot stand up inside); crawling past the bottom of
  a ladder no longer gets captured by the climbing state either. Large
  obstacles only spawn where the main route stays connected, and level
  validation now includes the beams, the crawl gaps and a full
  main-route walk. Verified with real physics simulation: 200 level
  validations (5 levels × 40 seeds), 1,114 drop-throughs, 40 crawl
  tunnels and 15 main-route walks, all passing.
- **2026-12-26 — v0.1.0**: first release. 16:9 side-scroller with
  run/jump/climb/crawl and stomping, 5 hearts, cookie and milk healing,
  weapon Auto on by default with an off switch, unbreakable starting
  candy-cane stick, six capped randomly dropped weapons, seven attacking
  Christmas-object enemies, five randomly generated scenes with five
  distinct bosses and five different background-music themes, separate
  music and character-sound toggles, one-way platforms, and the
  Congratulations! / Winner ending.

## How it was built

Ren specified the game: a side-scroller with five scenes, a different
boss in each, randomly generated scenes, enemies made from things you
see at Christmas, Santa Claus as the hero who runs, jumps and crawls,
random weapon drops, milk and cookies for healing, five hearts, and
enemies that attack. He reviewed the full design MD and approved it
before building ("直接執行"). The detailed rules (weapon caps, Auto
default, one-way platforms, muted backgrounds, per-scene music,
separate music/sound toggles, boss-arena variation and passability
guarantees) follow the design MD at `DESIGN.md` in the project notes
and the conventions of the earlier games. Built as a single HTML file
with plain Canvas 2D and Web Audio synthesized music and sounds,
following the [pixelcore](https://github.com/xikhar/pixelcore) skill.

## Credits

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
