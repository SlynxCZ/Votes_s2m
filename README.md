# Votes_s2m

Votes for CS2 servers as one [Source2Mod](https://source2mod.net) SourcePawn plugin: a question of your own, vote kick, vote ban and vote map, on center menus — what SourceMod's basevotes does. The plugin is `votes` (`votes.smx`).

## Install

Drop the release's `addons/source2mod` next to the other Source2Mod files:

- `plugins/votes.smx`
- `translations/votes.phrases.txt`

Then give your admins the permissions below in `addons/source2mod/configs/permissions.json` (Source2Mod's permissions). A vote ban goes through the `ban` command of [Bans_s2m](https://github.com/SlynxCZ/Bans_s2m), so the ban is kept with all the others; without it, a passed vote ban kicks and the log says why.

On the first start Source2Mod writes `addons/source2mod/configs/votes/config.json`; a change to it is picked up while the server runs.

| Key | Default | |
|---|---|---|
| `Votes/Duration` | `20` | seconds a vote runs at most; it ends sooner when everybody voted |
| `Votes/Delay` | `30` | seconds after a vote before the next one may start |
| `Kick/Percent` | `0.60` | share of the votes cast a vote kick needs |
| `Ban/Percent` | `0.60` | share of the votes cast a vote ban needs |
| `Ban/Minutes` | `30` | how long a vote ban bans |
| `Map/Percent` | `0.60` | share of the votes cast the winning map needs |
| `Activity/ShowNames` | `true` | name the admin who started a vote; `false` shows `ADMIN` |

## Commands

Each command is its name on the console and `!<name>` / `/<name>` in chat; the core adds `sm_<name>` and `s2m_<name>` on the console as SourceMod admins type them.

| Command | | Permission |
|---|---|---|
| `vote <question> [answer] ...` | no answers: Yes / No; else 2 to 5 answers; the result goes to chat | `admin.vote` |
| `votekick <target> [reason]` | Yes / No; passes: the player is kicked | `admin.vote.kick` |
| `voteban <target> [reason]` | Yes / No; passes: banned for `Ban/Minutes` | `admin.vote.ban` |
| `votemap <map> [map] ...` | one map: Yes / No, up to 5: pick one; passes: the map changes 5 seconds later | `admin.vote` |
| `cancelvote` | ends the running vote without a result | `admin.vote` |

A question or an answer with spaces goes in quotes: `vote "Knives only next round?"`, `vote "Next map?" dust2 mirage inferno`. Maps are found like the core's `map` finds them (a part of the name, Workshop maps too).

Every human player gets the vote as a center menu; bots do not vote. A vote passes when its share of the votes cast reaches the percentage of its kind — for Yes / No that is the share of Yes. One vote runs at a time; MapChooser_s2m's map vote is its own and is not counted here.

## Build

Against the Source2Mod SDK (`SOURCE2MOD_SDK`), same as the other Source2Mod plugins:

```bash
export SOURCE2MOD_SDK=/path/to/source2mod-sdk
# CMake
cmake -S . -B build -G Ninja && cmake --build build
# AMBuild (what the CI uses)
mkdir build && cd build && python ../configure.py && ambuild
```

The include set and spcomp come from the SDK (`SPCOMP` overrides spcomp). The plugin lands in `build/addons/source2mod/plugins/votes.smx`, the phrases next to it in `translations/`.

A line appended to `pushbuild.txt` on `main` makes the CI cut the next tag and publish the release (one archive: a `.smx` is the same on Linux and Windows).

## Translations

`translations/votes.phrases.txt` has every language of the core's `configs/languages.cfg` — the 32 SourceMod shipped for CS:GO, English and Czech included — in that one file; Yes / No and the targeting errors come from the core's `common.phrases`. A language of your own goes next to them in each phrase; a phrase it lacks falls back to English.

## License

GPLv3, with the same linking exception as Source2Mod. See `LICENSE`.
