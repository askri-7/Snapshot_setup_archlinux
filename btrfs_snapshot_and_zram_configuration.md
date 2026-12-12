# Btrfs, Snapper & zram Configuration (Arch Linux)

This document describes the Btrfs, Snapper, GRUB (`grub-btrfs`) and zram configuration of this Arch Linux system, and what the lag investigation of December 2026 found. It reconciles the earlier setup notes ([Arch Linux_  Snapper Setup Guide.md](./Arch%20Linux_%20%20Snapper%20Setup%20Guide.md) and [zram_swap_and_subvolume_architecture.md](./zram_swap_and_subvolume_architecture.md)) with the measurements in [Arch Linux Lag Investigation Report (Btrfs).md](./Arch%20Linux%20Lag%20Investigation%20Report%20(Btrfs).md).

How to read it: **measured** means a number taken from this machine during the investigation. **Reported** means it was written in an earlier version of this file and was not re-checked when this version was written.

---

## 1. What caused the hangs, and what did not

### The measured cause: Btrfs quotas (qgroups)

Btrfs transaction commits stalled for up to **166.5 seconds**, with an average of about 1,475 ms. Quotas (qgroups) were enabled. A qgroup is a ledger of how much space each subvolume and snapshot uses, and Btrfs cannot finish a commit until the ledger is correct. With about 57 snapshots and about 3.3 million files, the ledger work made every commit slow. After `btrfs quota disable /`, commits averaged 26 to 36 ms with a worst case under 1 second (see section 8). This is the only cause with a before and after measurement.

### Contributing factors and cleanups

These are good practice and they reduce metadata and write churn, but none of them has its own before and after measurement:

1. **Keep the snapshot count small.** Snapshots share metadata, so a snapshot itself is cheap. The cost comes from churn: while a snapshot exists, every changed or deleted file keeps its old version pinned, so a long list of snapshots over a busy filesystem keeps metadata and space in use. Metadata reached 7.35 GiB used (about 20 GiB on disk, stored twice) before cleanup.
2. **Put big, constantly rewritten files (VM disks) in NOCOW (`+C`) subvolumes.** Copy-on-write fragments `.vmdk` and `.qcow2` images heavily.
3. **Limit tiny-file bloat.** Unused icon packs (hundreds of thousands of files), a full Trash (419,000 files) and an uncapped journal all add metadata and write work.
4. **Fix noisy services.** `ollama.service` crash-looped 2,792 times (permission denied on `/usr/share/ollama/.ollama`), and `warp-svc` writes about 90% of new journal lines at debug level.

### What was not the cause

zram and swap are not part of the problem. zram sits at 0 B used on 31 GiB of RAM, and memory pressure reads 0.00. Section 6 describes the zram setup as a sound configuration, not as a lag fix.

### Still unexplained

After the fix, a second agent measured about 184 s of full I/O pressure over 5 h 15 min, while commits added only about 8 s of that time. So **some short I/O stalls remain, and they are not caused by transaction commits.** Suspects (guesses until a logger catches a spike): the SSD (a DRAM-less QLC model) under write bursts, and heavy `discard=async` activity. Do not change `fstab`, `vm.dirty_*` or the I/O scheduler until the loggers in `~/lag-logs/` show a correlation with a real lag.

---

## 2. Partition and subvolume architecture

### Partition layout (`/dev/nvme0n1`)

| Partition | Filesystem | Mount point | Purpose |
| --- | --- | --- | --- |
| `/dev/nvme0n1p1` | `FAT32` (`vfat`) | `/efi` | EFI System Partition (`UUID=3C96-B0C4`). Mounted at `/efi`, not `/boot`, so `/boot` stays inside the Btrfs `@` subvolume and is included in root snapshots. |
| `/dev/nvme0n1p2` | `btrfs` | `/` (subvolumes) | Main Btrfs partition (`UUID=029ab940-7518-4b9b-be2b-186b36ec1b80`). |

When `/boot` lives inside `@`, rolling back a root snapshot also restores the matching kernel and `initramfs` images.

### Subvolume layout

| Subvolume | Mount point | Snapshots | CoW | Purpose |
| --- | --- | --- | --- | --- |
| `@` | `/` | Yes (`/.snapshots`, Snapper `root`) | Yes | Root OS (`/usr`, `/etc`, `/boot`, `/var/lib` and so on) |
| `@home` | `/home` | **None currently**, timeline is off | Yes | User files, isolated from root rollbacks |
| `@pkg` | `/var/cache/pacman/pkg` | No | Yes | Pacman package cache |
| `@log` | `/var/log` | No | Yes | System logs |
| `@images` | `/var/lib/libvirt/images` | No | **No (`+C`)** | libvirt VM disks (currently empty) |
| `~/vmware` (nested subvolume) | `~/vmware` | Skipped, because snapshots do not descend into nested subvolumes | **No (`+C`)** | VMware VM disks (77.47 GiB, migrated from CoW) |

