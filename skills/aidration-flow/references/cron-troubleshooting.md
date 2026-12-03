# Cron troubleshooting

When a cron job fails with `GatewayRPCError: invalid_params` and `cwd` in the detail:

1. Verify the worktree directory exists and is accessible (`search_files(target='files')` on the path, or `read_file` on `/etc/fstab`).
2. Check if the cron's prompt requires `git reset --hard` or other destructive commands (they are refused by the approval guard); replace with `git fetch && git checkout --detach origin/main` if so.
3. Confirm the cron timer runs frequently enough to recover from mount failures (e.g., `OnUnitActiveSec=2min` for the DATA drive). See `~/.config/systemd/user/data-drive-mount.*` for the pattern.
4. Restart the timer if you change it: `systemctl --user daemon-reload && systemctl --user restart data-drive-mount.timer`.

**Pitfall:** do not trust the cron job's error message alone. If the failure is `cwd must be an absolute path to an existing directory`, the root cause is almost always that the mount hasn't happened yet or the mountpoint was never created. Check the mount state first.

## DATA drive specific

The DATA drive (`/run/media/rightguy/DATA`) is a permanent `/etc/fstab` entry (`UUID=68f07aec-c744-429f-bbd6-2c9ac2117453`). To ensure it mounts quickly after boot:

- **fstab**: includes `nofail,x-systemd.device-timeout=15` so a lost drive doesn't block boot.
- **systemd timer**: `data-drive-mount.timer` runs every 2 minutes to remount if needed.
- **systemd service**: `data-drive-mount.service` runs `~/.hermes/scripts/ensure-data-mount.sh`, which uses `sudo -n mount` to mount via fstab (never `udisksctl` or `mkdir` the mountpoint first — that pattern caused DATA1 on 2026-12-01).

The script never creates the mountpoint, never uses `udisksctl`, and never runs without `sudo -n`. This prevents tmpfs fallback when the drive is missing or the directory is created before the drive appears.
