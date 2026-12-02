# Karman — Voron 2.4 / Klippain config

This repo is the Klipper configuration for **Karman**, a Voron 2.4 running a **Klippain**-based config. It is a working copy of the printer's `~/printer_data/config`. This file is auto-loaded by Claude Code and travels with the repo, so it holds the repo/printer facts any contributor (or agent) should know.

## Which mode am I in? (check this first)
This repo is used two ways, and the safe workflow differs. **Detect the mode before editing or searching:**
```
readlink -e config >/dev/null 2>&1 && echo "MOUNT/on-Pi" || echo "WORKSTATION CLONE"
```
`config/` is a framework symlink into `~/klippain_config/config` that resolves **only when the Klippain install is present** — i.e. on the Pi or through the SSHFS mount. A second confirmation: `../../Happy-Hare` / `../../klipper` exist in **mount** mode but not in a clone.

- **Workstation clone** — a plain git clone on your machine. Framework symlinks (`config/`, `macros/`, `moonraker/`, `scripts/`, the symlinked `mmu/*.cfg`) are **dangling**; parent dirs are just your projects folder, not the Pi. Edits reach the printer only via the **Deploy / sync workflow** below (commit → push → `GIT_PULL`). The Pi may or may not be reachable.
- **SSHFS mount / on the Pi** — you are editing the printer's **live** `~/printer_data/config`. Symlinks resolve, parent directories are the Pi's home, and an edit here is applied immediately (still needs a `FIRMWARE_RESTART` to take effect — see below). Use the mount/SSH rules under **Reaching the wider Pi filesystem**. In this mode you generally do *not* need `GIT_PULL` to deploy, but still commit/push so the repo history stays in sync.

## Printer
- Voron 2.4 (350 mm) named "Karman"; Klippain framework (V2.4 layout).
- Firmware: **Kalico** `v2026.11.00` (since 2026-11-14), host and all three MCUs; `~/klipper` is the
  Kalico checkout (local branch `main`, sitting on the release tag). Mainline docs mostly apply, but
  check Kalico's Config_Reference before assuming a default (e.g. fans use `min_power`, not
  `off_below`). Add-ons are plain symlinks in `klippy/extras/`, copied by hand, not installed.