### Data inside `@` that root snapshots capture

Anything not split into its own subvolume is part of `@`. The investigation found these there:

- `/var/lib/containerd` (Docker image layers): about **1 million files**
- `/usr/share/icons`: 1.36 million files before cleanup, 685k after removing Tela
- PostgreSQL and other service data under `/var/lib`

If Docker keeps churning, consider a separate subvolume for `/var/lib/containerd`, so root snapshots do not pin it.

### Creating a NOCOW (`+C`) subvolume safely

`chattr +C` only affects files created after the flag is set, so it must be set on an empty directory before data is copied in. Copying with plain `cp -a` on Btrfs can create CoW reflinks, which defeats `+C`, so pass `--reflink=never`:

```bash
btrfs subvolume create /path/to/nocow-subvol
chattr +C /path/to/nocow-subvol
cp -a --reflink=never /path/to/old-data/. /path/to/nocow-subvol/
lsattr /path/to/nocow-subvol   # Confirm the C flag on the files
diff -rq /path/to/old-data /path/to/nocow-subvol && echo identical
```

Because a Btrfs snapshot does not include nested subvolumes, a VM folder created as its own subvolume is also skipped by snapshots of its parent.

---

## 3. `/etc/fstab` and Btrfs mount options

Active Btrfs options (reported, and the `/` entry was also confirmed by `findmnt` during the investigation):

```fstab
# /dev/nvme0n1p2 (Btrfs)
UUID=029ab940-7518-4b9b-be2b-186b36ec1b80  /                        btrfs  rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvol=/@       0 0
UUID=029ab940-7518-4b9b-be2b-186b36ec1b80  /home                    btrfs  rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvol=/@home   0 0
UUID=029ab940-7518-4b9b-be2b-186b36ec1b80  /var/cache/pacman/pkg    btrfs  rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvol=/@pkg    0 0
UUID=029ab940-7518-4b9b-be2b-186b36ec1b80  /var/lib/libvirt/images  btrfs  rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvol=/@images 0 0
UUID=029ab940-7518-4b9b-be2b-186b36ec1b80  /var/log                 btrfs  rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2,subvol=/@log    0 0

# /dev/nvme0n1p1 (EFI)
UUID=3C96-B0C4                             /efi                     vfat   rw,relatime,fmask=0022,dmask=0022,codepage=437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro  0 2
```

### Mount option notes

- **`compress=zstd:3`**: compression is active. `compsize` measured 34% on `/home` and 31% on `/` for compressible data.
- **`space_cache=v2`**: uses the free space tree.
- **`discard=async`**: asynchronous TRIM. With it enabled, `fstrim.timer` is kept disabled, so discard work is not duplicated. Whether `discard=async` contributes to the small remaining stalls is unproven (section 1).
- **`relatime` vs `noatime`**: the system uses `relatime`. Changing the Btrfs lines to `noatime` is an optional, low-risk improvement that stops access-time writes on reads. **It is not applied yet.** Back up first with `sudo cp /etc/fstab /etc/fstab.bak`, because a typo in `fstab` can stop the boot.

Kernel Btrfs features reported on this filesystem: `block_group_tree`, `compress_zstd`, `extended_iref`, `free_space_tree`, `no_holes`, `skinny_metadata`, `verity`.

---

## 4. Btrfs quotas (qgroups): keep them disabled

Do not enable quotas on a desktop with Snapper snapshots unless you really need per-subvolume space limits.

```bash
sudo btrfs quota disable /
sudo btrfs qgroup show /
# Expected output: ERROR: quotas not enabled
```

### Correction to earlier notes

The older note [zram_swap_and_subvolume_architecture.md](./zram_swap_and_subvolume_architecture.md) used `sudo btrfs qgroup show -r /` to measure snapshot sizes. That command only works with quotas on, and it is a likely way quotas were turned on (not confirmed). With quotas off, `ERROR: quotas not enabled` is the healthy answer. Use these instead:

```bash
sudo btrfs filesystem df /
sudo btrfs filesystem usage /
sudo btrfs filesystem du -s / /home /var/log /var/cache/pacman/pkg
sudo compsize -x /
```

