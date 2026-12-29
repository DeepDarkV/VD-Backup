# DeepDarkV fork of VD-Backup

Personal fork of [VD171/VD-Backup](https://github.com/VD171/VD-Backup) (base: upstream `main` at
`12b0c3d`, v1.30 / versionCode 103000). Changes on top of upstream:

## 1. Thermal governor: ignore virtual threshold zones

`module/scripts/worker.sh` (`thermal_level`) and `module/scripts/helper.sh` (`sched_too_hot`) read every
`/sys/class/thermal/thermal_zone*/temp` and compare it against the zone's `hot`/`critical` trip (or a
85 °C fallback). Devices whose kernel exposes the Qualcomm threshold zones `cpu-hw-trip-0/1`
(`type=cpu-hw-trip-0`, only a `passive` trip at 95000, and `temp` permanently reads 95000 — the limit
itself, not a sensor) were read as 95000/85000 = 111 % → `hot` forever. Every batch backup paused with
"thermal: HOT, pausing batch to cool", even at 40 °C battery / 60 °C CPU.

Fix: skip zones whose `type` contains `trip` (virtual threshold zones, not sensors). Real zones keep the
original 90 % / 100 % thresholds and the passive-only 85 °C fallback unchanged.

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

- `module/module.prop`: version `v1.30-ddv1`, fork description, `updateJson` removed so the upstream
  auto-update feed cannot silently replace the fork's scripts.
- Files touched: `module/scripts/worker.sh`, `module/scripts/helper.sh`, `module/module.prop`,
  `FORK-CHANGES.md`.