- Beacon probe; Keenovo bed (`[heater_bed] max_power: 0.8`).
- Toolhead-mounted chamber sensor named `Chamber` — reads warm/noisy, so treat it as a *cap*, not a setpoint. (In the slicer, chamber temp must be **0** on MMU filament profiles or Klippain's chamber soak blocks START_PRINT for up to 15 min.)
- LDO 5015 under-bed fans (`[fan_generic Bed_Fans]`, pin `PF9`), controlled by the state machine in `bed_fans.cfg` (design of record: `docs/bed_fans_control.md`).
- Rapido V2 **UHF** hotend + melt-zone extender — long melt zone, so `toolhead_residual_filament` is large (~25 mm) and purge volumes run high. Several MMU symptoms trace back to this.
- Installed nozzle: **0.4 hardened steel** (back on it as of 2026-12-01; the Bondtech CHT BiMetal
  tried in 2026-11 is no longer installed). ABS runs **275 °C** (the CHT needed only 265 °C because
  its copper body conducts better). The August PA data, the ABS law in `docs/pa_physics.md` and the
  33 mm `toolhead_residual_filament` were all measured on hardened steel, so they apply directly.
  Nozzles have been swapped more than once, so confirm which one is on before trusting
  nozzle-dependent numbers.
- **KAPAT** PA sweeps (pinned `a33957d` in `~/KAPAT`, web UI at `/kapat/`) read the BDPressure
  through `bdp_load_cell` (`~/auto-pa-tuning/klipper_extras`, symlinked into `klippy/extras`). Run
  `KARMAN_KAPAT` (in `kapat.cfg`). Use GRID and the bd_pressure composite K; bisect reads about 2× high
  here (`docs/decisions.md` 2026-11-19). `~/printer_data/kapat/settings.json` must hold the
  calibration position 175/40/80 (hazard register).
- **PA web tool** at `/karman-pa/` (files in `~/karman-pa-web`, source
  `auto-pa-tuning/web/karman-pa`, deployed by `rsync`). It plans and runs `KARMAN_PA_CALIBRATE` sweeps,
  fits the PA law and exports an Orca adaptive-PA block. It never applies PA, and stores campaigns in
  Moonraker's database, namespace `karman_pa`.
- Frequent materials: **ABS/ASA** (bed ~105 °C) — chamber/bed thermal behavior matters.

### MMU (the largest subsystem — most work happens here)
- **NightOwl 2-gate MMU** driven by **Happy Hare v3.4.2** (Type-B / VirtualSelector), on its own `[mcu mmu]` (an **ERB V2.0**; `mcu.cfg` calls it "Rabbit Burrow"), which is **on CAN via the Leviathan's USB-to-CAN bridge** (`canbus_uuid:`, `docs/mmu_can_bus.md`; the Leviathan `[mcu]` is on CAN too). Encoderless: the BTT SFS was removed, so FlowGuard runs off the **PSF sync-feedback** sensor, not an encoder.
- **Filamatrix toolhead cutter** — back-left depressor, cut line y341 (x15 → x0) at **z15**. `form_tip_macro: _MMU_CUT_TIP`.
- **Blobifier** purge tray/bucket at the back left — `purge_macro: BLOBIFIER`, `force_purge_standalone: 1` (slicer wipe tower is OFF). Servo `PC3`, bucket switch `PC1`.
- **Gantry-mounted nozzle rest (x45) and brush (x53–88)** at y_max. Gantry-mounted ⇒ their Z tracks the toolhead, so only an **X slide** seats/unseats the nozzle; Z is irrelevant to engagement.

## ⚠️ Hazard register
Klipper has **no obstacle model** and nothing stops a bad command, so this list is the only
interlock. Survey status: **partial**. Walked with the maintainer on 2026-11-13; the only open item
is measuring the umbilical/PTFE clearance near Z max (td-f10335).

### Physical keep-out zones (you enforce these)
Any change to a park position, brush/purge coordinate, macro travel, or slicer bed shape must
respect these. Verify with `tools/visualize_toolchange.py`. The `check-toolchange` hook re-runs it
after motion-file edits.
- **Front-left, x<10 / y<17, at ANY Z** — the Filamatrix cutter arm on the toolhead strikes the
  front-left XY idler. Permanent toolhead geometry. **Always-on**: applies to every move.
- **KAPAT's default calibration position is (0, 0, Z10)**, inside the front-left keep-out. The web
  page's start button moves there with a straight `G1 F3000` whenever
  `~/printer_data/kapat/settings.json` lacks `calibX`/`calibY`/`calibZ`. That file holds
  **175 / 40 / 80**. Never delete it or set other values from the UI. Start sweeps with the toolhead
  already at that position. **Always-on** while KAPAT is installed.
- **Back-left, x<~20 / y>~335, below z15** — blobifier tray, shaker arm and the depressor. This is why
  `min_toolchange_z: 15` floors all toolchange travel. **Conditional**: only below z15.
- **The y_max feature row** (tray ~x2–17, shaker x4, rest x45, brush x53–88) — must be entered in +Y
  through a **clear lane (15<x<40, or x>95)**, then slid in X. Never approach a feature head-on.
  `_KARMAN_PARK_MOVE` (overrides.cfg) enforces this and is wired in via `user_park_move_macro`.
  **Always-on** near y_max.
- **Umbilical + PTFE above the gantry** — they limit how high Z can safely go, and the umbilical
  is the only toolhead protrusion besides the cutter arm. The clearance has **not been measured**,
  so treat moves near Z max as unsafe until it is. `[stepper_z] position_max: 290` is an
  **estimate** (Z max at 310 hit the frame on 2026-11-24). Measure it again after the INDX conversion.
  `PARK` lifts relative to the current Z and is capped at absolute Z80 (`park_max_z`), because
  stacked PARK calls used to climb to Z max (`docs/decisions.md` 2026-11-29). **Conditional**: high Z.
- **Beacon contact always touches the same spot (175,175)** — this has already dented the smooth
  side of the gold flex plate. Suspected (not confirmed) to cause the too-close first layers: Z=0
  is set in the dent, so the rest of the plate is higher than the printer thinks. Fix in progress:
  `docs/runbooks/beacon-contact-fuzzy-position.md`. **Always-on** until that runbook is done.

### Heat and unattended printing
- **Bed SSR runs without a heatsink** — Klippain's default `max_power` is 0.6 for that SSR. 0.8
  is safe only because the SSR has active cooling, and never go toward 1.0. The bed has a thermal
  fuse. **Always-on**.
- **A forgotten preheat keeps heating** (maintainer-observed). `[idle_timeout]` in `overrides.cfg`
  should `TURN_OFF_HEATERS` after 1800 s, so something is stopping it; the cause hasn't been
  diagnosed. **Always-on** until fixed — never leave heaters on assuming the timeout will catch it.
- **Unattended ABS/ASA relies on the external exhaust duct** (slight negative pressure, vented
  outside). Klipper doesn't control it. All internal printed parts are ABS/ASA, so chamber heat
  isn't a part-softening risk. **Conditional**: ABS/ASA prints.
- **MMU load/swap commands outside a print can run as cold as ~200 °C** if the hotend wasn't
  preheated or the wrong command was used — too cold for ABS in this UHF melt zone (grinds or
  jams). Preheat to the gate's material temperature first. **Conditional**: bench MMU operations.

### Recovery
- **`klipper-backup` fails silently.** Repaired 2026-11-13 (it had been dead since 2026-07-12 with
  nobody noticing). Cron gives no alert on failure, so check the latest commit on
  `needsMoreTurbo/karman-klippain-backup` after anything touching `~/config_backup`.
  `save_variables.cfg` (gitignored) is backed up **only** there. **Always-on** until failures alert
  (td-67a75e).

### Machine-state traps
- **`MMU_TEST_FORM_TIP` / hand-cranking with `MMU_TEST_MOVE`** — strands filament in the ~1.45 m
  bowden and desyncs HH state (details under the layering gotchas below). **Always-on**. Sending
  them via Moonraker is blocked by `.claude/danger-commands.txt`.
- **Flashing order after a Klipper update** — reflash the ERB first and the Leviathan last.
  Flashing the bridge drops `can0` and takes the ERB with it (`docs/mmu_can_bus.md` §4). Build
  from the kconfigs in `~/klipper-kconfigs/kalico/` (the files one level up are the mainline
  originals, kept for rollback). The Leviathan's CAN flash can fail at the bootloader hand-off and
  leave it in Katapult on USB with no `can0`; §4 has the one-line recovery.
  **Conditional**: after any Kalico update or reflash.
- **Restarting Klipper mid-print** (`FIRMWARE_RESTART`, a service restart) kills the print. Check
  `print_stats.state` first. **Conditional**: while printing.

### Software-update traps
- **Happy Hare must stay on its `v3` branch** (`moonraker.conf [update_manager happy-hare]`
  `primary_branch: v3`; local checkout on branch `v3`, pinned 2026-11-13). Upstream `main` carries
  v4, which has no migration path from v3. Never switch the checkout or the Moonraker entry back to
  `main`. **Conditional**: until the NightOwl is removed in the INDX conversion
  (`docs/decisions.md` 2026-11-13).
- **`~/bd_pressure` carries three local patches** (framed USB reads, warm-up discard, zero-crossing
  solve). Its `update_manager` entry is commented out on purpose, and any `git pull` there silently
  reverts them and the PA sweeps return wrong answers (`docs/pa_physics.md` Appendix A).
  **Always-on**.

## Repo layout (Klippain)
- User-editable files live in the **repo root**: `printer.cfg`, `overrides.cfg`, `variables.cfg`, `mcu.cfg`, `bed_fans.cfg`, `git_sync.sh`, plus `tools/` and `docs/`.
- The Klippain framework core (`config/`, `macros/`, `moonraker/`, `scripts/`) are **symlinks into the Klippain install** — they resolve only on the Pi and are absent/dangling in a fresh clone. Don't try to edit them here.
- `save_variables.cfg` is runtime-written and gitignored; don't re-track it.
- Hand-edits go in `overrides.cfg`; Klipper's `SAVE_CONFIG` autosave block lands at the end of `printer.cfg`.

## Reaching the wider Pi filesystem (mount mode only)
When in **MOUNT/on-Pi** mode, this working copy is an **SSHFS mount of the Pi's `/home/ernst/`** (`ernst@192.168.1.240`); the repo root maps to `~/printer_data/config`. (In workstation-clone mode these parents don't exist and the symlinks are dangling — skip this section.) Everything above the repo root is browsable through parent directories — `../../` from here is the Pi's home. Useful parents (all **read-only** — framework installs managed by their own updaters; the symlinks in this repo point into them):
- `../../klippain_config/` — the Klippain framework install that `config/`, `macros/`, `moonraker/`, `scripts/` symlink into.
- `../../Happy-Hare/` — the MMU install that the symlinked `mmu/*.cfg` files point into. **Enabled** in `printer.cfg`. Reading `extras/mmu/mmu.py` there is often the only way to settle a behavior question; do it rather than guessing.
- `../../klipper/`, `../../moonraker/`, `../../mainsail/`, `../../KlipperScreen/`, and the other tool checkouts and `*-env/` venvs.
- `../logs/`, `../gcodes/`, `../database/` — Klipper runtime data.

