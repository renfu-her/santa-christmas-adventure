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
| Crouch / crawl | S or ↓ |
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
