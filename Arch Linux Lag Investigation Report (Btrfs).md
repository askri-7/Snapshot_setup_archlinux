# Arch Linux Lag Investigation Report (Btrfs)

By karappo, 12 December 2026

## 1. Short summary

My PC has plenty of RAM (32 GB) and a fast CPU, so the lag was not about power. The real problem was the **filesystem (Btrfs)**. Every time Btrfs saves changes to disk, it does it in a "transaction commit". Some of my commits were taking **up to 166 seconds**, and during that time anything that needed to write to disk had to wait. That is what felt like a hang.

The main cause was **quotas (qgroups)** combined with **many snapshots** and **millions of small files**. I fixed the biggest parts. The measurements after the fix look healthy.

## 2. What I found

- `iotop` showed `[btrfs-transaction]` as the top writer, with many `btrfs-endio-write` workers. Btrfs was busy committing all the time.
- `commit_stats` showed `max_commit_ms 166517`, which is a 166 second commit. The average commit was about 1,475 ms (a healthy system is under 100 ms).
- `btrfs qgroup show /` printed a table, which means **quotas were enabled**.
- About 57 Snapper snapshots of the root filesystem existed.
- My home folder had about 1.67 million files, and 419,000 of them were in the Trash.
- Metadata (the filesystem's bookkeeping data) was 7.35 GiB, which is large for this disk.
- RAM, CPU and swap were fine. Swap is zram (compressed RAM) and was never used.

## 3. What is a qgroup, in simple words?

Imagine Btrfs is a warehouse, and my folders and snapshots are shelves.

A **qgroup (quota group)** is a bookkeeper who writes in a ledger exactly how much space each shelf uses. It can also enforce limits, like "this shelf may not use more than 20 GB".

The problem is that the bookkeeper must update the ledger **every time anything changes**, and Btrfs cannot finish saving (the transaction commit) until the ledger is correct. When I have:

- many snapshots (copies of the shelves that share the same items), and
- millions of small files being created and deleted (browser cache, node\_modules, Docker, VS Code),

the ledger work becomes huge, and every commit has to wait for it. That is how a commit can take minutes, and the whole PC stalls while it waits.

**Is disabling it safe? Yes.**

- My files, snapshots and subvolumes are not touched.
- I only lose the per-folder size numbers and the ability to set space limits, which I was not using.
- My Snapper config already works with count limits, so cleanup still works.
- I can turn it back on with `sudo btrfs quota enable /`, but this is not recommended.

Check that it is off with `sudo btrfs qgroup show /`. The expected answer is `ERROR: quotas not enabled`.

## 4. What I changed

| Change | Why | Result |
| --- | --- | --- |
| Disabled quotas (qgroups) | Main cause of the long stalls | Commits became fast |
| Snapper root limit from 50 to 10 | 57 snapshots kept old data alive and added metadata | About 17 entries left |
| Emptied the Trash | 419,000 deleted files still cost metadata | Less clutter |
| Moved VMware VMs (77 GiB) to a separate NOCOW subvolume | VM disks are rewritten constantly, and copy-on-write fragments them badly | Verified identical copy, old copy deleted |
| Checked libvirt images folder | Already NOCOW and empty | Nothing to do |
| Removed `tela-icon-theme-git` | Unused icon colours, about 670,000 files | Icons folder went from 1.36M to 685k files |

## 5. Results: before and after

| Measurement | Before | After |
| --- | --- | --- |
| Average commit time | about 1,475 ms | about 34 ms |
| Worst commit time | 166,517 ms | 348 ms |
| I/O pressure (avg10) | not measured | 0.28 (near zero) |
| Memory and CPU pressure | not measured | 0.00 |
| Blocked-task errors in kernel log | not measured | none |
| Free disk space | 146 GiB | 213 GiB |
| SSD wear (Percentage Used) | not measured | 7%, spare 100% |

The SSD is healthy. The heavy writes were a performance problem, not damage to the drive.

## 6. Why metadata is still high (and why it is not the lag cause)

Metadata is about 6.9 GiB. It did not drop yet, and there are two reasons:

1. **I have many small files.** About 3.3 million files in total, and about 2.45 million of them are "inline" files (tiny files stored directly inside the metadata). At roughly 2 KiB of metadata per file, this adds up to the size I see. Metadata is also stored twice (DUP), so it costs about double on disk.
2. **Old snapshots still hold the deleted files.** Until the old root snapshots are removed, Btrfs must keep the metadata for files like the Tela icons.

Metadata size alone does not cause hangs. The hangs came from slow commits, and those are now fast. The cost of high metadata is only a few GiB of disk space.

Where the files are:

| Location | Files | Note |
| --- | --- | --- |
| `/usr/share/icons` | 685k now (was 1.36M) | Rose Pine icons alone are about 470k, and they are unused (I use Papirus-Dark) |
| `/var/lib/containerd` | about 1.02M | Docker image layers |
| `/home` | about 1.09M | node\_modules copies, caches, venv |
| `/usr/share/texmf-dist` | 159k | TeX packages |

## 7. Optional cleanup still available

None of these are urgent. I should do them only if I want more free space and fewer files.

1. **Rose Pine icons** (about 470k files). I use the `rose-pine-gtk` GTK theme, so I keep the package, add `NoExtract = usr/share/icons/rose-pine*` to `/etc/pacman.conf`, and delete the three `rose-pine*-icons` folders.
2. **Catppuccin GTK themes.** Find the owning package with `pacman -Qo` and remove the flavours I do not use. This is mostly tidiness, since `/usr/share/themes` is only about 23k files.
3. **Docker and containerd** (about 1M files). Run `docker system df` and `docker images` to see what can be pruned.
4. **Old project copies.** Duplicated `node_modules` and copies like `Tunihack-website (copy 1)` and `(copy 2)`.
5. **Last step:** after everything else, delete the oldest root snapshots, then optionally run `sudo btrfs balance start -musage=70 /` to return unused metadata space.

## 8. How to check the system later

Run this block any time, ideally right after a lag:

```bash
echo "== COMMIT STATS =="; cat /sys/fs/btrfs/*/commit_stats
echo "== PRESSURE =="; grep -H . /proc/pressure/io /proc/pressure/memory /proc/pressure/cpu
echo "== BLOCKED TASKS =="; sudo dmesg -T | grep -i -E "blocked for more than|hung task" | tail -5
echo "== STORAGE =="; df -h / ; sudo btrfs filesystem df /
```

How to read it:

| Output | Good | Bad |
| --- | --- | --- |
| `max_commit_ms` | under about 1000 | in the thousands |
| Average commit (`total_commit_ms` / `commits`) | under about 100 | over about 500 |
| `io some avg10` | under about 5 | above about 20 during a freeze |
| Blocked tasks | nothing printed | `blocked for more than 120 seconds` |

Note: `commit_stats` counts since the last reboot, so reboot once for a clean reading.

## 9. Honest limits of this report

- The measurements prove that **Btrfs is now healthy**. They do not prove that every freeze is gone, because the readings were taken at calm moments.
- If a freeze happens again, run the status block right after it. If the Btrfs numbers are good but the PC still lagged, the cause is probably elsewhere, for example the NVIDIA driver, CPU temperature, or one misbehaving app. In that case check `sensors` and `journalctl -b | grep -i nvidia`.

## 10. Glossary

- **Btrfs:** the filesystem on my SSD. It keeps copies of changed data (copy-on-write) and supports snapshots.
- **Transaction commit:** the moment Btrfs saves a batch of changes safely to disk. Writes wait for it.
- **Metadata:** Btrfs's bookkeeping about files (names, sizes, where the data is).
- **Snapshot:** a frozen copy of a subvolume at a point in time, made by Snapper before pacman updates and on a timer.
- **Qgroup / quota:** the space-accounting ledger described in section 3.
- **NOCOW:** a flag that turns off copy-on-write for a folder. It is good for big files that change constantly, like VM disks.
- **zram:** swap that lives compressed in RAM, so it does not touch the SSD.

# Part 2: Detailed Investigation Log, Commands and Results

Part 1 above is the short summary. This part explains everything I did in order, with the exact commands, what each result showed and what it meant. Everything comes from my own measurements. Anything that is only a guess is marked as a guess, and initial mistakes made along the way are listed in section E.

## A. The tools in one table

| Tool or file | What it tells me |
| --- | --- |
| `iotop` | Which programs are writing to or reading from the disk right now |
| `/sys/fs/btrfs/*/commit_stats` | How long Btrfs transaction commits take (counts since boot) |
| `/proc/pressure/io` (PSI) | How long tasks were stuck waiting for the disk |
| `btrfs filesystem usage /` and `btrfs filesystem df /` | Real space use, including metadata |
| `compsize` | How many extents (pieces of files) exist, and how well data is compressed |
| `du --inodes` | Counts files only. Do not trust `du` for sizes on Btrfs, because shared snapshot data is counted wrongly |
| `smartctl` | SSD health and wear |
| `snapper` | Snapshot list and cleanup |

## B. Phase 1: diagnosis

### B1. Who writes to the disk

```bash
sudo pacman -S iotop sysstat
sudo iotop -oPa
```

Result: total writes were small (about 637 KB/s), but `[btrfs-transaction]` and many `btrfs-endio-write` workers were at the top, with `zen-bin`, `systemd-journald`, `dockerd` and VS Code behind them. Meaning: Btrfs was committing all the time. This was not a disk speed problem. The message about `CONFIG_TASK_DELAY_ACCT` only means the IO% column is hidden. `sudo sysctl kernel.task_delayacct=1` turns it on.

### B2. Disk space

```bash
sudo btrfs filesystem usage /
```

Result: 475.94 GiB disk, 324 GiB used, 135.91 GiB unallocated, about 146 GiB free. Data chunks were 96.7% full, which sounds bad but is fine because so much space was unallocated. Metadata was 7.35 GiB used (stored twice, so 20 GiB on disk). A normal value for this size is 1 to 3 GiB. Meaning: not out of space, but the metadata was large.

### B3. Quotas, subvolumes, mount options

```bash
sudo btrfs subvolume list / | wc -l
sudo btrfs qgroup show / 2>&1 | head -5
docker info 2>/dev/null | grep -i 'storage driver'
findmnt -no OPTIONS /
```

Result: 69 subvolumes, a table of qgroups (so **quotas were enabled**), Docker used `overlayfs`, and the mount options were `rw,relatime,compress=zstd:3,ssd,discard=async,space_cache=v2`. Those options are sane, so the problem was elsewhere.

### B4. The key measurement

```bash
cat /sys/fs/btrfs/*/commit_stats
```

Result: `commits 873`, `max_commit_ms 166517`, `total_commit_ms 1287897`. That is a worst commit of 166 seconds and an average of about 1,475 ms (1,287,897 divided by 873). A healthy system averages under 100 ms. This was the proof that the freezes came from Btrfs commits.

### B5. Snapshots

```bash
sudo btrfs subvolume list -t / | head -40
sudo snapper -c root list | wc -l
sudo snapper -c home list | wc -l
sudo grep -E 'LIMIT|CLEANUP' /etc/snapper/configs/root /etc/snapper/configs/home
```

Result: about 57 root snapshots (`NUMBER_LIMIT="50"`). The `home` config printed only 3 lines, which I read as no snapshots (see section E, this may have been wrong).

### B6. Why metadata was large: counting files

```bash
sudo du -x --inodes -d1 /home/karappo | sort -n | tail -15
sudo pacman -S compsize
sudo compsize -x /home
sudo compsize -x /
```

| Place | Files | Regular extents | Inline extents |
| --- | --- | --- | --- |
| `/home` | 1.09M | 580k | 706k |
| `/` | 2.26M | 770k | 1.74M |

An inline extent is a tiny file stored inside the metadata itself. I had about 2.45 million of them. At roughly 2 KiB of metadata per file, 3.3 million files explain the 6 to 7 GiB, so this is normal Btrfs bookkeeping and not a leak. The biggest groups of files were:

| Location | Files | Cause |
| --- | --- | --- |
| `~/.local/share/Trash` | 419k | Deleted projects with node\_modules and venvs |
| `/usr/share/icons` | 1.36M | Tela colour variants (about 670k), three Rose Pine icon sets (about 470k), Papirus |
| `/var/lib/containerd` | 1.02M | Docker image layers |
| `~/Projects` | 583k | Duplicated node\_modules |

## C. Phase 2: the fixes, with commands

### C1. Disable quotas (the main fix)

```bash
sudo btrfs quota disable /
sudo btrfs qgroup show /
```

The second command should answer `ERROR: quotas not enabled`. Safe: files and snapshots are not touched, I only lose per-folder size accounting.

### C2. Fewer root snapshots

In `/etc/snapper/configs/root` I set `NUMBER_LIMIT="10"`, `NUMBER_LIMIT_IMPORTANT="5"`, `BACKGROUND_COMPARISON="no"` and `TIMELINE_LIMIT_YEARLY="2"`, then:

```bash
sudo snapper -c root cleanup number
sudo snapper -c root list
sudo btrfs subvolume sync /
```

Result: about 57 snapshots became 17 entries. The cleanup command returned instantly because Btrfs deletes the data later in the background. `subvolume sync` waits for that, and it returned at once, so everything was already done.

### C3. Empty the Trash

I emptied it (419,000 files).

### C4. VMware disks into a NOCOW subvolume

Copy-on-write is bad for big files that are rewritten all the time, such as VM disks. The flag `+C` only works on empty folders, so I made a new one and copied the VMs into it:

```bash
lsattr -d ~/vmware
btrfs filesystem du -s ~/vmware
btrfs subvolume create ~/vmware-new
chattr +C ~/vmware-new
cp -a --reflink=never ~/vmware/. ~/vmware-new/
lsattr ~/vmware-new/Windows10 | head -20
diff -rq ~/vmware ~/vmware-new && echo identical
mv ~/vmware ~/vmware-old
mv ~/vmware-new ~/vmware
```

Result: 77.47 GiB, all `.vmdk` files showed the `C` flag, `diff` said identical. I tested the VM, then deleted `~/vmware-old`. The libvirt images folder was already NOCOW and empty, so nothing was needed there.

### C5. Remove unused icon themes

```bash
pacman -Qo /usr/share/icons/Tela-red
pacman -Qi tela-icon-theme-git | grep 'Required By'
sudo pacman -Rns tela-icon-theme-git
sudo du -x --inodes -s /usr/share/icons
```

Result: `/usr/share/icons` dropped from 1,355,463 to 684,798 files. My icon theme is Papirus-Dark, so nothing visible changed.

### C6. Docker cleanup

```bash
docker system df
docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker container prune
docker image prune -a
```

Before: 149 images (22.47 GB reclaimable), 23 containers. I reclaimed about 29 GB. Volumes were left alone on purpose, because they can contain real data.

### C7. Cap the journal

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=300M\n' | sudo tee /etc/systemd/journald.conf.d/size.conf
sudo systemctl restart systemd-journald
sudo journalctl --vacuum-size=300M
```

The vacuum freed 0 bytes. That is not an error: it only deletes archived files, and most of the 2.7 GiB sits in the active one. To finish: `sudo journalctl --rotate` then the vacuum command again.

## D. Phase 3: verification

```bash
cat /sys/fs/btrfs/*/commit_stats
grep -H . /proc/pressure/io /proc/pressure/memory /proc/pressure/cpu
sudo smartctl -a /dev/nvme0n1 | grep -E 'Percentage Used|Data Units Written|Available Spare'
df -h /
```

| Measurement | Before | After |
| --- | --- | --- |
| Average commit | about 1,475 ms | about 34 ms (97 commits) |
| Worst commit | 166,517 ms | 348 ms |
| I/O pressure avg10 | not measured | 0.28 |
| Memory and CPU pressure | not measured | 0.00 |
| Free space | 146 GiB | 213 GiB (55% used) |
| SSD wear | not measured | 7%, spare 100%, 15.3 TB written |
| Metadata used | 7.35 GiB | 6.91 GiB (drops further after old snapshots are gone) |

Reading the table: Btrfs commits are healthy now. Swap is zram (compressed RAM), it stays at 0 and is not a problem. The SSD is not worn out.

## E. Second opinions and corrections

I ran an AI agent on my machine, and it produced two reports. Here is how they compare with the measurements.

| Claim | Verdict |
| --- | --- |
| Ollama service crash-looped (2,792 restarts, permission denied) | New and real. It stopped at 16:28:51. It wrote to the journal every 3 seconds |
| Journal has no size limit, 2.7 GiB | Real. Capped in C7 |
| warp-svc writes 90.8% of the new journal lines (debug output about Docker interfaces) | Real and measured. Fix still open (section H) |
| Btrfs commits average 26.4 ms, max 804 ms | Matches my numbers |
| Full I/O stall of 184 s in 5h15m, while commits added only 8 s | Real. A small amount of stalling remains and is not caused by commits. Cause still unknown |
| 80 GiB of discards means a discard storm | Mostly my own cleanups in that window (VMs, Docker, Trash). Not proof of a problem |
| DRAM-less QLC SSD, kyber scheduler, large dirty thresholds | Plausible but unproven. Do not change until the loggers catch a real spike |
| A home snapshot (74) breaks the VMware NOCOW files | Probably wrong for the new VM folder (nested subvolumes are skipped by snapshots), but the snapshot may still pin the old VM data. To check |

Initial mistakes and corrections from the investigation:

- I initially read `home` as having no snapshots after seeing only 3 lines. The agent reports `/home/.snapshots/74`, so I should check with `sudo snapper -c home list`.
- I initially expected metadata to drop as soon as files were deleted. It rose slightly, because old root snapshots still reference the deleted files.
- I initially assumed `FREE_LIMIT` needs quotas. I now think it still works without them.
- I initially suspected elephant was using 1 GiB of RAM. Its real memory is small, and the 1 GiB was mostly cache.
- I called a `wpctl settings` command from memory. It worked and printed `true`.

## F. Memory and the browser

### F1. Splitting the 8.4 GiB cgroup

```bash
cat /sys/fs/cgroup$(systemctl --user show -p ControlGroup --value wayland-wm@hyprland.desktop.service)/memory.stat | grep -E '^(anon|file|shmem|slab) '
```

Result: `anon` about 6.1 GiB (real program memory), `file` about 2.3 GiB (cache that the kernel gives back), `shmem` about 1.0 GiB. Only `anon` can be a leak.

### F2. Who owns the memory (PSS)

PSS splits shared memory fairly between processes, so the total adds up. RSS in `htop` counts shared memory several times.

```bash
for p in /proc/[0-9]*; do awk '/^Pss:/{print $2}' $p/smaps_rollup 2>/dev/null | tr '\n' ' '; cat $p/comm 2>/dev/null; done | awk 'NF>=2{a[$2]+=$1} END{for(k in a) printf "%8.0f MiB  %s\n", a[k]/1024, k}' | sort -rn | head -15
```

Result: `Isolated` (Zen tab processes) 4,993 MiB, `zen-bin` 678 MiB, `WebExtensions` 194 MiB. Zen was about 5.9 GiB in total. Noctalia used 140 MiB and Hyprland 127 MiB, which is healthy.

### F3. Why Zen uses so much

Every tab is a separate process with its own copy of the JavaScript engine, and modern sites are full applications. In `about:processes` (type it in the address bar) the top tabs were Gmail 635 MB, GitHub 633 MB, claude.ai 613 MB, ChatGPT 557 MB, a second claude.ai tab 458 MB, two YouTube tabs and Google Docs. That adds up to about 4.5 GiB. This is normal browser behaviour, and Zen is a Firefox fork, so it is not lighter than Firefox. With 22 GiB free it does not cause lag. To free memory, I can close idle tabs, for example the signed-out claude.ai tab.

### F4. Does Zen write too much to the disk?

Run this twice, 60 seconds apart, and subtract the two totals:

```bash
for p in $(pgrep -f zen-bin); do grep write_bytes /proc/$p/io; done
```

Result: 3,772 KiB written in 60 seconds, about 63 KiB/s, or roughly 5 GiB per day. That is negligible next to 15.3 TB total on the SSD. The 3.8 MB/s in the first iotop screenshot was a single burst. Zen is not a disk problem.

A leak shows up as one program growing while I do the same thing. One reading cannot prove that. The agent's `mem-growth-logger.sh` records memory every 10 minutes, so compare the same program after a few hours.

## G. Noctalia and Bluetooth

### G1. What I have

```bash
pacman -Qi noctalia | grep -E '^(Name|Version|Description)'
ls ~/.config/noctalia ~/.config/hypr
```

Noctalia 5.6.0, a Wayland shell with its own bar, launcher, notifications, lock screen and wallpapers. My Hyprland config is `hyprland.lua`, and it already starts Noctalia in the `hyprland.start` hook. `~/.config/noctalia` is empty, so it runs on defaults. Its settings file is `~/.config/noctalia/config.toml`. Waybar and swaync are already commented out. There is no waybar config for Noctalia, because it draws its own bar.

### G2. Replacing Walker

Test first, with nothing changed:

```bash
noctalia msg panel-toggle launcher
```

Then in `~/.config/hypr/hyprland.lua` (backup first with `cp`) change the `Super+Space` bind to `noctalia msg panel-toggle launcher`, add `Super+comma` for `noctalia msg settings-toggle`, comment out `walker --gapplication-service`, and run `hyprctl reload`. The word `comma` is Hyprland's name for the `,` key.

### G3. Volume and brightness keys

The keys used `wpctl` and `brightnessctl` directly, so Noctalia never knew and showed no indicator. The replacement is `noctalia msg volume-up`, `volume-down`, `volume-mute`, `brightness-up` and `brightness-down`. Test each command in a terminal before changing the binds. A Hyprland layer rule that turns off Hyprland's own animation for Noctalia's panels avoids visual glitches. Keep a backup and use `hyprctl reload` to apply.

### G4. Removing bar widgets

Open Settings with `Super+comma` or `noctalia msg settings-toggle` and use Bar, then Widgets. Middle-clicking a widget on the bar opens its own settings. After the first change, run `ls ~/.config/noctalia` to see whether the file appears.

### G5. Bluetooth headset without a microphone

```bash
systemctl status bluetooth --no-pager | head -8
rfkill list
bluetoothctl show | head -15
pactl list cards | grep -E 'Name: bluez|Active Profile|headset-head-unit|a2dp-sink'
pactl get-default-source
wpctl settings bluetooth.autoswitch-to-headset-profile
```

Results: the Bluetooth service runs, nothing is blocked, and the adapter is powered. The headset offers music profiles (A2DP, including LDAC) with no microphone, and headset profiles (`headset-head-unit`, mSBC and CVSD) with a microphone. Music mode has no mic by design. Auto-switching is `true` and the default source was the headset. In my test, recording worked in both modes. In music mode that is surprising, so the sample may have used the laptop mic. This is **not solved yet**. The system side is healthy, so the next suspect is the meeting app and which microphone it selects. Next test:

```bash
pactl set-card-profile bluez_card.43_1D_C3_A7_19_71 a2dp-sink
pactl list cards | grep 'Active Profile'
pactl list source-outputs | grep -E 'application.name|Source:'
```

Run the last two while the meeting app is using the microphone.

## H. Open items, in priority order

1. **Let the loggers run** (`~/lag-logs/`) and note the exact time of the next real freeze so I can correlate it with the logs. This is the missing evidence for the remaining I/O stalls.
2. **Finish the journal cap:** `sudo journalctl --rotate` then `sudo journalctl --vacuum-size=300M`.
3. **warp-svc:** it spams the journal at debug level. If I do not use Cloudflare WARP daily, run `sudo systemctl disable --now warp-svc`.
4. **Elephant:** `systemctl --user disable --now elephant` (a tidy-up, it saves almost no RAM).
5. **Snapper:** consider `TIMELINE_CREATE="no"` in `/etc/snapper/configs/root`. With an hourly limit of 0 it makes an hourly snapshot and then deletes it. Back up the file first.
6. **Home snapshot 74:** run `sudo snapper -c home list`. If it exists and is old, it may pin the old VM data.
7. **noatime:** back up `/etc/fstab` first (`sudo cp /etc/fstab /etc/fstab.bak`), change `relatime` to `noatime` on the Btrfs lines, and reboot. A typo can stop the boot, so keep the backup and a live USB nearby.
8. **Rose Pine icons (about 470k files):** add `NoExtract = usr/share/icons/rose-pine*` to `/etc/pacman.conf`, then delete the three `rose-pine*-icons` folders. My GTK theme is `rose-pine-gtk`, so I keep that package.
9. **Catppuccin GTK packs:** `sudo pacman -Rns catppuccin-gtk-theme-frappe catppuccin-gtk-theme-latte catppuccin-gtk-theme-macchiato catppuccin-gtk-theme-mocha`. Keep the cursor and Kvantum packages, because both are in use.
10. **Last step:** delete the oldest root snapshots, then `sudo btrfs balance start -musage=70 /` to return unused metadata space.
11. **Only if lag remains and the loggers show disk bursts:** consider `fstrim.timer` instead of `discard=async`, smaller `vm.dirty_bytes` values, and the `none` I/O scheduler. These are unproven guesses today.

## I. Command cheat sheet

Status check, to run right after a lag:

```bash
echo '== COMMIT STATS =='; cat /sys/fs/btrfs/*/commit_stats
echo '== PRESSURE =='; grep -H . /proc/pressure/io /proc/pressure/memory /proc/pressure/cpu
echo '== BLOCKED TASKS =='; sudo dmesg -T | grep -i -E 'blocked for more than|hung task' | tail -5
echo '== STORAGE =='; df -h / ; sudo btrfs filesystem df /
```

| Output | Good | Bad |
| --- | --- | --- |
| `max_commit_ms` | under about 1000 | in the thousands |
| Average commit (total divided by commits) | under about 100 ms | over about 500 ms |
| `io some avg10` | under about 5 | above about 20 during a freeze |
| Blocked tasks | nothing printed | `blocked for more than 120 seconds` |

If the Btrfs numbers are good but the PC still lags, the cause is elsewhere (GPU driver, temperature, one app). Check `sensors` and `journalctl -b | grep -i nvidia`. To see which task is stuck during a real freeze:

```bash
echo w | sudo tee /proc/sysrq-trigger
sudo dmesg -T | tail -80
```

One blocked `systemd-journal` task caught at a random moment is normal. Many tasks stuck for over 120 seconds is a real hang.

## J. How to undo each change

| Change | Undo |
| --- | --- |
| Quotas disabled | `sudo btrfs quota enable /` (not recommended) |
| Snapper limits | Restore `/etc/snapper/configs/root.bak` if I made it, or edit the numbers back |
| Hyprland keybinds | `cp ~/.config/hypr/hyprland.lua.bak ~/.config/hypr/hyprland.lua` (and `.bak2`), then `hyprctl reload` |
| Journal cap | `sudo rm /etc/systemd/journald.conf.d/size.conf` and restart journald |
| Tela icons | `sudo pacman -S tela-icon-theme-git` (AUR package, needs my AUR helper) |
| Docker images | They download again when needed. Locally built images must be rebuilt |
| Walker | Uncomment its autostart line and rebind `Super+Space` |
| VMware move | Already completed and the old copy deleted, so there is no undo. Back up `~/vmware` if I want a safety copy |