**Mount vs SSH — this matters.** Every file stat over SSHFS is a network round-trip, so recursive walks across the mount are slow and can hang.
- Use the **mount** (Read/Edit) only to open a **specific known file**.
- Use **SSH** (`ssh ernst@192.168.1.240 '...'`) for anything that **traverses or searches** — `find`, `grep -r`, `ls -R`, `git log`, tailing logs — so the filesystem walk stays local to the Pi. Do not run recursive Glob/Grep across the mount; push them through SSH instead.

**Git MUST run via SSH on the Pi — never from the mount.** The mount is exported with `follow_symlinks` + `transform_symlinks`, so the framework symlinks (`config/`, `macros/`, `moonraker/`, `scripts/`, `mmu/base/mmu_*.cfg`, …) appear to git as type-changes/deletions from this side. Running `git status`/`add`/`commit`/`diff` on the mount reports bogus changes and would stage a mangled tree. Run **every** git command over SSH, e.g. `ssh ernst@192.168.1.240 'cd ~/printer_data/config && git ...'`, where the symlinks are native and git sees the true state. Editing files on the mount is fine — only git must go through SSH. (Confirm: `git status -s` on the Pi shows plain ` M` on real files, whereas the mount shows spurious `T`/`D`.)

## Deploy / sync workflow (primary path in clone mode)
The repo syncs **bidirectionally** with the printer: the workstation makes hand-edits; the Pi writes calibration via `SAVE_CONFIG` and auto-commits through the `GIT_PUSH` / `GIT_PULL` console macros (backed by `git_sync.sh`). This is how edits reach the printer in **workstation-clone** mode. In **mount** mode your edits are already live on the Pi, so `GIT_PULL` isn't needed to deploy — but still commit/push to keep history in sync, and run `FIRMWARE_RESTART` to apply.

