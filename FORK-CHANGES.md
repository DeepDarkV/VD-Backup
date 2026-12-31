# DeepDarkV fork of VD-Backup

Personal fork of [VD171/VD-Backup](https://github.com/VD171/VD-Backup) (base: upstream `main` at
`12b0c3d`, v1.30 / versionCode 103000). Changes on top of upstream:

## 1. Thermal governor: works on devices whose trip points are above the kernel's throttle ceiling

Original code read every `/sys/class/thermal/thermal_zone*/temp` and compared it against the zone's
`hot`/`critical` trip point (85 °C fallback when it has none). On the Xiaomi 17 (SM8850) that never
worked, for three reasons:

- virtual `cpu-hw-trip-0/1` zones (`temp` mirrors their 95000 trip, passive only) were judged against
  the 85 °C fallback → 111 % → "hot" forever (fixed in commit 1);
- once those were skipped, the real SoC zones all declare `hot` = 125 °C, but the kernel throttles at
  the 95 °C hardware trip, and readings ≥ 120 °C are filtered as sentinels — so the ratio could never
  reach the 100 % "hot" threshold (only "warm" at ≥ 112.5 °C), i.e. protection never fired during a
  real heavy run (CPU 67–70 °C, battery 45–46 °C, load 10, no pause);
- the battery sensors (`battery`, `batt_temp`) read 30–46 °C and were dropped by the `< 60 °C` floor
  meant for SoC sensors.

Fix: `thermal_level()` (worker.sh) and `sched_too_hot()` (helper.sh) now:

- pass 1 reads the hardware throttle ceiling from the virtual `*trip*` zones (95000 here);
- pass 2 still skips `*trip*` zones as sensors, but clamps each real zone's limit to that ceiling
  (CPU/GPU warn at 90 % = 85.5 °C, pause at 95 °C);
- the battery sensors (exact `battery` / `batt_temp` types) get a fixed 45 °C limit (`vbat` is
  millivolts and `batt_therm` is a board NTC — both excluded);
- everything else unchanged: hot/critical trip or 85 °C fallback, 90 % warm / 100 % hot, upstream
  sentinel filters (≥ 120 °C, < 60 °C for SoC zones).

## 2. Local-first batches when "Keep a local copy" is on

With the WebUI setting **"Keep a local copy when a backup goes to a destination"**
(`config.json: .local_copy = true`) a batch backup previously interleaved build and upload per app:
build app 1 → upload app 1 (a slow remote upload blocks everything) → build app 2 → ...

Now, for batch backups (`backup-batch`, including scheduled/auto batches) where `.local_copy` is on and
the backup goes to a destination handled by `transfer_full` (rclone, Telegram, Google Drive, or a local
destination path other than the default store), the engine runs in two phases:

1. **Phase 1 — local backup first.** Every selected app is built, verified and sealed in the local store
   (`/sdcard/VDBackup/<pkg>/<ts>_vc`) exactly as before, minus the transfer. Its `pkg`, `dest`, `ts`
   and `vc` are queued in `staging/btq.<opid>`.
2. **Phase 2 — transfer.** Once every app is safely on local storage, the queue is uploaded to the
   destination one by one (`transfer_full`, with the same rclone/telegram/gdrive/local branches,
   progress, verify-seal and one transient retry as before). a failed upload keeps the local copy and is
   still tallied as a failed app (`ERR_TRANSFER` etc.), so the batch result names what did not upload.

Single (non-batch) backups and path/special backups already build locally before transferring and are
unchanged. With `.local_copy` off the previous streaming behaviour (build in a private staging dir →
upload → drop) is unchanged.

Progress during phase 2 reuses the batch `n/of` fields for the transfer queue (k of N queued backups).

## Fork hygiene

- `module/module.prop`: version `v1.30-ddv6`, fork description, `updateJson` removed so the upstream
  auto-update feed cannot silently replace the fork's scripts.
- Files touched: `module/scripts/worker.sh`, `module/scripts/helper.sh`, `module/module.prop`,
  `FORK-CHANGES.md`.

## 3. Skip unchanged apps in full backup batches

A batch full backup now skips an app whose data is identical to its newest local full backup
(`skip_unchanged`, default on; WebUI toggle in Settings, config key `.skip_unchanged`).

- `stamp_app()` (worker.sh) hashes what a full backup would capture: the items list, versionCode /
  versionName, `stat(name|size|mtime|inode)` of every file under the selected data paths (same
  `lib` / `no_backup` / `cache` / `code_cache` prunes the archive step uses for `data` and `data_de`)
  and of the APK files.
