# 💾 Memory, Swap & Subvolume Architecture (corrected)

Last verified: 12 December 2026, after the lag investigation.

This note covers three things: how compressed swap (zram) works on this Arch install, why the Btrfs subvolumes are split the way they are, and what really caused the "swollen" system and the hangs. The first version of this note blamed snapshot count and a small zram. The investigation showed the real cause was different (see Part 3), so the wrong parts are fixed here and marked.

---

## Part 1: zram, Swap, and zswap

### What is swap?

Swap is space the kernel uses as overflow when RAM fills up. It moves the least-used memory pages there. On a hard drive it is painfully slow. On an SSD it is better but still wears the drive. This system has **no disk swap**. It uses zram.

### What is zram?

zram creates a compressed block device **inside RAM**. Idle pages are compressed (here with `zstd`) and kept there. Compression ratios of 2:1 to 4:1 are common, so 8 GB of swapped data can take 2 to 4 GB of physical RAM.

zram does not reserve RAM up front. It starts at zero and grows only when pages are swapped in. `zram-size` is the maximum *uncompressed* data it accepts, not the RAM it uses.

### What is zswap, and why it conflicts

zswap is a compressed cache in front of a real swap device. If it is enabled together with zram, it intercepts pages before they reach zram, so zram sees almost nothing. The Arch Wiki recommends disabling zswap when using zram. Check it with:

```bash
cat /sys/module/zswap/parameters/enabled
```

`N` means disabled, which is what you want.

| Feature | zram | zswap | Disk swap |
|---------|------|-------|-----------|
| Location | In RAM | In RAM (cache) | On disk |
| Compression | Yes | Yes | No |
| Needs a partition | No | No | Yes |
| Conflicts with zram | N/A | **Yes** | No |
| Speed | Fastest | Fast | Slow |

### Current zram config

Provided by `systemd-zram-generator`, in `/etc/systemd/zram-generator.conf`:

```ini
[zram0]
zram-size = 8192
compression-algorithm = zstd
```

- `zram-size = 8192` is read as MiB, so **8 GiB** of uncompressed capacity. Use a plain number (or an expression like `ram / 4`), not `8G`.
- `compression-algorithm = zstd` selects zstd.

After editing, apply it (a generator is re-run by `daemon-reload`):

```bash
sudo systemctl daemon-reload
sudo systemctl restart systemd-zram-setup@zram0.service
zramctl
free -h
```

### Swappiness

`vm.swappiness` controls how eager the kernel is to swap (range 0 to 200). The value here is **10**, because 32 GB of RAM means swap should be a last resort:

```bash
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system
```

### Measured on this machine

- RAM is 31 GiB, with about 22 GiB available even with a browser open.
- zram shows **0 B used** and memory pressure (`/proc/pressure/memory`) reads 0.00.
- Conclusion: **swap and memory were never the cause of the hangs.** An unused zram is the healthy state here. If it ever fills, find the process with the "swap consumers" command in the quick reference.

---

## Part 2: Subvolume Architecture

### Why split into subvolumes?

With one flat filesystem, a snapshot of `/` is all or nothing. Separate subvolumes let each part be snapshotted, rolled back, or excluded on its own.

A key rule: **a snapshot does not include nested subvolumes or other subvolumes.** A root snapshot does not contain `/home`, and a snapshot of `@home` does not contain a subvolume created inside it.

### The layout

The Btrfs filesystem is `/dev/nvme0n1p2` (label `ARCH`), mounted with `compress=zstd:3,ssd,discard=async,space_cache=v2,relatime`:

| Subvolume | Mount point | Purpose | Snapshotted? |
|-----------|-------------|---------|--------------|
| `@` | `/` | System files | Yes, by `snapper -c root` |
| `@home` | `/home` | User data | Config exists, but **no snapshots currently** |
| `@images` | `/var/lib/libvirt/images` | libvirt VM disks (NOCOW, currently empty) | No |
| `@log` | `/var/log` | Logs | No |
| `@pkg` | `/var/cache/pacman/pkg` | Pacman cache | No |

