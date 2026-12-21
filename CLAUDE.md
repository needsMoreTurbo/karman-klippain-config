# Karman — Voron 2.4 / Klippain config

This repo is the Klipper configuration for **Karman**, a Voron 2.4 running a **Klippain**-based
config — a working copy of the printer's `~/printer_data/config`.

## Which mode am I in? (check this first)
```
readlink -e config >/dev/null 2>&1 && echo "MOUNT/on-Pi" || echo "WORKSTATION CLONE"
```
`config/` is a Klippain framework symlink that resolves only on the Pi or through the SSHFS mount.

- **SSHFS mount / on the Pi** (the usual case) — you are editing the printer's **live**
  `~/printer_data/config`. An edit is on disk at once and applied at the next `FIRMWARE_RESTART`.
  Follow *Reaching the Pi*. Still commit/push so history stays in sync.
- **Workstation clone** — framework symlinks (`config/`, `macros/`, `moonraker/`, `scripts/`,
  symlinked `mmu/*.cfg`) are dangling. Edits reach the printer only by commit → push → `GIT_PULL`.

## Printer
- Voron 2.4 (350 mm) "Karman"; Klippain framework (V2.4 layout).
- Firmware: **Kalico** `v2026.11.00` (stable tags), host and all three MCUs; `~/klipper` is the
  Kalico checkout (local branch `main` at the release tag — a detached HEAD makes Moonraker mark it
  invalid). Check Kalico's Config_Reference before assuming a mainline default (e.g. fans use
  `min_power`, not `off_below`). Add-ons are plain symlinks in `klippy/extras/`, copied by hand.
- Beacon probe; Keenovo bed (`[heater_bed] max_power: 0.8`).
- Toolhead-mounted chamber sensor `Chamber` — warm/noisy, treat it as a *cap*, not a setpoint. In the
  slicer, chamber temp must be **0** on MMU filament profiles or Klippain's chamber soak blocks
  START_PRINT for up to 15 min.
- LDO 5015 under-bed fans (`[fan_generic Bed_Fans]`, `PF9`), state machine in `bed_fans.cfg`
  (design of record: `docs/bed_fans_control.md`).
- Rapido V2 **UHF** hotend + melt-zone extender — long melt zone, so `toolhead_residual_filament` is
  large (~33 mm) and purge volumes run high. Several MMU symptoms trace back to this.
- Installed nozzle: **0.4 hardened steel** (since 2026-12-01). ABS runs **275 °C**. The PA data, the
  ABS law in `docs/pa_physics.md` and `toolhead_residual_filament` were measured on hardened steel.
  Nozzles get swapped — confirm which is on before trusting nozzle-dependent numbers.
- **KAPAT** PA sweeps (pinned `a33957d` in `~/KAPAT`, web UI at `/kapat/`) read the BDPressure
  through `bdp_load_cell` (`~/auto-pa-tuning/klipper_extras`, symlinked into `klippy/extras`). Run
  `KARMAN_KAPAT` (`kapat.cfg`). Use GRID and the bd_pressure composite K; bisect reads about 2× high
  here (`docs/decisions.md` 2026-11-19). `~/printer_data/kapat/settings.json` must hold the
  calibration position (hazard register). `~/kapat-web` carries a hand patch (blank analysis
  plots, 2026-11-19; original `~/index-B8l_T1fJ.js.orig-20261119`) that a KAPAT reinstall or update reverts.
- **PA web tool** at `/karman-pa/` (files in `~/karman-pa-web`, source
  `auto-pa-tuning/web/karman-pa`, deployed by `rsync`): plans and runs `KARMAN_PA_CALIBRATE` sweeps,
  fits the PA law, exports an Orca adaptive-PA block. Never applies PA; stores campaigns in
  Moonraker's database namespace `karman_pa`.
- Frequent materials: **ABS/ASA** (bed ~105 °C) — chamber/bed thermal behaviour matters.

