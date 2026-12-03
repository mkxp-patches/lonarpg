# LonaRPG — JoiPlay Performance & Fix Patch

> **Disclaimer:** Unofficial community patch. Contains no copyrighted game files or assets — you need your own copy of **LonaRPG B.0.10.7.5**.

Makes **LonaRPG B.0.10.7.5** run smoothly on **JoiPlay** (Android), cuts startup time dramatically after the first launch, and fixes several Android crashes.

## What this does

- **Smooth ~60 FPS gameplay** even on crowded maps with lots of NPCs and events.
- **Much faster game startup (~15× faster):** Your first launch takes ~15 seconds to build a startup cache; every launch after that takes ~1 second.
- **Fixes common Android/JoiPlay crashes:** Fixes a startup crash, a save-screen crash, and a missing-file crash for the Moot race caused by Android case sensitivity.
- **Faster screen transitions & less stutter:** Speeds up map transitions and cuts down lag spikes.
- **Safe & reversible:** Automatically creates `.bak` backups of every file it touches so you can undo everything cleanly anytime.

## What you need

- **LonaRPG B.0.10.7.5**
- **Termux** on Android *(install from F-Droid or GitHub, with `python` and `git`)*.

## How to install

1. *(Recommended)* Launch LonaRPG once in JoiPlay so it generates its config files (`UserData/GameLona.ini` and `settings.json`). If you skip this, just re-run step 4 once after your first launch.
2. Open **Termux**, grant storage access, and install Python & Git:
   ```bash
   termux-setup-storage
   pkg install python git
   ```
3. Clone the repo and enter it:
   ```bash
   git clone https://github.com/mkxp-patches/lonarpg.git
   cd lonarpg
   ```
4. Run the installer pointed at your LonaRPG folder:
   ```bash
   python3 apply.py --apply --game-dir "/storage/emulated/0/path/to/LonaRPG"
   ```
   *(Tip: If your game is in `/storage/emulated/0/Games/Windows/LonaRPG`, you can simply run `python3 apply.py --apply`.)*
5. Launch LonaRPG in JoiPlay! Expect the **very first launch** to take ~15 seconds while it builds the startup cache — every launch after that will be much faster.

> **Important:** Don't just copy `99990_joiplay_perf.rb` by itself — `apply.py` also fixes several base game files needed to stop crashes and speed up startup.

## How to uninstall

Run the same command in Termux with `--revert` instead of `--apply`:

```bash
python3 apply.py --revert --game-dir "/storage/emulated/0/path/to/LonaRPG"
```

This restores all original backups and removes the patch script and boot cache.

## Technical details & benchmarks

For FPS/load benchmarks, the full breakdown of all patches, `--check` verification, and manual `patch` instructions, see [docs/technical.md](docs/technical.md).