- After a full backup finishes (verify + seal) the stamp is written to `<backup dir>/.stamp`.
  Before starting a full backup in a batch, the newest local backup dir with a `.stamp` is compared:
  equal → the app is skipped (`ERR_UNCHANGED`, counted as skipped, not failed; no new backup, no
  prune) instead of re-packed and re-uploaded.
- Only applies to batch full backups that keep a local copy (`remote_only` false), where `.stamp`
  lives; single manual backups, differential/snapshot/mirror modes and remote-only streaming are
  unchanged. Upgrading: backups made before this change have no `.stamp`, so each app is backed up
  once more to seed it.

## 4. Remote checksum seal: honest audit note

`rclone_check_seal()` matched rclone's "no common hash" notice case-sensitively (rclone prints
"No common hash found"), so on hashless backends such as WebDAV the skipped-hash path never logged
anything. The match is now case-folded, and:

- no common hash + rc 0 (size-only comparison passed) → `audit "verify seal: remote has no hash, size-only match <pkg>"`
  (it does NOT claim the content was compared);
- hashed comparison passed → `audit "verify seal ok <pkg>"`;
- any real difference (rc ≠ 0) is still a failure and drops the remote copy (`ERR_VERIFY`).

## 5. Destinations: testing a new restic repo initializes it first

`dest-test` for a `restic` destination used to run `restic snapshots` only, so a freshly added
destination whose repository does not exist yet failed with `ERR_DEST_PATH` ("Nothing was found at
this address") even though the engine's first snapshot run (`do_snapshot`) would create the repo
itself (`restic snapshots || restic init`).

Now: when `snapshots` fails with "repository does not exist", the test runs `restic init` once
(recorded in the audit log as `op dest-test ... restic repository initialized`), re-runs `snapshots`
to confirm connectivity, and answers `{"reachable":true,"initialized":true}`. A repo that already
exists answers `{"reachable":true}` as before; any other failure still goes through `dest_fail`.
The WebUI shows the result in its own alert dialog (`modalAlert`): `dest_ok` ("reachable") or, when it
was just initialized, `dest_ok_init` ("repository was not initialized; initialized it now - reachable").
(The toast used first does not show in the WebUI webview.)

## 6. Scheduler constraints enforced for the whole run + plain restic check (ddv7)

- `helper.sh` now passes each scheduled job's constraints to the worker with the batch args
  (`.gates={require_wifi,require_charging,min_battery}`, `.job_id`), and stamps `last_run`
  *before* the worker starts (no race with a worker re-arming the job).
- `worker.sh` `backup_batch` re-checks the constraints for the whole run: before each app and
  every 5 s while an item runs (`gate_why`). If any stops holding (Wi-Fi gone, charger unplugged,
  battery below min_battery) the running item is interrupted cleanly (SIGINT tree — the item
  subshell traps INT so restic really gets it, waits up to 15 s, then SIGKILL; a best-effort
  `restic unlock` runs afterwards) and the batch stops with `ERR_GATE`, never continuing on
  mobile data or battery. The job is re-armed (`last_run=0`) so the next scheduler tick re-fires
  it once the constraints hold again; on that re-run apps that already have a snapshot from the
  current local day are skipped (`batch_skip_done`), so only what is left is done.
  Manual / non-scheduled batches have no `.gates` → unchanged.
- Snapshot verify: `restic check --read-data-subset=5%` → plain `restic check`. The old flag
  downloaded 5 % of the WHOLE repo (~1 GiB on a 21 GiB repo) after EVERY app backup; the plain
  check (index + trees, no data read) is still run after each snapshot, data read-back can be
  done manually.

## 7. Self-hosted VDLU feed on our own fork (v1.30-ddv7)

- The feed (`manifest.json` + `blobs/`) is published on the `vdlu-feed` orphan branch of this fork
  (`DeepDarkV/VD-Backup`) and fetched from
  `https://raw.githubusercontent.com/DeepDarkV/VD-Backup/vdlu-feed` (the repo is public so the device
  can fetch it anonymously; the feed carries only the module tree of the tagged release).
- Signing: ed25519 key `ddv-feed`, public half embarked raw (32 B) as `module/vdlu/keyring/ddv-feed.pub`.
  The private key is kept off the repo and off every device. `module/vdlu/config.default` now carries
  `source=https://raw.githubusercontent.com/DeepDarkV/VD-Backup/vdlu-feed` and `key_id=ddv-feed`; the
  upstream `vd-2026.pub` stays in the keyring, but only `ddv-feed` is allowed to sign a module update
  (key_id allowlist).
- Feed build: `producer/vdlu-pack module/ out vdbackup <versionCode> --version-name <name> --channel stable`
  then `producer/vdlu-sign out/manifest.json ddv-feed.pem ddv-feed`; publish `out/{manifest.json,blobs/,manifests/}`
  to the `vdlu-feed` branch.