### MMU (the largest subsystem — most work happens here)
- **NightOwl 2-gate MMU**, **Happy Hare v3.4.2** (Type-B / VirtualSelector), on `[mcu mmu]` (an
  **ERB V2.0**; `mcu.cfg` calls it "Rabbit Burrow") **on CAN via the Leviathan's USB-to-CAN bridge**
  (`docs/mmu_can_bus.md`; the Leviathan `[mcu]` is on CAN too). Encoderless: FlowGuard runs off the
  **PSF sync-feedback** sensor.
- **Spoolman:** Moonraker `[spoolman]` plus Happy Hare `spoolman_support: push`. Every gate in use
  must carry a spool id, or usage is billed to the last active spool (see `~/projects/spoolman-integration`).
- **Filamatrix toolhead cutter** — back-left depressor, cut line y341 (x15 → x0) at **z15**.
  `form_tip_macro: _MMU_CUT_TIP`.
- **Blobifier** purge tray/bucket at the back left — `purge_macro: BLOBIFIER`,
  `force_purge_standalone: 1` (slicer wipe tower OFF). Servo `PC3`, bucket switch `PC1`.
- **Gantry-mounted nozzle rest (x45) and brush (x53–88)** at y_max — their Z tracks the toolhead, so
  only an **X slide** seats/unseats the nozzle.

## ⚠️ Hazard register
Klipper has **no obstacle model** and nothing stops a bad command, so this list is the only
interlock. Survey walked with the maintainer 2026-11-13; open item: umbilical/PTFE clearance near
Z max (td-f10335).

### Physical keep-out zones (you enforce these)
Any change to a park position, brush/purge coordinate, macro travel, or slicer bed shape must
respect these. Verify with `tools/visualize_toolchange.py`; the `check-toolchange` hook re-runs it
after motion-file edits.
- **Front-left, x<10 / y<17, at ANY Z** — the Filamatrix cutter arm strikes the front-left XY idler.
  Permanent toolhead geometry. **Always-on**.
- **KAPAT's default calibration position is (0, 0, Z10)**, inside the front-left keep-out. Its start
  button moves there with a straight `G1 F3000` whenever `~/printer_data/kapat/settings.json` lacks
  `calibX`/`calibY`/`calibZ`. That file holds **175 / 40 / 80**. Never delete it or set other values
  from the UI. Start sweeps with the toolhead already there. **Always-on** while KAPAT is installed.
- **Back-left, x<~20 / y>~335, below z15** — blobifier tray, shaker arm and depressor; hence
  `min_toolchange_z: 15`. **Conditional**: below z15.
- **The y_max feature row** (tray ~x2–17, shaker x4, rest x45, brush x53–88) — enter in +Y through a
  **clear lane (15<x<40, or x>95)**, then slide in X. Never approach a feature head-on.
  `_KARMAN_PARK_MOVE` (overrides.cfg, via `user_park_move_macro`) enforces this. **Always-on** near y_max.
- **Umbilical + PTFE above the gantry** limit safe Z; clearance **not measured**, so treat moves near
  Z max as unsafe. `[stepper_z] position_max: 290` is an **estimate** (310 hit the frame 2026-11-24);
  re-measure after the INDX conversion. `PARK` is capped at absolute Z80 (`park_max_z`,
  `docs/decisions.md` 2026-11-29). **Conditional**: high Z.
- **Beacon contact always touches the same spot** — the old spot (175,175) dented the smooth side of
  the gold flex plate, suspected (not confirmed) to cause too-close first layers. **Experiment since
  2026-11-30 (`ac7bec4`), live:** `[beacon] home_xy_position` and `[bed_mesh] zero_reference_position`
  are both **175, 135**. They must always match; revert both to 175, 175 to undo. A new dent will
  form at 175,135 if this stays fixed. Longer-term fix: `docs/runbooks/beacon-contact-fuzzy-position.md`.
  **Always-on** until that runbook is done.

