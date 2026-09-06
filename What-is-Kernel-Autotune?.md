# kernel-autotune

**Intelligent, hardware-aware Linux kernel tuning; with predictable behavior and safety-built in.**

`kernel-autotune` is a single bash script (`kernel-autotune`, currently v2.3.0) that inspects the machine it's running on; kernel flavor, RAM, CPU, disk type, NUMA topology, laptop/handheld/desktop form factor, and applies a coherent set of kernel and userspace tunables aimed at making Linux feel snappier under memory pressure, on storage I/O, and on the network, without requiring the user to hand-tune sysctls themselves.

It installs as a systemd oneshot service that reapplies its tuning on every boot, but every setting it touches is also editable by hand afterward, and the tool respects those edits.

---

## Table of Contents

1. [What It Does](#what-it-does)
2. [Why It Does It (rationale per subsystem)](#why-it-does-it-rationale-per-subsystem)
3. [Hardware & Kernel Detection](#hardware--kernel-detection)
4. [Configuration Generation Logic](#configuration-generation-logic)
5. [Installation & Usage](#installation--usage)
6. [The Config File](#the-config-file)
7. [Safety & Reliability Features](#safety--reliability-features)
8. [Expected Performance Impact](#expected-performance-impact)
9. [Uninstalling](#uninstalling)
10. [Notable Design Fixes (from source comments)](#notable-design-fixes-from-source-comments)
11. [FAQ](#faq)

---

## What It Does

On `apply` (which also runs automatically at boot via the systemd unit), the script:

1. **Detects your system** — kernel flavor (mainline/generic, XanMod, Liquorix, Zen, TKG, CK, Clear, CachyOS), device type (desktop/laptop/handheld), RAM size, CPU core count, SSD vs. HDD, NUMA topology, and thermal-zone availability.
2. **Generates (or reuses) a config file** at `/etc/kernel-autotune/config.sh` — plain shell variables you can edit by hand.
3. **Applies tuning** in seven independent steps, each tracked separately so a failure in one doesn't block the rest:
   - `sysctl` — memory, network, and filesystem kernel parameters
   - `zram` — compressed RAM-backed swap
   - `zswap` — compressed swap cache (mutually exclusive with zram)
   - `io_scheduler` — per-block-device I/O scheduler selection
   - `cpu_governor` — CPU frequency scaling policy
   - `thp` — Transparent Huge Pages mode
   - `fstrim` — periodic SSD TRIM timer
4. **Records everything** to `/etc/kernel-autotune/state.json`, including which steps succeeded/failed, hardware identification (hostname, distro, CPU/GPU model, driver versions), and how long the run took, so you can diagnose a machine without SSH-ing in and grepping logs.

## Why It Does It (rationale per subsystem)

### Memory management
- **`vm.swappiness`** — controls how aggressively the kernel swaps out anonymous memory vs. reclaiming page cache. Lowered on "fast," well-resourced systems (as low as 5–10 on 16GB+ desktops, XanMod, CK/Clear) where you'd rather keep hot pages resident; raised on constrained systems (up to 30 on ≤2GB RAM) where swapping proactively avoids OOM kills.
- **`vm.dirty_ratio` / `vm.dirty_background_ratio`** — how much dirty (unwritten) page-cache memory accumulates before the kernel forces a flush. Raised on SSDs (20/10) since fast storage can absorb larger write bursts; kept conservative on kernels/devices prioritizing latency predictability (handhelds: 10).
- **`vm.dirty_writeback_centisecs` / `vm.dirty_expire_centisecs`** — derived arithmetically from `DIRTY_RATIO` (`writeback = 500 + ratio*50`, `expire = writeback*2`) so the writeback thread's wake frequency and the max age of dirty data stay internally consistent instead of being arbitrary constants.
- **`vm.vfs_cache_pressure`** — how eagerly the kernel reclaims dentry/inode caches vs. other memory. Lowered on NUMA systems (50) to favor keeping filesystem metadata cached; raised on very low-RAM systems (80) where every megabyte counts more than cache hit rate.

### Swap compression: zram vs. zswap
- **zram** creates one or more compressed block devices in RAM used as swap. It's the default because it's simple, algorithm-transparent, and works uniformly across kernels.
- **zswap** is a compressed *cache* sitting in front of real disk-backed swap; useful mainly if you don't want a dedicated zram device, but it's explicitly **skipped when zram is enabled**, because running both would double-compress pages for no benefit and only adds CPU overhead.
- Sizing scales inversely with available RAM (`ZRAM_RATIO` 150% of RAM on ≤2GB systems down to 30% on >16GB systems) because the *relative* value of compressed swap headroom shrinks as physical RAM grows.
- Compression algorithm defaults to `zstd` (better ratio, more CPU) but switches to `lz4` (faster, lower ratio) on laptops and handhelds, where CPU cycles and battery matter more than squeezing out a few extra percent of compression.

### CPU governor
- Defaults to `schedutil` (the modern, scheduler-integrated governor) almost everywhere. Kernels/builds specifically shipped for gaming/performance workloads (XanMod, TKG, CK, Clear) default to `performance` instead, trading power efficiency for consistently high clocks.
- On laptops/handhelds, the script re-checks AC power state at *apply time* and overrides to `schedutil` when running on battery, regardless of what the profile would otherwise pick — so a gaming-kernel install doesn't silently drain a laptop battery.

### Transparent Huge Pages (THP)
- `madvise` (only apps that explicitly ask for huge pages get them) is the general default; it avoids the latency spikes THP compaction can cause for applications that never asked for it.
- `never` is forced on handhelds, where THP-induced stalls are more likely to be felt as dropped frames.
- `defer+madvise` is used on generic kernels and on laptops with working thermal sensors; huge pages are built asynchronously in the background rather than synchronously stalling the allocation path.

### Networking
- **TCP congestion control** defaults to **BBR** when the running kernel actually exposes it (checked live via `/proc/sys/net/ipv4/tcp_available_congestion_control`, never assumed), falling back to `cubic` otherwise. BBR generally improves throughput and reduces bufferbloat-induced latency on higher-latency or lossy links compared to loss-based algorithms like cubic.
- **Queueing discipline** is paired to match: `fq` specifically for BBR (it was co-designed with BBR for accurate pacing), `fq_codel` for everything else (general-purpose bufferbloat mitigation).
- `tcp_fastopen`, larger `tcp_rmem`/`tcp_wmem`/`rmem_max`/`wmem_max` buffers, `somaxconn`, and a larger `netdev_max_backlog` reduce connection setup latency and give the stack more headroom on high-bandwidth-delay-product links, disproportionately helpful on modern broadband/fiber connections that stock distro defaults (often tuned for far older/slower typical links) undersize for.

### Storage
- **I/O scheduler**: `none`/`noop` on SSDs/NVMe (the drive's own controller reorders requests far better than a host-side scheduler can, so the scheduler is just added latency); `bfq` on spinning disks (fairness and responsiveness under mixed sequential/random load matter more when seek time dominates).
- **fstrim.timer** is enabled automatically whenever an SSD is detected, so discarded blocks get reclaimed periodically instead of relying on (often absent, or performance-costly) continuous discard.

### NUMA
- `kernel.numa_balancing` is enabled only on detected multi-node systems; forcing it on single-node hardware adds bookkeeping overhead with no benefit.

## Hardware & Kernel Detection

| Detection | Method |
|---|---|
| Kernel flavor | Substring match on `uname -r` (xanmod/liquorix/zen/tkg/-ck/clear/cachyos), anchored to avoid false positives like "rockchip" |
| Laptop | Presence of a battery-type entry under `/sys/class/power_supply/*/type` |
| Handheld | DMI product name matching known handheld boards (Steam Deck LCD/OLED, ROG Ally, Legion Go), or an AXP20x battery node |
| RAM | Parsed from `/proc/meminfo` |
| CPU cores | `nproc`, falling back to counting `/proc/cpuinfo` entries |
| NUMA | Non-empty CPU list under `/sys/devices/system/node/node1` |
| SSD/NVMe | `rotational` flag under `/sys/block/*/queue/` |
| Thermal zone | Presence of `/sys/class/thermal/thermal_zone0/temp` |
| TCP congestion support | Live-checked against `/proc/sys/net/ipv4/tcp_available_congestion_control` rather than assumed |

Identification-only fields (hostname, distro pretty-name, kernel version string, CPU model, GPU model/driver via `nvidia-smi`/`lspci`/`glxinfo`) are also collected and stored in `state.json` purely for diagnostics — they never influence a tuning decision.

## Configuration Generation Logic

Settings are computed in **layers**, each able to override the previous:

1. **Base defaults** (safe, moderate values for an unknown desktop)
2. **Kernel-flavor overrides** (XanMod/Liquorix/Zen/TKG/CK/Clear/CachyOS-specific presets)
3. **RAM-tier overrides** (five tiers from ≤2GB to >16GB)
4. **Device-type overrides** (desktop/laptop/handheld) — applied *after* RAM tiering specifically so a handheld's fixed profile (e.g., `ZRAM_RATIO=100`, `THP=never`) always wins over whatever the RAM tier alone would have picked
5. **NUMA overrides**
6. **SSD overrides**

Every value that will be written into the shell-sourced config file or interpolated into a JSON/Python string is sanitized first; short enumerated fields (governor names, scheduler names) are stripped to a strict alphanumeric+`-_.+` character set, while free-text fields (hostname, distro name, CPU/GPU model strings, which legitimately contain spaces and punctuation) have only shell-metacharacters and quotes stripped, preserving readability while preventing injection into a file that's later `source`d as code.

## Installation & Usage

```bash
sudo ./kernel-autotune install     # copies itself to /usr/local/bin, applies tuning, enables boot service
sudo kernel-autotune apply         # re-apply current config now
sudo kernel-autotune regen-config  # back up existing config, regenerate from hardware detection
kernel-autotune status             # show config, live zram state, and recent logs (no root needed)
sudo kernel-autotune uninstall     # remove service, binary, config, state, logs
kernel-autotune --version
```

Global flags (place before the subcommand):

| Flag | Effect |
|---|---|
| `--dry-run` / `-n` | Print every action that *would* be taken, no writes, no root required |
| `--quiet` / `-q` | Suppress normal log lines; warnings/errors still print |
| `--verbose` / `-v` | Print per-device/per-step detail |

The systemd unit (`kernel-autotune.service`) runs `apply` once at boot, ordered after `local-fs.target`, `sysinit.target`, and `swap.target`, and before `systemd-user-sessions.service`, so tuning is in place before user sessions start, with a 120-second startup timeout.

## The Config File

`/etc/kernel-autotune/config.sh` is plain, hand-editable shell. On `apply`, an **existing config is always respected** — hardware is only re-detected if no config exists yet, or when you explicitly run `regen-config` (which backs up the old file with a timestamp first). This means you can tune a value by hand, and reboots or manual `apply` runs won't clobber it.

Fields fall into two categories:
- **Required tuning keys** (swappiness, dirty ratios, governor, THP mode, zram/zswap settings, NUMA balancing, I/O schedulers, TCP congestion/qdisc) — must be present and valid, or `apply` refuses to run.
- **Detectable keys** (kernel flavor, device type, RAM, cores, SSD/NUMA/thermal flags, hostname/distro/CPU/GPU identification, derived writeback timings); if missing (e.g., an older config from a previous version), they're transparently re-detected and appended to the file rather than causing a hard failure.

## Safety & Reliability Features

- **Locking** — `flock` on `/run/kernel-autotune.lock` prevents two invocations (e.g., a manual `apply` racing the boot service) from stepping on each other's config/state writes or sysfs changes.
- **Dry-run mode** — every mutating action (`_write`, sysctl load, zram setup, scheduler/governor/THP writes, fstrim enable, state.json update) has a dry-run branch that only prints what it would do; dry-run never requires root and never touches persistent state.
- **Config validation before use** — syntax-checked with `bash -n` before sourcing, then checked key-by-key and range-checked (e.g., swappiness 0–200, dirty ratios 0–100, THP restricted to its four valid kernel-accepted values) before any tuning is applied.
- **Automatic config migration** — configs from older script versions missing newly-added detection keys get those keys re-detected and appended automatically, with the append built as one clean block (avoiding a subtle bug class where line-collapsing during string concatenation could silently turn an entire migrated block into a single shell comment).
- **Per-step failure isolation** — the seven apply steps are wrapped individually; one failing (e.g., a sysctl the running kernel doesn't support) is logged and recorded in `state.json`, but doesn't abort the remaining steps.
- **Idempotent zram setup** — before tearing down and rebuilding zram devices, the script checks whether the currently active zram swap already matches the target device count and size, and skips the rebuild if so.
- **Zswap/zram mutual exclusion** — enabling both is explicitly refused with a warning, since double-compressing swapped pages wastes CPU for no gain.
- **Separation of the canonical zram implementation from the generated wrapper** — the actual zram-setup logic lives at a fixed path that the per-apply generated script only *appends from* (via a marker line) rather than ever overwriting, so regenerating the wrapper can't accidentally truncate the logic it depends on.
- **Root only where writes happen** — `install`, `apply`, `regen-config`, and `uninstall` require root; `--dry-run` and `status` do not.

## Expected Performance Impact

The tunables here are well-established, individually-documented kernel and userspace parameters (BBR congestion control, zram/zswap compressed swap, `none`/`mq-deadline` vs. `bfq` I/O scheduling, `schedutil`/`performance` governors, dirty-ratio/writeback tuning, THP mode). What each one is *for* is described above; how much difference you'll actually feel depends heavily on your specific hardware, kernel, and workload, so this document intentionally avoids quoting fixed percentage numbers — a swappiness/ZRAM change that transforms a 4GB handheld under memory pressure may be imperceptible on a 32GB workstation, and BBR's latency benefit is workload- and network-path-dependent. If you want to quantify the effect on your own machine, `kernel-autotune status` combined with `vmstat`/`iostat`/`ss -i` before and after an `apply` (or comparing `--dry-run` output against your current live sysctls) is the most trustworthy way to see what actually changed for you.

## Uninstalling

```bash
sudo kernel-autotune uninstall
```

Disables and removes the systemd service, deletes the installed binary, the entire `/etc/kernel-autotune/` directory (config + state), the generated sysctl drop-in, the zram wrapper script, and the log file. It does **not** revert already-applied runtime sysctls/governor/scheduler settings for the current boot — those clear naturally on the next reboot once the boot-time service is gone.

## Notable Design Fixes

The script's comments document several bugs that were found and fixed during development; worth knowing if you're auditing or extending it:

- Root check uses `id -u` rather than `$EUID` so the script degrades gracefully under plain `sh`.
- Kernel-flavor matching for "-ck" is anchored so it doesn't false-positive on unrelated strings like "rockchip."
- `is_laptop` greps the *contents* of power-supply `type` files, not their paths.
- NUMA detection checks that `node1`'s CPU list file is non-empty rather than counting whitespace-separated tokens (a range like `4-7` is one token and would always miscount as 1).
- RAM-tier adjustments run **before** device-type adjustments so device-type settings win on conflict.
- A single-quote character can't be passed directly inside a single-quoted `tr` argument, and `\x27` is not a `tr`-recognized escape; it silently deletes literal `2` and `7` characters instead (turning "24.04" into "4.04"). The script builds the quote via `printf`'s octal escape instead.
- JSON/state generation passes free-text hardware strings through environment variables read by Python, rather than interpolating them into the embedded Python source, to avoid breaking out of a quoted string literal.
- The zram wrapper script's generated path was previously the *same* path as the canonical zram implementation, meaning each regeneration truncated the implementation out from under itself; they're now kept at distinct paths.
- Migration-block string concatenation could silently collapse multiple appended lines onto one physical line (because command substitution strips trailing newlines), turning the whole migrated block into a single inert comment; fixed by explicitly appending a literal newline after each captured value.
- `state.json`'s applied/failed step bookkeeping is skipped entirely during `--dry-run`, since it previously ran unconditionally and could overwrite real state with a dry run's no-op results.

## FAQ

**Does this conflict with TLP, auto-cpufreq, or other power-management tools?**
Possibly, if they also manage the CPU governor. `kernel-autotune` re-checks AC power state at apply time for laptops/handhelds, but if another tool is actively changing the governor afterward, whichever runs last (or most recently) wins.

**Will this survive a kernel or distro upgrade?**
Yes — the systemd service re-runs `apply` on every boot, and an existing config is preserved and reused rather than regenerated, so your hand edits persist. Run `regen-config` explicitly if you want fresh hardware detection after a hardware change.

**What if I only want to preview changes?**
`kernel-autotune --dry-run apply` (no root required) prints every action without touching the system.

**Can I run this on a server?**
The detection logic (laptop/handheld/NUMA/SSD) and general sysctl/I/O tuning apply fine to servers, but the governor and THP defaults lean toward interactive-desktop assumptions; review `config.sh` for a headless/server workload before relying on the auto-generated defaults.