`du` gives wrong sizes on Btrfs (shared snapshot data is counted wrongly), but `du --inodes` is fine for counting files.

---

## 5. Snapper, bootloader and indexing

### Installed stack

- `snapper` and `snap-pac` (automatic pre and post snapshots around `pacman` transactions)
- `grub-btrfs` and `inotify-tools` (regenerates GRUB snapshot entries)
- `btrfs-assistant` (optional GUI, which needs a running polkit agent to ask for the root password)

### Snapper retention limits

Earlier notes used `NUMBER_LIMIT="50"` with an hourly timeline, which accumulated 57 to 58 root snapshots. The current `root` config:

```ini
# /etc/snapper/configs/root
NUMBER_LIMIT="10"
NUMBER_LIMIT_IMPORTANT="5"
BACKGROUND_COMPARISON="no"
TIMELINE_LIMIT_HOURLY="0"
TIMELINE_LIMIT_DAILY="2"
TIMELINE_LIMIT_MONTHLY="2"
TIMELINE_LIMIT_YEARLY="2"
QGROUP=""
```

- **Timeline on `root`:** `TIMELINE_CREATE` was still `yes` while the hourly limit is 0, which makes a snapshot every hour and deletes it again. Set `TIMELINE_CREATE="no"` and rely on `snap-pac` for update restore points.
- **Timeline on `home`:** `TIMELINE_CREATE="no"` (confirmed), limits 10 and 5, and no `home` snapshots exist. A `home` snapshot only appears if you create one by hand: `snapper -c home create --description "before cleanup"`. Snapshots live on the same SSD, so they are not a backup.
- **Quota-based limits:** `SPACE_LIMIT` needs quotas and does nothing while they are off. `FREE_LIMIT` should still work without quotas, but I could not fully confirm it. Cleanup is controlled by `NUMBER_LIMIT` and `NUMBER_LIMIT_IMPORTANT`:

```bash
sudo snapper -c root cleanup number
sudo btrfs subvolume sync /
```

### Systemd units

```bash
sudo systemctl enable --now snapper-cleanup.timer
sudo systemctl enable --now grub-btrfsd
```

`snapper-timeline.timer` can stay enabled, but with `TIMELINE_CREATE="no"` in both configs it creates nothing, so it is optional.

### Read-only snapshot booting (`/etc/mkinitcpio.conf`, reported)

`grub-btrfs-overlayfs` at the end of `HOOKS` makes a read-only snapshot boot with a writable overlay in RAM:

```ini
MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)
HOOKS=(base udev autodetect microcode modconf  keyboard keymap consolefont block filesystems fsck grub-btrfs-overlayfs)
```

After editing, regenerate with `sudo mkinitcpio -P`.

### Exclude `.snapshots` from `updatedb` (`/etc/updatedb.conf`, reported)

```ini
PRUNENAMES = ".git .hg .svn .snapshots"
```

---

## 6. zram swap and kernel memory

zram and `zswap` are sound configuration choices. They were not a cause of the hangs.

### `systemd-zram-generator` (`/etc/systemd/zram-generator.conf`)

```ini
[zram0]
zram-size = 8192
compression-algorithm = zstd
```

- `zram-size = 8192` is read as MiB, so 8 GiB of **uncompressed** capacity. Use a plain integer or an expression such as `ram / 4`, not `8G`.
- zram takes RAM only as pages are swapped in, usually at a 2:1 to 4:1 compression ratio with `zstd`.
- Measured: 8 GiB swap, **0 B used**, with 22 GiB of RAM available.

Apply changes (a generator is re-run by `daemon-reload`):

```bash
sudo systemctl daemon-reload
sudo systemctl restart systemd-zram-setup@zram0.service
zramctl
```

### Disable `zswap` (`/etc/default/grub`, reported)

`zswap` is a compressed cache in front of swap. If it is on together with zram, it intercepts pages before they reach zram. Disable it on the kernel command line:

```ini
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nvidia-drm.modeset=1 nvidia-drm.fbdev=1"
GRUB_CMDLINE_LINUX="zswap.enabled=0 rootfstype=btrfs"
```

Regenerate with `sudo grub-mkconfig -o /boot/grub/grub.cfg`. Check the live state:

```bash
cat /sys/module/zswap/parameters/enabled   # N means disabled
```

### `vm.page-cluster` and `vm.swappiness` (live values)