- **Deploy = edit in the repo → commit & push → run `GIT_PULL` on the printer.** Do NOT edit files directly over SSH.
- The Pi is reachable at `ernst@192.168.1.240` for **read-only** inspection. _(If this repo is public, consider whether to keep this LAN address here.)_
- `GIT_PULL` is print-safe (blocked mid-print) and only restarts firmware when the pull actually changed something; `git_sync.sh` uses `--ff-only` and non-interactive SSH.

### Applying changes: is it live? (used by `/ws-done`)
An edit on disk does nothing until `FIRMWARE_RESTART`, and `extras/*.py` changes need a host
restart (see below). Gather the evidence **over SSH**, never with git on the mount:
```
ssh ernst@192.168.1.240 'cd ~/printer_data/config && git status -s && echo --- && git status -sb | head -1 && echo --- && git log --oneline -8'
ssh ernst@192.168.1.240 'ls -l --time-style=+%s ~/printer_data/config/*.cfg ~/printer_data/config/mmu/base/*.cfg 2>/dev/null | awk "{print \$6, \$7}" | sort -rn | head -5'
ssh ernst@192.168.1.240 'tail -3 ~/printer_data/logs/klippy.log'
```
A `.cfg` that is newer than the last Klipper restart is **written only**, not live.

**Verification labels:**
- **verified in reality**: ran on the printer and the maintainer reported the result.
- **validated in a proxy**: `visualize_toolchange.py` or `render_macro.py --selftest` passed, but
  the printer has not run it.
