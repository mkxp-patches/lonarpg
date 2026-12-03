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
- **Python 3** — either on a PC *(patch the game folder on PC, then copy it to your phone)* or on Android via **Termux**.

## How to install

1. *(Recommended)* Launch LonaRPG once in JoiPlay so it generates its config files (`UserData/GameLona.ini` and `settings.json`). If you skip this, just re-run step 4 once after your first launch.
2. Download this repo *(click the green **Code** button → **Download ZIP**, then extract it)*.
3. Open a terminal inside the extracted folder *(Command Prompt / PowerShell on Windows, Terminal on Mac/Linux, or Termux on Android)*.
4. Run the installer pointed at your LonaRPG folder:
   - **Android (Termux) / Mac / Linux:**
     ```bash
     python3 apply.py --apply --game-dir "/path/to/LonaRPG"
     ```
   - **Windows:**
     ```cmd
     python apply.py --apply --game-dir "C:\path\to\LonaRPG"
     ```
   *(Tip: On Android/Termux, if your game is in `/storage/emulated/0/Games/Windows/LonaRPG`, you can simply run `python3 apply.py --apply`.)*
5. Launch LonaRPG in JoiPlay! Expect the **very first launch** to take ~15 seconds while it builds the startup cache — every launch after that will be much faster.

> **Important:** Don't just copy `99990_joiplay_perf.rb` by itself — `apply.py` also fixes several base game files needed to stop crashes and speed up startup.

## How to uninstall

Run the same command with `--revert` instead of `--apply`:

```bash
python3 apply.py --revert --game-dir "/path/to/LonaRPG"
```

*(Use `python` instead of `python3` on Windows.)* This restores all original backups and removes the patch script and boot cache.

## Technical details & benchmarks

For FPS/load benchmarks, the full breakdown of all patches, `--check` verification, and manual `patch` instructions, see [docs/technical.md](docs/technical.md).
