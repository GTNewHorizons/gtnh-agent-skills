---
name: ingame-check
description: Check a GTNH mod change in a running Minecraft 1.7.10 dev client with MarionetteNH - rendering, GUIs, tooltips, client sync, machine behavior, screenshots for a PR. Use when asked to test something in game, show it working, take screenshots, or reproduce a bug by playing. For recipes, multiblock formation, or anything that should keep being checked in CI, use integration-test instead.
---

# In-game check with MarionetteNH

MarionetteNH drives a real dev client from the shell. This skill covers setup and cleanup. The commands themselves are documented in the MarionetteNH checkout's `AGENTS.md`. Read that first, then use `marionette help <command>`.

If the behavior can be asserted and should stay fixed, also write a Horizon-QA test (`integration-test`). That includes GUI behavior, which Horizon-QA can test in a real client.

## 1. Find MarionetteNH

1. Use `marionette` if it is on the `PATH`, otherwise `../MarionetteNH/bin/marionette` next to the mod's checkout.
2. If neither exists, ask the user where it is, or whether to clone https://github.com/GTNewHorizons/MarionetteNH next to the mod.
3. Run `marionette version`. If no release is built, run `python3 scripts/release.py --skip-tests` in that checkout, in the background.

## 2. Launch

Note whether `run/client/mods/` already has a `marionettenh-*.jar`. That decides the cleanup.

From the mod's repo, in the background:

```bash
MARIONETTE_MAX_BLOCK_SECONDS=0 marionette launch --task runClient --install --instance <name> --world <name>
```

- `--instance` keeps saves, options and screenshots away from the user's own dev client. It still **shares `mods/` and `config/`** with `run/client`, so mods can rewrite the user's config files.
- Aim later commands at it with `--dir run/client-<name>`.
- Don't use the user's existing worlds.
- After changing code, run `marionette hotswap --build` from the mod's repo. It compiles and swaps the classes into the running client.
- Relaunch through Gradle, with the same `launch` command plus `--restart`, only when hotswap can't apply the change: the reply lists classes in `failed` or `staticInitChanged`, or you changed recipe or block registration, lang files or textures. Don't use `--replay` for this, because it skips the build.
- On Linux, put `vblank_mode=0 __GL_SYNC_TO_VBLANK=0` in front of `launch`. Otherwise vsync can throttle a hidden window to about 0 fps, even after joining fine.
- Once in the world, check `state --fields fps` before testing. A starved client makes waits time out and looks like a sync bug.

## 3. Test

- Put the steps in one `session` script. Use real input (`use`, `key`, `click-slot`) for what the player does, and read results with `peek` and `block`.
- Check the state as well as the picture. For synced values, read both `--side server` and `--side client`.
- Try the edge cases too: power lost, machine disabled, chunk unloaded and reloaded, block broken, feature toggled back off.
- In a session line, put single quotes around an argument that contains double quotes: `run --code 'foo("bar")'`. For longer code, use `--file`.
- Item metadata goes in the id: `give --item gregtech:gt.blockmachines@<id>`.
- For an empty hand, select an empty hotbar slot with `key --key <1-9>` and confirm `held` is null with `inventory`. `give` can't give air.
- `tp` resets survival flight, so start flying after it.
- Finish with `logs --problems --since-launch`.
- Run `command --text "/time set 6000"` right before screenshots, so they aren't taken at night.
- Open every screenshot and look at it before saying it shows something.

## 4. Clean up

1. `marionette stop`
2. Copy screenshots worth keeping out of the instance. The next step deletes them.
3. `marionette instances --remove <name>`. Never delete the folder by hand: it links into `run/client`.
4. Remove the `marionettenh-*.jar` from `run/client/mods/` if it was not there before.

## 5. Report

Say what was checked and what was not, such as a dedicated server or the full pack. A DevEnv run is not a Fullpack test, so don't tick that box in the PR checklist.

`gh pr create --attach <file>` uploads screenshots on recent versions of `gh`. Only push or open a PR when the user asks.