- `vm.page-cluster` is **0**, which suits zram (no read-ahead, because compressed RAM pages have no seek penalty).
- `vm.swappiness` is **60**, the kernel default. `/etc/sysctl.d/` has no override file. **The older note claiming 10 was not applied on this system.**

With 31 GiB of RAM and zram at 0 B used, either value behaves the same in practice. To make 10 permanent:

```bash
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
```

---

## 7. Metadata and log hygiene

1. **Journald size cap** (`/etc/systemd/journald.conf.d/size.conf`):
   ```ini
   [Journal]
   SystemMaxUse=300M
   ```
   Apply it and trim existing logs. The vacuum only removes archived files, so rotate first:
   ```bash
   sudo systemctl restart systemd-journald
   sudo journalctl --rotate
   sudo journalctl --vacuum-size=300M
   ```
2. **Stop unused icon packs from installing and remove the existing ones.** `NoExtract` only affects future installs:
   ```ini
   # /etc/pacman.conf, under [options]
   NoExtract   = usr/share/icons/rose-pine*
   ```
   ```bash
   sudo rm -rf /usr/share/icons/rose-pine-icons /usr/share/icons/rose-pine-moon-icons /usr/share/icons/rose-pine-dawn-icons
   ```
   The GTK themes in the same package stay. Papirus-Dark is the icon theme in use.
3. **Fix the noisy services.** `ollama.service`: either disable it (`sudo systemctl disable --now ollama.service`) or fix the ownership of `/usr/share/ollama`, which was created as root. `warp-svc`: raise its log level or disable it if Cloudflare WARP is not used daily.
4. **Prune snapshots before any metadata balance.** After deleting snapshots, wait for the background deletion with `sudo btrfs subvolume sync /`. Only then, if metadata is fragmented and the machine is idle:
   ```bash
   sudo btrfs balance start -musage=50 /
   ```
5. **Metadata stays large (about 6.9 GiB used) with about 3.3 million files**, 2.45 million of them stored inline in the metadata. This is normal bookkeeping and not a leak. It drops further once old snapshots that still reference deleted files are gone.

---

## 8. Verification and measured results

### Before and after

| Metric | Before (lagging) | After (investigation report) | Live check (reported) |
| --- | --- | --- | --- |
| Average Btrfs commit | about 1,475 ms (873 commits) | about 34 ms (97 commits) | about 36.4 ms (73 commits) |
| Worst `max_commit_ms` | **166,517 ms** | 348 ms | 214 ms |
| Quotas (qgroups) | Enabled | Disabled | Disabled |
| I/O pressure (`avg10`) | not measured | 0.28 | 0.00 |
| Memory and CPU pressure (`avg10`) | not measured | 0.00 | 0.00 |
| zram | 4 GiB | 8 GiB `zstd` | 8 GiB `zstd`, 0 B used |
| `zswap` | n/a | n/a | `N` |
| Free space | 146 GiB | 213 GiB | n/a |
| SSD wear | not measured | 7%, spare 100% | n/a |

A second agent measured an average commit of 26.4 ms and a worst of 804 ms over 659 commits. The `commit_stats` counters reset at every reboot, so compare readings from the same boot.

### Quick health-check commands

```bash
# 1. Commit health (healthy: average under 100 ms, max under about 1000 ms)
cat /sys/fs/btrfs/*/commit_stats

# 2. Quotas stay off (expected: ERROR: quotas not enabled)
sudo btrfs qgroup show /

# 3. Pressure: I/O, memory, CPU
grep -H . /proc/pressure/io /proc/pressure/memory /proc/pressure/cpu

# 4. Blocked tasks in the kernel log
sudo dmesg -T | grep -i -E 'blocked for more than|hung task' | tail -5

# 5. zram, zswap, sysctl
zramctl
free -h
cat /sys/module/zswap/parameters/enabled
sysctl vm.swappiness vm.page-cluster

# 6. Snapper and GRUB services
systemctl is-enabled snapper-timeline.timer snapper-cleanup.timer grub-btrfsd fstrim.timer

# 7. SSD health
sudo smartctl -a /dev/nvme0n1 | grep -E 'Percentage Used|Data Units Written|Available Spare'
```

If the Btrfs numbers look good but the PC still lags, the cause is elsewhere (GPU driver, temperature, one application). During a real freeze, capture the blocked tasks:

```bash
echo w | sudo tee /proc/sysrq-trigger
sudo dmesg -T | tail -80
```

One blocked `systemd-journal` task caught at a random moment is normal. Many tasks stuck for over 120 seconds is a real hang.