Nested subvolumes:

| Subvolume | Purpose |
|-----------|---------|
| `@/.snapshots/...` | Root snapshots (managed by Snapper) |
| `@home/.snapshots/...` | Home snapshots (none right now) |
| `var/lib/portables`, `var/lib/machines` | Created by systemd |
| `usr/share/ollama` | Ollama models (see the note on permissions below) |
| `@home/karappo/Pictures/Wallpapers` | Wallpapers |
| `@home/karappo/vmware` | **VMware VMs, NOCOW** (created during the investigation, about 77 GiB) |

### Things that live inside `@` and get captured by root snapshots

Anything not split out is part of `@`. The investigation found these there:

- `/var/lib/containerd` (Docker images): about **1 million files**
- `/usr/share/icons`: icon themes, which had reached 1.36 million files before cleanup
- PostgreSQL data and other service data under `/var/lib`

Every change to these keeps old data pinned while a root snapshot exists. If they keep churning, consider giving `/var/lib/containerd` its own subvolume.

### Ollama permission note

`/usr/share/ollama` is a subvolume made as root. If it stays owned by root, the `ollama` service cannot write to it, and it crash-looped (2,792 restarts, `mkdir /usr/share/ollama/.ollama: permission denied`). This is an inference from the error, so verify before changing anything:

```bash
ls -ld /usr/share/ollama
sudo chown ollama:ollama /usr/share/ollama
```

### Snapper: current policy

Root (`/etc/snapper/configs/root`):

| Setting | Value |
|---------|-------|
| `NUMBER_LIMIT` / `NUMBER_LIMIT_IMPORTANT` | 10 / 5 |
| `BACKGROUND_COMPARISON` | no |
| `TIMELINE_LIMIT_HOURLY` | 0 |
| `TIMELINE_LIMIT_DAILY / MONTHLY / YEARLY` | 2 / 2 / 2 |
| `QGROUP` | empty (quotas are off) |
| `TIMELINE_CREATE` | still `yes`. With hourly limit 0 this makes an hourly snapshot and deletes it again, so consider setting it to `no` |

Home: **no snapshots exist.** Check `/etc/snapper/configs/home` before leaving timeline snapshots on, because hourly snapshots of `/home` (browser profile, caches, `node_modules`) are exactly the churn that bloats metadata.

```bash
snapper -c root list
snapper -c home list
systemctl status snapper-cleanup.timer snapper-timeline.timer
```

### The EFI partition

`/efi` is a separate FAT32 partition (`/dev/nvme0n1p1`). Snapshots do not cover it, so after a rollback the boot files may belong to a newer kernel. Keep a way to reinstall the bootloader.

### Checking the layout (without quotas)

```bash
sudo btrfs subvolume list /
sudo btrfs filesystem usage /
sudo btrfs filesystem du -s / /home /var/log /var/cache/pacman/pkg
sudo compsize -x /home
```

`du` is unreliable for sizes on Btrfs because shared snapshot data is counted wrongly. Use `btrfs filesystem du` or `compsize`. `du --inodes` is fine for counting files.

---

## Part 3: What actually caused the "swollen" system and the hangs

### What the first version of this note got wrong

1. **"58 snapshots duplicated the inode tree 58 times" was wrong.** Btrfs snapshots share metadata. A new snapshot costs almost nothing. The cost grows as the live system changes, because every changed file keeps its old version pinned. Churn (caches, `node_modules`, container layers) is what bloats metadata.
2. **"122 million files in all snapshots" came from `du` counting the same files once per snapshot.** It is not a real inode cache.
3. **zram size and swappiness were not the problem.** zram sits at 0 B used.

### The real cause: Btrfs quotas (qgroups)