### Heat and unattended printing
- **Bed SSR runs without a heatsink** — Klippain's default `max_power` is 0.6; 0.8 is safe only
  because the SSR has active cooling. Never go toward 1.0. The bed has a thermal fuse. **Always-on**.
- **A forgotten preheat keeps heating** (maintainer-observed). `[idle_timeout]` should
  `TURN_OFF_HEATERS` after 1800 s; something stops it, cause undiagnosed. **Always-on** until fixed —
  never leave heaters on assuming the timeout will catch it.
- **Unattended ABS/ASA relies on the external exhaust duct** (vented outside; Klipper doesn't
  control it). **Conditional**: ABS/ASA prints.
- **MMU load/swap commands outside a print can run as cold as ~200 °C** — too cold for ABS in this
  UHF melt zone (grinds or jams). Preheat to the gate's material temperature first.
  **Conditional**: bench MMU operations.

### Machine-state traps
- **Never use `MMU_TEST_FORM_TIP` or hand-crank with `MMU_TEST_MOVE`** — strands the tip in the
  ~1.45 m bowden and stamps state UNLOADED, so the next `MMU_EJECT` errors. Test cuts with
  `T0`/`T1`/`MMU_EJECT`; fix desync with `MMU_RECOVER`. **Always-on**; blocked via Moonraker by
  `.claude/danger-commands.txt`.
- **Flashing order after a Klipper update** — reflash the ERB first and the Leviathan last: flashing
  the bridge drops `can0` and the ERB with it. Build from `~/klipper-kconfigs/kalico/`. A failed CAN
  flash can leave the Leviathan in Katapult on USB with no `can0`; `docs/mmu_can_bus.md` §4 has the
  recovery. **Conditional**: after any Kalico update or reflash.
- **Restarting Klipper mid-print** kills the print. Check `print_stats.state` first. **Conditional**.
- **`klipper-backup` fails silently** (cron, no alert). After anything touching `~/config_backup`,
  check the latest commit on `needsMoreTurbo/karman-klippain-backup`. `save_variables.cfg`
  (gitignored) is backed up **only** there. **Always-on** until failures alert (td-67a75e).

### Software-update traps
- **Happy Hare must stay on its `v3` branch** (`[update_manager happy-hare] primary_branch: v3`;
  checkout on `v3`). Upstream `main` is v4, with no migration path from v3. **Conditional**: until
  the NightOwl is removed in the INDX conversion (`docs/decisions.md` 2026-11-13).
- **`~/bd_pressure` carries three local patches.** Its `update_manager` entry is commented out on
  purpose; any `git pull` there silently reverts them and PA sweeps return wrong answers
  (`docs/pa_physics.md` Appendix A). **Always-on**.

## Repo layout (Klippain)
- User-editable files are in the **repo root**: `printer.cfg`, `overrides.cfg`, `variables.cfg`,
  `mcu.cfg`, `bed_fans.cfg`, `kapat.cfg`, `git_sync.sh`, plus `tools/` and `docs/`. Hand-edits go in
  `overrides.cfg`; `SAVE_CONFIG` lands at the end of `printer.cfg`.
- `config/`, `macros/`, `moonraker/`, `scripts/` are **symlinks into the Klippain install** — never
  edit them (guarded by `.claude/protected-paths.txt`).
- `save_variables.cfg` is runtime-written and gitignored; don't re-track it.

## Reaching the Pi (mount mode)
The mount is the Pi's `/home/ernst/` (`ernst@192.168.1.240`); the repo root is `~/printer_data/config`,
so `../../` is the Pi's home. Read-only parents: `../../klippain_config/`, `../../Happy-Hare/`
(reading `extras/mmu/mmu.py` there often settles a behaviour question — do it rather than guess),
`../../klipper/`, `../../moonraker/`, and `../logs/`, `../gcodes/`, `../database/`.