- **written only**: edited, not applied (no `FIRMWARE_RESTART`) and not exercised.

## Klippain + Happy Hare layering (hard-won gotchas)
Two frameworks both think they own the toolhead. Facts that are expensive to rediscover:
- **Klippain already wraps the MMU print-start** (`_KLIPPAIN_MMU_INIT`, `_KLIPPAIN_MMU_LOAD_INITIAL_TOOL`
  inside `START_PRINT`). Do **not** paste HH's raw start block — it double-inits. `MMU_START_SETUP` *is*
  added before `START_PRINT`, but only to feed the slicer tool map / purge volumes.
- **Klippain's MMU macros target HH v2.x; we run v3.4.2.** Mostly compatible, but e.g.
  `printer.mmu.clog_detection` no longer exists (it's FlowGuard now).
- **HH saves the toolhead position at command start and restores it as the final step.** No extension
  hook (`user_post_load_extension`, etc.) can change where a swap *ends* — the save precedes every hook.
  To control the end position, wrap the command from outside (see `SWAP` in overrides.cfg).
- **`user_park_move_macro` receives HH's `-999` "no move" sentinel unfiltered** — HH's own `-999`
  filtering only guards its default path. A user park macro MUST handle it or every toolchange park
  throws "Move out of range".
- **In-print guards must use `printer.print_stats.state`, not `printer.mmu.print_state`.** During
  START_PRINT, HH's state is still `initialized` while Klipper already reads `printing`; guarding on HH
  state alone shuts the hotend off mid-START_PRINT.
- **Never use `MMU_TEST_FORM_TIP` on this machine** — it strands the tip in the ~1.45 m bowden and stamps
  state UNLOADED, so the next `MMU_EJECT` errors. Test cuts with `T0`/`T1`/`MMU_EJECT`; fix desync with
  `MMU_RECOVER` (never hand-crank with `MMU_TEST_MOVE`).

## Working with the maintainer
- **The maintainer runs the printer; you never see a result you weren't told.** After proposing
  console commands, wait for the actual output — don't assume an outcome, and don't label work
  "tested" unless they said so. (Both directions of that mistake have happened here.)
- **Ask before guessing on physical facts.** Hardware geometry, what's installed, what was
  actually run. A wrong assumption about the machine is expensive; a question is cheap.
- **Trust measurements over priors when the hardware is unusual** — the UHF hotend broke several
  standard-hotend intuitions (see `docs/decisions.md`).
- **Watch the printer's logs live instead of round-tripping pastes.** For a test that will take
  a while, start a Monitor on the Pi's log and let its output wake you:
  `ssh ernst@192.168.1.240 'tail -Fn0 ~/printer_data/logs/mmu.log'`
  (also `klippy.log`). Much faster than "run it, paste the error, repeat".

## How sessions work here (read this before starting work)
This project runs on **many short, focused sessions**, not one long chat — long sessions get
compacted and silently lose detail. Durable knowledge lives in files; the chat is disposable.
The session skills come from the **`work-system` plugin**.
- **`/ws-start`** opens a session: **architecture** (plan and decide, no config changes),
  **objective** (execute one issue), or **debug** (something broke). It runs the SSH probe first.
- **`/ws-brief <objective>`** writes a runbook to `docs/runbooks/` that a fresh session can execute
  with no prior context.
- **`/ws-decide`** records why something is the way it is, at the moment you learn it.
- **`/ws-done`** closes a session: checks claims against evidence (git **over SSH** — see
  *Applying changes*) and says whether it is safe to stop.
- **`/ws-check`** audits this project for drift. Read-only.

Each kind of knowledge has one home:
- **`td`** — what there is to do and what state it is in. Never keep a task list in a file.
- **`docs/runbooks/`** — how to do one objective. Progress goes to the td issue, not the runbook.
- **`docs/decisions.md`** — why. Read it before "fixing" a value that looks wrong.
- **This file** — durable facts and hazards.

**td in this repo — two things differ from the default.** The task database is **not** in the
repo: it lives on the workstation at `~/.local/share/td/karman`, and the gitignored `.td-root` file
points td at it, so SQLite never runs over SSHFS and nothing extra is written to the Pi. Because of
that, **run `td` from the repo root** (it does not find `.td-root` from a subdirectory), and **do
not use `td link`** on repo files — it refuses paths outside its root; the `Runbook:` line in the
issue description is the link. A workstation clone or another machine has no tasks until it gets
its own `.td-root`. **In mount mode, td runs `git status` in the current directory**, and on the
mount that scan follows the framework symlinks over the network. On 2026-11-19 two td calls hung
like this and Karman was unreachable for a while. Run td as
`GIT_DIR=/nonexistent GIT_CEILING_DIRECTORIES=/home timeout 20 td ...`: git fails at once, and td still
reads its database through `.td-root`. Issues labelled `pre-indx` are tied to hardware the INDX conversion removes;
close them at phase 3 (td-903a9e).

## Automation in this repo (`.claude/`)
- `.claude/settings.json` wires two project hooks (scripts in `tools/hooks/`, both mode-aware
  no-ops in a workstation clone): **guard-git** blocks git run on the mount, and
  **check-toolchange** re-runs the visualizer after any edit to a motion-affecting file and
  reports keep-out violations.
- The `work-system` plugin supplies two data-driven guards: **`.claude/protected-paths.txt`**
  blocks edits to the Klippain install (`config/`, `macros/`, `moonraker/`, `scripts/`,
  `klippain_config/`), and **`.claude/danger-commands.txt`** blocks the commands listed there. Run
  `/hooks` to review or disable.

## Reference docs (`docs/`)
`bed_fans_control.md` · `camera_streaming.md` · `custom_macros.md` · `thermal_expansion.md` ·
`decisions.md` (**why** things are set the way they are — read before "fixing" an odd-looking
value; add an entry when you make a non-obvious call) · `start_print_walkthrough.md` ·
`hardware_reference.md` (as-configured cutter, Blobifier and brush geometry, and the pin table) ·
`history.md` (completed work up to 2026-11-14, with how each was verified) ·
`pa_physics.md` (pressure advance from a strain-gauge sensor — the melt model, how a fit of it goes
wrong, what the sensor cannot measure, and the calibration protocol; code-level notes live in
`physics/README.md`) ·
**MMU:** `mmu_purge_volume.md` (how purge length is computed),
`mmu_slicer_setup.md` (OrcaSlicer checklist), `mmu_standalone_swap_plan.md` (standalone-swap runbook),
`mmu_can_bus.md` (ERB on CAN via the Leviathan's USB-to-CAN bridge — pinouts, wiring checks, flashing
Katapult/Klipper over CAN, recovery), `mmu_software_hh_vs_afc.md` (why Happy Hare and not AFC, and why
v4 next), `petg-unload-stall-investigation.md` (open: PETG gear stall on fast unload — mechanism,
mitigations, next test).
`issues.md` is the maintainer's raw symptom log; triaged items become td issues.
`docs/runbooks/` holds the per-objective runbooks (finished and cancelled ones in `done/`);
`NOTES.md` is the maintainer's scratchpad of hardware measurements.

## Git conventions
- **Conventional Commits**: `type: lowercase subject`, single line. Types in use: `feat`, `docs`, `tools`, `chore`, `fix`.
- **Ask before committing or pushing, then run it yourself — never hand the maintainer a command to type.** Propose the commit split and subjects, ask once (commit and push / commit only / leave), and on a yes run it **over SSH on the Pi**, since git must never run from the mount: `ssh ernst@192.168.1.240 'cd ~/printer_data/config && git add <files> && git commit -m "<subject>"'`, then `git push origin main` the same way. If the push is rejected the remote is ahead: stop and say so; do not force, and do not pull without asking.
- Pull strategy differs on purpose: workstation `pull.rebase true` (interactive), Pi `pull.ff only` (fail-safe for automation).

## Validating Klipper macros before pushing
Klipper macro logic isn't cheaply unit-testable on hardware, so validate offline first:
```
uv run tools/render_macro.py --selftest
```
`tools/render_macro.py` renders `[gcode_macro]`/`[delayed_gcode]` bodies through Klipper's real Jinja2 environment — single-brace `{ }` expressions (not `{{ }}`), `{% %}` statements, `jinja2.ext.do` — and self-tests the bed-fan state machine. It needs Python ≥3.11 with `jinja2`; the script carries a PEP 723 header, so `uv run` self-provisions it.

**Any change to toolhead motion (park positions, cut/purge/brush geometry, macros) must also pass:**
```
uv run tools/visualize_toolchange.py    # writes tools/toolchange_viz.html (gitignored)
```
It simulates the real macros with the live config values, draws the path over a bed map, and
auto-checks the keep-out zones above. Expect "clean" on all scenarios. Cheaper and safer than
re-jogging by hand — but it can't see HH's internal Python moves, which it marks "inferred".

⚠️ **After any Klipper update, reflash the ERB first and the Leviathan last** (`docs/mmu_can_bus.md` §4).
Both MCUs are on CAN through the Leviathan bridge, so updating the host alone leaves them mismatched,
and flashing the bridge drops `can0` (and the ERB with it). `sudo` needs a TTY: stop/start Klipper via
Moonraker (`/machine/services/stop|start?service=klipper`) from an agent shell.

There is **no** offline Klipper config linter — the authoritative check is `FIRMWARE_RESTART` on the Pi after deploy.

⚠️ **`FIRMWARE_RESTART` reloads `.cfg` files, but NOT Klipper `extras/*.py` modules** (e.g. the
BDPressure sensor, `bdpressure.py`, symlinked from `~/bd_pressure`). Klipper restarts inside the
same Python process, so `sys.modules` keeps the copy imported at boot. A patched module needs a
host restart: `ssh ernst@192.168.1.240 'sudo systemctl restart klipper'` or
`curl -X POST 'http://192.168.1.240:7125/machine/services/restart?service=klipper'`. When a `.py`
change adds a new config option, skipping this produces a *misleading* error blaming the config
file — `Option 'x' is not valid in section 'y'` — because the stale module never reads it.
See `docs/decisions.md` 2026-09-03.
