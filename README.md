# backuppi

Simple CLI backup tool over SSH/SCP.

## Install

```bash
chmod +x ./backuppi
# optional: put it on PATH
sudo ln -sf "$(pwd)/backuppi" /usr/local/bin/backuppi
```

Requires: `python3`, `ssh`, `scp`, and `tar` on local machine. Remote server needs `ssh` access and writable home directory. For best compression, install `zstd` (preferred) or `xz`.

## Usage

First-time setup (interactive):

```bash
backuppi init
```

It will ask for:
- server username and IP/hostname
- SSH key path (`.pem` or private key; permissions are verified before accepting)
- backup paths (comma-separated, e.g. `~/.ssh,~/Projects`)
- backup time (taken automatically from the system clock)
- frequency (`1: daily`, `2: weekly`, `3: monthly`)

Then it shows the config for confirmation, saves it to `~/.config/backuppi/config.json`, and can install a cron job.

### Commands

- `backuppi` - show help/config (runs init if no config)
- `backuppi init` - configure/reconfigure
- `backuppi show` - show current configuration
- `backuppi run` - run a backup now
- `backuppi list` - list backups stored on server
- `backuppi dump <name[,name2]|all>` - download & decompress backup(s) to `~/backuppi-dumped`
- `backuppi set-server` - change username/IP and SSH key
- `backuppi set-key` - change SSH key path (`.pem`/private key, permissions verified)
- `backuppi set-paths` - change backup paths
- `backuppi set-schedule` - change time/frequency
- `backuppi schedule` - install/update cron job from config
- `backuppi test` - test SSH connection

## Backup format

Each backup is named:

`backuppi-dd-mm-yyyy-hh-mm-N`

(`N` is the backup number; time uses a filename-safe format). Files/folders are collected into that folder, compressed (`.tar.zst` preferred, then `.tar.xz`, then `.tar.gz`), and uploaded to `~/backuppi/` on the server (created if missing).

## Restore / dump

```bash
backuppi list
backuppi dump backuppi-28-12-2026-02-30-1.tar.zst
backuppi dump all
```

Dumped backups are decompressed into `~/backuppi-dumped/`.