- **Mount for a specific known file only.** Anything that traverses or searches — `find`, `grep -r`,
  `ls -R`, `git log`, tailing logs — goes over **SSH** (`ssh ernst@192.168.1.240 '...'`). Recursive
  Glob/Grep across the mount is slow and can hang (camera streams congest the Wi-Fi).
- **Git MUST run via SSH on the Pi — never from the mount.** The mount transforms symlinks, so git on
  it reports bogus type-changes/deletions and would stage a mangled tree. Use
  `ssh ernst@192.168.1.240 'cd ~/printer_data/config && git ...'`. The **guard-git** hook enforces this.
- Do not edit files directly over SSH; edit through the mount (or deploy via git in clone mode).
- **Deploy in clone mode** = commit & push → `GIT_PULL` on the printer. `GIT_PULL` is print-safe and
  runs `firmware_restart` only when the pull changed something; `git_sync.sh` uses `--ff-only`.

## Applying changes: is it live? (used by `/ws-done`)
An edit on disk does nothing until `FIRMWARE_RESTART`. Gather evidence **over SSH**:
```
ssh ernst@192.168.1.240 'cd ~/printer_data/config && git status -s && echo --- && git status -sb | head -1 && echo --- && git log --oneline -8'
ssh ernst@192.168.1.240 'ls -l --time-style=+%s ~/printer_data/config/*.cfg ~/printer_data/config/mmu/base/*.cfg 2>/dev/null | awk "{print \$6, \$7}" | sort -rn | head -5'
ssh ernst@192.168.1.240 'tail -3 ~/printer_data/logs/klippy.log'
```
A `.cfg` newer than the last Klipper restart is **written only**, not live.

⚠️ **`FIRMWARE_RESTART` does NOT reload Klipper `extras/*.py` modules** (e.g. `bdpressure.py`) —
Klipper restarts in the same Python process. A patched module needs a host restart: `curl -X POST
'http://192.168.1.240/machine/services/restart?service=klipper'` (`sudo` needs a TTY from an agent
shell). Skipping it after a `.py` change that adds an option gives a *misleading*
`Option 'x' is not valid in section 'y'`. `docs/decisions.md` 2026-09-03.

**Verification labels:**
- **verified in reality**: ran on the printer and the maintainer reported the result.
- **validated in a proxy**: `visualize_toolchange.py` or `render_macro.py --selftest` passed, but
  the printer has not run it.
- **written only**: edited, not applied (no `FIRMWARE_RESTART`) and not exercised.

## Validating before applying
```
uv run tools/render_macro.py --selftest       # renders macros through Klipper's real Jinja env; self-tests bed fans
uv run tools/visualize_toolchange.py          # REQUIRED for any toolhead-motion change; writes tools/toolchange_viz.html
```
`visualize_toolchange.py` simulates the real macros with live config values and auto-checks the
keep-outs — expect "clean" on all scenarios. It can't see HH's internal Python moves (marked
"inferred"). There is **no** offline config linter: the authoritative check is `FIRMWARE_RESTART`.

## Klippain + Happy Hare layering (hard-won gotchas)
- **Klippain already wraps the MMU print-start** (`_KLIPPAIN_MMU_INIT`, `_KLIPPAIN_MMU_LOAD_INITIAL_TOOL`
  inside `START_PRINT`). Do **not** paste HH's raw start block — it double-inits. `MMU_START_SETUP`
  runs before `START_PRINT` only to feed the slicer tool map / purge volumes.
- **Klippain's MMU macros target HH v2.x; we run v3.4.2.** Mostly compatible, but e.g.
  `printer.mmu.clog_detection` is gone (FlowGuard now).
- **HH saves the toolhead position at command start and restores it last.** No extension hook can
  change where a swap *ends*; wrap the command from outside (see `SWAP` in overrides.cfg).
- **`user_park_move_macro` receives HH's `-999` "no move" sentinel unfiltered** — the macro MUST
  handle it or every toolchange park throws "Move out of range".