Quotas keep a ledger of how much space each subvolume and snapshot uses. Btrfs cannot finish a transaction commit until that ledger is correct. With many snapshots and millions of small files, the ledger work got huge.

The quick reference in the first version used `btrfs qgroup show`, which only works with quotas on. That is a likely way quotas were enabled, though I could not confirm it.

| Measurement | Before | After |
|---|---|---|
| Average transaction commit | about 1,475 ms | about 26 to 34 ms |
| Worst transaction commit | 166,517 ms (166 s) | 348 to 804 ms |
| I/O pressure (avg10) | not measured | about 0.3 |
| Memory and CPU pressure | not measured | 0.00 |
| Free disk space | 146 GiB | 213 GiB |
| SSD wear | not measured | 7%, spare 100% |

### Why metadata is still about 6.9 GiB

About 3.3 million files exist, and about 2.45 million are "inline" files (tiny files stored inside the metadata). At roughly 2 KiB per file, with metadata stored twice (DUP), that is the size you see. It is normal bookkeeping, not a leak. It costs a few GiB of disk and does not cause hangs by itself.

### What fixed it

| Change | Command or file |
|---|---|
| Disable quotas | `sudo btrfs quota disable /` |
| Fewer root snapshots | `NUMBER_LIMIT="10"` then `sudo snapper -c root cleanup number` |
| Empty the Trash | 419,000 files removed |
| VMware disks in a NOCOW subvolume | `btrfs subvolume create`, `chattr +C`, copy with `cp -a --reflink=never` |
| Remove unused icon themes | `sudo pacman -Rns tela-icon-theme-git` (1.36M to 685k icon files) |
| Docker cleanup | `docker container prune`, `docker image prune -a` (about 29 GB) |
| Cap the journal | `SystemMaxUse=300M` in `/etc/systemd/journald.conf.d/size.conf` |

### Still unexplained

A small amount of I/O stalling remains (about 1% of the time, not caused by transaction commits). The suspects are the SSD (DRAM-less QLC) and heavy discard activity, but these are guesses until a logger catches a spike. Do not change `fstab`, `vm.dirty_*` or the I/O scheduler until then.

### Lessons

- Measure before blaming: `commit_stats` and `/proc/pressure/io` show where waiting happens.
- Do not enable Btrfs quotas unless you need space limits.
- Keep snapshot counts small, and keep high-churn data out of snapshotted subvolumes.
- Do not trust `du` for sizes on Btrfs.

---

## Quick Reference

```bash
# Is Btrfs healthy right now? (commit_stats resets at reboot)
cat /sys/fs/btrfs/*/commit_stats
grep -H . /proc/pressure/io /proc/pressure/memory /proc/pressure/cpu
sudo dmesg -T | grep -i -E 'blocked for more than|hung task' | tail -5
df -h /
sudo btrfs filesystem df /
```

How to read it: `max_commit_ms` under about 1000 is good, an average commit (`total_commit_ms` divided by `commits`) under about 100 ms is good, and `io some avg10` under about 5 is good.

```bash
# Quotas must stay off (expected answer: "quotas not enabled")
sudo btrfs qgroup show /

# zram and swap
zramctl
free -h

# Swap consumers
for f in /proc/[0-9]*/status; do
  awk '/^Pid:/{p=$2} /^Name:/{n=$2} /^VmSwap:/{v=$2} END{if(v+0>0) print v"kB", n, p}' "$f"
done | sort -n | tail -n 10

# Subvolumes and snapshots
sudo btrfs subvolume list /
snapper -c root list

# SSD health
sudo smartctl -a /dev/nvme0n1 | grep -E 'Percentage Used|Data Units Written|Available Spare'

# Metadata balance: only after pruning snapshots, and only when the machine is idle
sudo btrfs balance start -musage=50 /

# During a real freeze: show blocked tasks
echo w | sudo tee /proc/sysrq-trigger
sudo dmesg -T | tail -80
```
