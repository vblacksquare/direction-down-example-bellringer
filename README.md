# Example: The Bellringer (a new hero)

A whole new hero: his own model and clips, movement, weapon, cooldown display, and an ultimate that changes the rules
of the fight for everybody.

| What it shows | Where |
| --- | --- |
| A character with its own animated model | `api.character` |
| A stat only this hero has, which keeps movement hooks off everyone else | `api.stat`, `_move` |
| A key of the mod's own that travels in the input frame | `api.action`, `ActionDef.pressed` |
| Movement every client predicts: state in the motor, velocity changed in `move.velocity`, the landing counted in `move.after` | `_move`, `_land` |
| The world changed only on the server, from `run.tick`, by what the movement counted | `_on_tick`, `_quake` |
| A weapon made of data alone (`weapon` class `bow`) with its own projectile look | `api.ability`, `_ring_view` |
| An ultimate that turns the match's dials and a rule, shields the party and ends on a timer of the mod | `_ring` |
| A state every client is told of | `api.synced` |
| Cooldowns drawn by the mod | `Chimes`, `hud.update` |

Left mouse (hold): the ringing of the tuning rod. `X` in the air: fall like the bell (gamepad: d-pad down).
`F`: the Great Toll.

One of the example mods of the game Direction Down: play it, take it apart, start your own from it.

## Play it

In the game's client (**Mods**, **My mods**) or in the game's mods menu, install `vblacksquare/direction-down-example-bellringer`.

## Find it

Tags: `character`, `ability`, `movement`, `barrier`.

The list of mods finds it by its name, its author and these words. The repository has the tags as GitHub topics too,
beside `direction-down-mod`, which is what puts a mod on the list.

## Change it

The installed game runs the mod straight from this folder (on macOS the program is inside the `.app`):

```bash
<game> -- --mod-dev="$PWD"
```

`reload` in the console takes a change in. `--check-mod="$PWD"` says what is wrong with the mod, `--pack-mod="$PWD"` makes
`build/example_bellringer.pck`. The mod API is described in `docs/modding.md` and `docs/modding-tutorial.md`, which come with the game.
For a mod of your own change `id`, `name`, `author` and `repo` in `mod.json`, and the folder's texts in `lang/`.

`tools/release.sh` releases the next version: it writes `version` into `mod.json`, commits, tags `v<version>` and says
what to push. On the tag the workflow packs the mod and attaches the pack. What changed is in `CHANGELOG.md`.

## Where it comes from

The original is part of the game's sources, whose tests run it. This repository is a copy that follows it.