- **In-print guards must use `printer.print_stats.state`, not `printer.mmu.print_state`** — during
  START_PRINT HH still reads `initialized`, so guarding on it shuts the hotend off mid-start.

## Working with the maintainer
- **The maintainer runs the printer; you never see a result you weren't told.** Wait for the actual
  output; don't label work "tested" unless they said so.
- **Ask before guessing on physical facts** — geometry, what's installed, what was actually run.
- **Trust measurements over priors** — the UHF hotend broke several standard-hotend intuitions.
- **Watch logs live instead of round-tripping pastes:** run a Monitor on
  `ssh ernst@192.168.1.240 'tail -Fn0 ~/printer_data/logs/mmu.log'` (or `klippy.log`).

## How sessions work here
Many short, focused sessions (the **`work-system` plugin**); durable knowledge lives in files.
- **`/ws-start`** (architecture / objective / debug; runs the SSH probe first), **`/ws-brief`**
  (runbook in `docs/runbooks/`), **`/ws-decide`** (record why, now), **`/ws-done`** (check claims —
  git **over SSH** — and say if it's safe to stop), **`/ws-check`** (read-only drift audit).
- One home per kind of knowledge: **`td`** (what to do; never a task list in a file),
  **`docs/runbooks/`** (how; progress goes to td), **`docs/decisions.md`** (why — read before
  "fixing" an odd value), **this file** (durable facts and hazards).

**td here differs from the default.** The database lives on the workstation at
`~/.local/share/td/karman`, reached through the gitignored `.td-root`, so SQLite never runs over
SSHFS. **Run td from the repo root**, don't `td link` repo files (the issue's `Runbook:` line is the
link), and in mount mode run it as
`GIT_DIR=/nonexistent GIT_CEILING_DIRECTORIES=/home timeout 20 td ...` — otherwise td's `git status`
walks the symlinks over the network and can hang (it did, 2026-11-19). Issues labelled `pre-indx`
are tied to hardware the INDX conversion removes; close them at phase 3 (td-903a9e).

## Automation (`.claude/`)
- `.claude/settings.json` wires two hooks (`tools/hooks/`, no-ops in a clone): **guard-git** blocks
  git on the mount; **check-toolchange** re-runs the visualizer after motion-file edits.
- `.claude/protected-paths.txt` blocks edits to the Klippain install; `.claude/danger-commands.txt`
  blocks the listed commands. Run `/hooks` to review.

## Reference docs (`docs/`)
`decisions.md` (**why** — add an entry for any non-obvious call) · `history.md` (completed work to
2026-11-14) · `hardware_reference.md` (cutter, Blobifier and brush geometry; pin table) ·
`pa_physics.md` (PA from a strain gauge; code notes in `physics/README.md`) · `pa_model_research.md` ·
`bed_fans_control.md` · `camera_streaming.md` · `custom_macros.md` · `thermal_expansion.md` ·
`start_print_walkthrough.md` · **MMU:** `mmu_purge_volume.md`, `mmu_slicer_setup.md`,
`mmu_standalone_swap_plan.md`, `mmu_can_bus.md`, `mmu_software_hh_vs_afc.md`,
`petg-unload-stall-investigation.md` (open). `issues.md` is the maintainer's raw symptom log
(triaged into td); `NOTES.md` is their scratchpad of measurements.

## Git conventions
- **Conventional Commits**: `type: lowercase subject`, single line. Types in use: `feat`, `docs`,
  `tools`, `chore`, `fix`.
- **Ask before committing or pushing, then run it yourself — never hand the maintainer a command.**
  Propose the split and subjects, ask once (commit and push / commit only / leave), then run it over
  SSH: `ssh ernst@192.168.1.240 'cd ~/printer_data/config && git add <files> && git commit -m "<subject>"'`,
  then `git push origin main` the same way. If the push is rejected, stop and say so; never force,
  and do not pull without asking.
- Pull strategy differs on purpose: workstation `pull.rebase true`, Pi `pull.ff only`.
