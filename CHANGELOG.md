# Changelog

All notable changes to AxeHub Miner are documented here.

## [2.9.4] - 2026-12-31

Refines automatic CPU thread selection for standalone `randomx-kv5` mining and improves startup logging clarity.

### Changed
- **Automatic `randomx-kv5` thread selection (`--cpu-threads auto`):** applies automatic per-system thread tuning consistently during live mining as well as `--benchmark`. Explicit `--cpu-threads N` continues to override.
- **Clearer startup logging:** displays `auto` thread selection clearly before the final thread count is chosen.
- Drop-in update from 2.9.3; existing configs and Hive OS / RaveOS / mmpOS / SMOS flight sheets keep working.

## [2.9.3] - 2026-12-31

Higher CPU RandomX (`randomx-kv5`) performance and consistency across Windows, Linux, and Hive OS, automatic thread tuning, and improved huge-pages handling.

### Changed
- **Automatic RandomX thread selection (`--cpu-threads auto`):** automatically selects a fast thread count for standalone `randomx-kv5` on your CPU and system configuration. Explicit `--cpu-threads N` overrides.
- **Improved large/huge-pages handling (Windows and Linux):** better huge-pages utilization on Linux (including `1 GiB` huge pages) and Hive OS (`AX_RX_HUGEPAGES=0` to disable automatic Hive OS huge-pages setup).
- **Improved multi-core CPU scaling (Windows and Linux):** fixes core detection and thread placement on multi-core CPUs.
- **Clearer startup diagnostics:** more accurate large-pages reporting and helpful hints when huge pages or Linux MSR access are unavailable.
- Drop-in update from 2.9.2; existing configs and Hive OS / RaveOS / mmpOS / SMOS flight sheets keep working.

## [2.9.2] - 2026-12-30

Higher CPU RandomX performance (`randomx-kv5` and Triple-Mining) on Windows and Linux, optional Linux `1 GiB` huge pages, and automatic, reversible Linux CPU MSR support.

### Changed
- **Higher CPU RandomX throughput (Windows and Linux):** applies to both standalone `randomx-kv5` and CPU RandomX alongside GPU mining.
- **Linux `1 GiB` huge pages support:** uses `1 GiB` huge pages automatically when configured on the system, with fallback to standard `2 MiB` huge pages.
- **Linux CPU MSR support (Intel & AMD):** applies architecture-specific settings automatically when running with appropriate privileges (`/dev/cpu/*/msr`), saves original values, and restores them on exit. Set `AX_RX_MSR=0` to disable.
- **Improved Triple-Mining defaults:** caps automatic CPU thread selection to physical cores so GPU mining stays responsive.
- **Self-test & benchmark updates:** extends `--selftest` for `randomx-kv5` and reports `+MSR` in `--benchmark` output when active on Linux.
- Drop-in update from 2.9.1; existing configs and Hive OS / RaveOS / mmpOS / SMOS flight sheets keep working.

## [2.9.1] - 2026-12-30

Maintenance update for AxeHub Miner: persistent `randomx-kv5` and CPU RandomX connections across share submits on TCP and TLS, automatic algorithm-aware default password handling, cleaner standalone `randomx-kv5` terminal display, and physical-core CPU thread sizing.

### Changed
- **Persistent `randomx-kv5` and CPU RandomX sessions:** keeps active pool connections open across share submits on both TCP and TLS (Windows and Linux).
- **Algorithm-aware default password handling:** skips the `whirlpool`-specific `d=1` entry from the sample configuration for other algorithms unless explicitly passed via `--pass`.
- **Standalone `randomx-kv5` terminal panel:** hides the unused GPU pool row and displays live `ONLINE`/`INIT`/`OFFLINE` status, session rate, share counters, and last-share time.
- **Automatic `randomx-kv5` CPU thread sizing:** selects physical CPU cores (bounded by L3 cache) by default; explicit `--cpu-threads N` overrides.
- Drop-in update from 2.9.0; existing configs and Hive OS / RaveOS / mmpOS / SMOS flight sheets keep working.

## [2.9.0] - 2026-12-30

Two new algorithms: **Tenrai (TRAI)** — `tenq` on NVIDIA CUDA and discrete AMD Radeon OpenCL, and **Kvanta5 (KV5)** — `randomx-kv5` CPU-only RandomX v2 (0% dev fee), nineteen GPU dual-mining pairs, zero-GPU-driver CPU execution on Windows and Linux, a new RaveOS Custom Miner package, algorithm auto-switching, and Fleet bulk actions.

### Added
- **Tenrai (TRAI) — `tenq`** (`--algo tenq`, aliases `tenrai`, `trai`): GPU-only algorithm on NVIDIA (CUDA) and discrete AMD Radeon (OpenCL on Windows, Linux, Hive OS, and RaveOS). Supports `--selftest`, `--tune`, and the disclosed 1% dev fee.
- **Kvanta5 (KV5) — `randomx-kv5`** (`--algo randomx-kv5`, aliases `kv5`, `kvanta5`, `rx/kv5`): CPU-only RandomX v2 algorithm at **0% dev fee** (AxeHub Pool: `kv5.pool.axehub.app:3337` 0% solo, `kv5.pool.axehub.app:4337` 1% PPLNS, TLS `:13337`). Can also run alongside solo or dual GPU mining (Triple-Mining).
- **Nineteen GPU dual-mining pairs (up from twelve):** adds `tenq + blake2b-256z`, `tenq + rgrpow01`, `tenq + whirlpool`, `tenq + poscan`, `tenq + mercahash`, `nebhash + whirlpool`, and `kryptohash + mercahash` with automatic `--dual-split` and 2D `--tune` (`clock x split`).
- **RaveOS Custom Miner package (`axehub-miner-v2.9.0-raveos-x64.zip`):** adds a fifth release archive ready for direct RaveOS import, with solo, dual-mining, stats reporting, and bundled AMD OpenCL runtime support.
- **Algorithm auto-switching, desktop idle mining & CSV telemetry:** adds opt-in API-driven profile switching (`--auto-switch`, `--autoswitch-init`, `examples/autoswitch_example.json`), desktop idle pause/resume (`--idle-mine`), lowest-latency startup pool selection (`--pool-fastest`), and periodic CSV telemetry logging (`--stats-csv`).
- **Starter scripts & platform wiring:** adds 8 new launcher scripts in `examples/` (`start_trai`, `start_dual_trai_*`, `start_dual_neb_cap`, `start_dual_qbq_mca` — 28 launcher scripts plus `autoswitch_example.json`) and wires `tenq` and `randomx-kv5` across Hive OS, RaveOS, mmpOS, SMOS, and Docker (`ALGO=randomx-kv5` defaults to `kv5.pool.axehub.app:3337`).

### Changed
- **Zero-GPU-driver CPU execution (Windows and Linux):** GPU runtime libraries are loaded on demand, so CPU-only workloads (`randomx-kv5`, `bc3hash`, `whirlpool`, `sha3-256t`, `qpow`) run on machines without GPU drivers installed.
- **Fleet dashboard bulk actions & local API access controls:** adds checkbox/filter bulk actions, parallel forwarding, worker templates (`{i}` / `{ip}`), and refined token-gated LAN peer management, input validation, and access checks across the local HTTP API.
- Existing configs and Hive OS / mmpOS / SMOS flight sheets keep working; 2.9.0 is a drop-in update from 2.8.0.

## [2.8.0] - 2026-12-27

New algorithm: **QUBIQOIN (QBQ)** — `kryptohash` on NVIDIA CUDA and discrete AMD Radeon OpenCL, four new GPU dual-mining pairs (twelve total), AxeHub QBQ pool defaults, and updated Hive OS / mmpOS / SMOS / Docker integrations.

### Added
- **QUBIQOIN (QBQ) — `kryptohash`** (`--algo kryptohash`, aliases `qbq`, `qubiqoin`): GPU-only algorithm on NVIDIA (CUDA) and discrete AMD Radeon (OpenCL on Windows, Linux, and Hive OS). Supports `--selftest`, `--tune`, and the disclosed 1% dev fee.
- **Four new GPU dual-mining pairs (12 total):** adds `kryptohash + blake2b-256z`, `kryptohash + rgrpow01`, `kryptohash + whirlpool`, and `kryptohash + poscan` with automatic `--dual-split` and 2D `--tune` (`clock x split`).
- **AxeHub Pool QBQ defaults & starter scripts:** built-in defaults for `stratum+tcp://qbq.pool.axehub.app:4344` (1% fee, PPLNS) and `stratum+tcp://qbq.pool.axehub.app:3344` (0% fee, solo), plus 5 new launcher scripts in `examples/` (`start_qbq`, `start_dual_qbq_prox`, `start_dual_qbq_rigor`, `start_dual_qbq_cap`, `start_dual_qbq_numen` — 20 total).
- **Hive OS, mmpOS, SMOS & Docker integration:** adds `kryptohash` (and aliases `qbq`, `qubiqoin`) across Hive OS flight sheets, mmpOS/SMOS scripts, and Docker (`ALGO=kryptohash` defaults to `qbq.pool.axehub.app:4344`).
- **Unified block detection, persistent Won Blocks history & telemetry:** unified local block detection across solo and dual-mining pairs (`kryptohash`, `blake2b-256z`, `poscan`, `rgrpow01`, `whirlpool`, `bc3hash`), persistent **Won Blocks** Web UI history for pool-confirmed blocks, and unified Bitcoin-scale difficulty, best-share, and pool-effective-hashrate telemetry across protocols.

### Changed
- Existing configs and Hive OS / mmpOS / SMOS flight sheets keep working; 2.8.0 is a drop-in update from 2.7.1.

## [2.7.1] - 2026-12-26

Higher AMD Radeon (OpenCL) performance and improved efficiency across GCN and RDNA GPU generations, plus a unit-scaling fix for `nebhash` in offline benchmark output.

### Changed
- **AMD Radeon (OpenCL) across GCN and RDNA GPUs:** higher performance and lower power draw on `whirlpool` and `mercahash`, with additional throughput and multi-CU / larger-VRAM scaling improvements on `rgrpow01`, `blake2b-256z`, `poscan`, `nebhash`, and `bc3hash`.

### Fixed
- **Offline benchmark display (`--benchmark` / `--benchmark-all`):** corrected `nebhash` unit scaling in benchmark output.
- Existing configs and Hive OS / mmpOS / SMOS flight sheets keep working; 2.7.1 is a drop-in update from 2.7.0.

## [2.7.0] - 2026-12-25

Higher `nebhash` performance on NVIDIA CUDA GPUs (solo and dual mining), redesigned compact 10-column Web UI with won-block history and pool-side effective rate display, live GPU tuning controls with persistent `.oc` profiles, desktop responsiveness and scheduling options, adapter-specific `--http-bind`, and refined Windows OpenCL device discovery.

### Added
- **Live GPU tuning & persistent `.oc` profiles:** adjust core and memory clocks, V-F offsets, power limit, fan speed, and target temperature live from the Web UI, the Fleet panel, and `--oc-live` (with `--reset-oc` and `--core-delay` for startup delay), saved to persistent `.oc` profiles.
- **High-refresh display option (`--keep-display-rate`):** Windows option for high-refresh displays when low memory-clock locks are applied.
- **Desktop responsiveness, night tariff & schedules:** per-GPU `--gpu-usage` limit for interactive desktop responsiveness, off-peak electricity tariff (`--kwh-night`), time-based action schedules (`--schedule`), config profile schedules (`--profile-schedule`), and local profitability profile switching (`--profit-switch`).
- **Adapter-specific `--http-bind`:** accepts `localhost` (default), `lan`, or a specific IPv4 adapter address.

### Changed
- **nebhash (solo and dual mining):** higher performance on NVIDIA (CUDA) GPUs, alongside improved difficulty reporting, model-class display, and block-hit counting.
- **Redesigned Web UI (`:8456`):** compact 10-column layout with won-block history and pool-side effective rate display.
- **Windows OpenCL & dual-mining continuity:** refined OpenCL device discovery on Windows and smooth dual-mining operation when a secondary pool is unavailable at startup.
- Updated Hive OS, desktop, Docker documentation, and the configuration template. Existing configs and Hive OS / mmpOS / SMOS flight sheets keep working; 2.7.0 is a drop-in update from 2.6.1.

## [2.6.1] - 2026-12-21

Higher `nebhash` performance on NVIDIA CUDA GPUs (solo and dual mining), Windows AMD Radeon power/clock/VRAM telemetry and fan control, 2D dual-mode `--tune` (`clock x split`), and refined `--fleet` and `--tune performance` behavior.

### Added
- **Windows AMD Radeon telemetry and fan control:** reads board power (`W` and efficiency), core and memory clocks (`MHz`), and VRAM/hotspot temperature (`--mem-temp`), and supports fixed fan speed (`--fan`) and closed-loop target temperature (`--target-temp`) with automatic restore on exit on AMD Radeon GPUs under Windows.
- **Dual-mode `--tune` (`clock x split`):** automatically picks the `--dual-split` ratio per GPU for the tuned setting, saves it to a `.split` profile next to the config, and keeps `auto` dynamic adaptation active across `nebhash` model-class changes.

### Changed
- **nebhash (solo and dual mining):** higher performance on NVIDIA (CUDA) GPUs, with particularly strong gains on medium-heavy and heavy network models and in `nebhash + mercahash` dual mining.
- **Fleet dashboard (`--fleet`) and `--tune performance`:** refined remote controls for configured `--fleet` hosts and smoother memory-clock state transitions during `--tune performance`.
- Existing configs and Hive OS / mmpOS / SMOS flight sheets keep working; 2.6.1 is a drop-in update from 2.6.0.

## [2.6.0] - 2026-12-20

Eight GPU dual-mining pairs with per-GPU splits, Triple-Mining with CPU RandomX (0% fee), Windows AMD Radeon OpenCL support, manual OC and fan/VRAM thermal controls, per-GPU and minimum-hashrate watchdogs, LAN Fleet dashboard, webhooks, live electricity cost, offline benchmarking, and a first-run setup wizard.

### Added
- **Eight GPU dual-mining pairs:** adds `poscan + mercahash` and `nebhash + poscan` alongside the existing six pairs (`nebhash + mercahash`, `blake2b-256z + mercahash`, `rgrpow01 + mercahash`, `whirlpool + mercahash`, `nebhash + blake2b-256z`, `nebhash + rgrpow01`).
- **Per-GPU `--dual-split` and 8 GB VRAM concurrency:** configure independent splits per card (e.g. `45,60` or `0:45,1:auto`) alongside `auto` and `10..90`, with concurrent `nebhash + mercahash` dual mining on 8 GB VRAM cards as well.
- **Triple-Mining (`GPU Coin 1 + GPU Coin 2 + CPU RandomX 0% fee`):** run two GPU algorithms together with CPU `rx/0` at 0% fee. Features a redesigned 78-column live TUI panel (both GPU rates in the header, `TOT` summary row, dual sparkline chart, dedicated CPU/`rx/0` pool row, and `h` to hide identifiers) and an updated Web UI.
- **Windows AMD Radeon (OpenCL):** solo mining for `poscan`, `nebhash`, `blake2b-256z`, and `mercahash`, as well as all eight GPU dual-mining pairs, on discrete AMD Radeon GPUs under Windows.
- **Manual OC, power limits, VRAM/hotspot temperature, and fan control:** per-GPU `--cclock`, `--mclock`, `--coff` (`--cclock-offset`), `--moff` (`--mclock-offset`), `--pl` (`--power-limit`), `--mem-temp`, `--fan`, and `--target-temp`, with automatic restore on exit and expanded clock/VRAM telemetry.
- **Rig watchdogs:** per-GPU soft watchdog (`--gpu-watchdog`) that restarts a single card without interrupting the remaining GPUs, plus rig-level minimum-hashrate watchdogs (`--min-hashrate`, `--dual-min-hashrate`).
- **Fleet dashboard, webhooks, electricity cost, benchmark, and setup wizard:**
  - Built-in **Fleet** tab in the Web UI (`--fleet`) for monitoring multiple LAN rigs in one view.
  - Native Discord, Telegram, and JSON alerts (`--webhook`, `--webhook-interval`, `--webhook-test`).
  - Live session and daily electricity cost display (`--kwh`).
  - Offline benchmark modes (`--benchmark`, `--benchmark-all`, `--benchmark-json`).
  - Interactive console first-run setup wizard and 15 ready-to-edit launcher scripts (7 solo + 8 dual) in `examples/`.

### Changed
- **Performance and continuity:** faster `bc3hash` on NVIDIA CUDA and AMD OpenCL, refined `nebhash` model classification, and continuous `mercahash` mining across `clean=0` jobs and `--solo` GBT polling.
- Existing configs and Hive OS / mmpOS / SMOS flight sheets keep working; 2.6.0 is a drop-in update from 2.5.1.

## [2.5.1] - 2026-12-16

Faster `nebhash` on NVIDIA and AMD GPUs, smoother `mercahash` share submission across vardiff changes, and automatic full-GPU fallback in dual mining during pool outages.

### Changed
- **nebhash:** faster mining on NVIDIA (CUDA) and Linux AMD (OpenCL) GPUs, including better utilization on larger-VRAM AMD cards and noticeably higher throughput on the heaviest network models.
- **mercahash (solo and dual):** smoother mining and fewer stale shares across pool difficulty (vardiff) changes and share submissions.
- **Dual mining:** automatically redirects full GPU capacity to the active algorithm whenever the other pool is temporarily unavailable, and returns smoothly to the configured split once the connection recovers.
- Existing configs and Hive OS / mmpOS / SMOS flight sheets keep working; 2.5.1 is a drop-in update from 2.5.0.

## [2.5.0] - 2026-12-15

Six GPU dual-mining pairs, dynamic `--dual-split auto`, mixed-rig `--dual-gpus`, dual-mode `--tune`, Stratum over TLS, pool RTT and stale share telemetry, mmpOS/SMOS integrations, starter scripts, and expanded Docker default pools.

### Added
- **Six GPU dual-mining pairs (NVIDIA CUDA and Linux AMD OpenCL, including 6–8 GB cards):** `blake2b-256z + mercahash`, `rgrpow01 + mercahash`, `whirlpool + mercahash`, `nebhash + mercahash`, `nebhash + blake2b-256z`, and `nebhash + rgrpow01`.
- **Dynamic `--dual-split auto` (`dual_split = auto`):** automatic split mode accepted alongside `10..90` in CLI, config, Hive OS, live panel (`l`), and HTTP API (`POST /api/axehub/v1/dual/split`).
- **Mixed rigs in one process (`--dual-gpus` / `dual_gpus`):** run dual mining on selected GPUs while the remaining GPUs in the same instance mine the primary algorithm solo.
- **`--tune` in dual mode (`hashrate|efficiency|balanced|profit`):** tunes clocks for the joint output and efficiency of both algorithms and saves a separate `<conf>.dual_<algo1>_<algo2>.clock` profile.
- **Built-in mmpOS and SimpleMining OS (SMOS) support:** both Linux packages ship `mmp-manifest.json`, `mmp-stats.sh`, and `smos-run.sh` ready for direct Custom Miner import.
- **Stratum over TLS:** connect to TLS pools with `stratum+ssl://` or `stratum+tls://` (works with `--proxy socks5://` as well), plus optional `--tls-no-verify` (`tls_no_verify` in config).
- **Pool RTT and stale share telemetry:** pool ping (`RTT` in ms) and separate `stale` share counts in the live panel, HTTP API, and Prometheus `/metrics` (`axehub_pool_rtt_ms`, `axehub_shares_stale_total`).
- **Live panel controls:** live `--dual-split` adjustment (`l` in the panel or via the HTTP page/API), per-GPU readout for both algorithms in dual mode, `nebhash` model class indicator (`heavy` / `med-heavy` / `mid` / `light`), and cleaner event output while the dev-fee session is inactive.
- **Starter scripts (`examples/`):** 12 ready-to-edit solo and dual launch scripts included in the Windows and Linux packages.
- **Docker:** default AxeHub pools added for `poscan` (`numen.pool.axehub.app:4343`), `rgrpow01` (`rigor.pool.axehub.app:3339`), and `blake2b-256z` (`prox.pool.axehub.app:4342`).
- Existing configs and Hive OS flight sheets keep working; 2.5.0 is a drop-in update from 2.4.1.

## [2.4.1] - 2026-12-14

Faster and steadier `nebhash` + `mercahash` dual mining on Windows (NVIDIA), and block counting for `poscan`.

### Changed
- **Dual mining (`nebhash` + `mercahash`):** improved performance and stability on Windows (NVIDIA CUDA).
- **poscan:** counts found blocks (`BLK`) on pools that provide network difficulty in `mining.notify`.
- Existing configs and Hive OS flight sheets keep working; 2.4.1 is a drop-in update from 2.4.0.

## [2.4.0] - 2026-12-13

GPU dual mining (`nebhash` + `mercahash`), faster `nebhash` on NVIDIA GPUs, and steadier share submission.

### Added
- **GPU dual mining (`nebhash` + `mercahash`).** Mine `nebhash` and `mercahash` together on the same GPU (NVIDIA CUDA and Linux AMD OpenCL) with `--dual-algo mercahash`, `--dual-pool`, `--dual-wallet`, `--dual-pass`, and `--dual-split` (default `50`), or the matching `dual_*` config options. Status, HTTP API, Prometheus `/metrics`, and Hive OS stats report both algorithms.

### Changed
- **nebhash:** faster mining on NVIDIA GPUs.
- Steadier share submission across pools and reconnects.
- Existing configs and Hive OS flight sheets keep working; 2.4.0 is a drop-in update from 2.3.3.

## [2.3.3] - 2026-12-08

### Changed
- nebhash: faster and steadier mining on NVIDIA GPUs.
- General stability and polish.

## [2.3.2] - 2026-12-07

NEB network upgrade support. **Update before block 30420.**

### Added
- **NEB network upgrade (block 30420).** nebhash follows the new rule as soon
  as the pool sends jobs for it, with no restart and no new flags. 2.3.1 and earlier
  will not mine nebhash correctly after that block, so update before it.
- **AxeHub NEB pool.** nebhash now has an AxeHub pool:
  `stratum+tcp://neb.pool.axehub.app:3341`. Other nebhash pools keep working: the
  miner picks the pool's protocol on its own. From block 30420 on, a pool must support
  the new rule.
- **Docker:** `ALGO=nebhash` now defaults to the AxeHub NEB pool, so `-e POOL=` is
  optional for nebhash.
- If a pool sends no nebhash work, the log now says so instead of staying silent.
- Steadier nebhash mining on pools that use a fixed low share difficulty.
- Existing configs and Hive OS flight sheets keep working; 2.3.2 is a drop-in
  update from 2.3.1.

## [2.3.1] - 2026-12-05

`--tune` works for mercahash, and for poscan and blake2b-256z on AMD.

### Fixed
- **`--tune` for mercahash** now works on NVIDIA and AMD. In 2.3.0 every tuning
  step for mercahash failed with "unstable clock".
- **`--tune` for poscan and blake2b-256z on AMD** now measures every step and saves
  the result.
- Stability improvements.
- Existing configs and Hive OS flight sheets keep working; 2.3.1 is a drop-in
  update from 2.3.0.

## [2.3.0] - 2026-12-05

New algorithm: Mercatura (mercahash).

### Added
- **Mercatura (MCA) — mercahash** (`--algo mercahash`, or `mca`). Mine it on
  NVIDIA (CUDA) and AMD (OpenCL); it has no CPU or Vulkan form. There is no AxeHub
  mercahash pool, so point `--pool` at a mercahash pool and use the account ID that
  pool gives you as the wallet. On Hive OS set the **Hash algorithm** field to
  `mercahash`. The 1% disclosed dev fee applies the same way.
- Existing configs and Hive OS flight sheets keep working; 2.3.0 is a drop-in
  update from 2.2.1.

## [2.2.1] - 2026-12-02

Faster poscan on RTX 50xx.

### Changed
- **Faster poscan** on NVIDIA RTX 50xx cards. Other cards are unchanged.
- Existing configs and Hive OS flight sheets keep working; 2.2.1 is a drop-in
  update from 2.2.0.

## [2.2.0] - 2026-12-01

Better bc3hash tuning on AMD and a power cap that holds.

### Changed
- **`--tune` for bc3hash on AMD** now also picks the best setting for each card
  and keeps it only when it beats the default; the miner re-applies it at start.
  Re-run `--tune` after swapping a card.
- **The AMD power cap now holds for the whole run.** A cap set by `--tune` or the
  config could fall back to stock during the run; the miner now keeps it in place
  and, when it stops, puts back the cap the card had before it started.
- Existing configs and Hive OS flight sheets keep working; 2.2.0 is a drop-in
  update from 2.1.0.

### Fixed
- **Windows:** the nebhash dataset download through a SOCKS5 proxy always uses the
  `curl.exe` that ships with Windows, so an older curl elsewhere on `PATH` no longer
  breaks it.

## [2.1.0] - 2026-11-29

Mine through a SOCKS5 proxy, and faster blake2b-256z on RTX 50xx.

### Added
- **Connect through a SOCKS5 proxy** with `--proxy socks5://[user:pass@]host:port`
  (or `proxy = ...` in the config, `PROXY` in Docker, the extra config field on
  Hive OS). Every pool connection goes through it on all algorithms — including
  the dev fee, fallback pools, Monero dual-mine and the one-time nebhash dataset
  download — and the pool name is resolved at the proxy. The proxy password is
  never shown in the log, the status page or `--report`.

### Changed
- **Faster blake2b-256z** on NVIDIA RTX 50xx cards.
- Existing configs and Hive OS flight sheets keep working; 2.1.0 is a drop-in
  update from 2.0.9.

## [2.0.9] - 2026-11-28

New algorithm: blake2b-256z on NVIDIA and AMD.

### Added
- **blake2b-256z** (`--algo blake2b-256z`) on NVIDIA (CUDA) and AMD (OpenCL on
  Linux). `--tune` and `--selftest` work for it, and the 1% dev fee applies the
  same way as on the other algorithms.

### Changed
- Existing configs and Hive OS flight sheets keep working; 2.0.9 is a drop-in
  update from 2.0.8.

## [2.0.8] - 2026-11-27

Faster nebhash on NVIDIA and AMD, and a rig keeps mining when one card fails.

### Added
- **A card that fails or stops responding is now stopped on its own** while the
  other cards keep mining. The miner tries that card again later, and exits for
  a clean restart if the card hangs or no card is mining any more.

### Changed
- **Faster nebhash** on NVIDIA and AMD cards.
- Existing configs and Hive OS flight sheets keep working; 2.0.8 is a drop-in
  update from 2.0.7.

## [2.0.7] - 2026-11-24

Faster nebhash on NVIDIA.

### Changed
- **Faster nebhash** on NVIDIA cards.
- Existing configs and Hive OS flight sheets keep working; 2.0.7 is a drop-in
  update from 2.0.6.

## [2.0.6] - 2026-11-23

Less CPU use on NVIDIA, `--tune` for nebhash, faster nebhash and bc3hash, and Hive OS fixes.

### Added
- **`--cpu-wait on|off`** (config `cpu_wait`). On by default: while an NVIDIA card
  works, the miner sleeps instead of keeping a CPU core busy for it, so a rig no
  longer spends one CPU core per card. `off` keeps the old busy-wait.
- **`--tune` now works for nebhash**, with every mode (hashrate, efficiency,
  balanced, profit, performance) and `--tune-all`: NVIDIA clocks, AMD power cap
  on Linux. The result is saved per algorithm and per card, as for the other
  algorithms.

### Changed
- **Faster nebhash** on NVIDIA and AMD.
- **Faster bc3hash** on RTX 50xx cards.
- **nebhash on AMD (Linux and Hive OS):** the start script keeps AMD cards awake
  while they mine nebhash and puts the setting back when the miner exits. Without
  the rights to do that, the miner limits its GPU memory use to what the system's
  free RAM allows.
- **Wrong algorithm on a nebhash pool:** the miner now pauses and says so in the
  log, instead of mining shares the pool cannot use.
- `--selftest` for nebhash and poscan also runs a short check under full load.

### Fixed
- **Hive OS:** an algorithm set in **Extra config arguments** now overrides the
  flight sheet's field, as the miner itself does. With the **Hash algorithm**
  field left blank, a `neb1...` wallet now mines nebhash instead of whirlpool.
- **Hive OS on AMD:** algorithms that run only through OpenCL (bc3hash, poscan,
  nebhash) no longer install the Vulkan driver at start.
- Existing configs and Hive OS flight sheets keep working; 2.0.6 is a drop-in
  update from 2.0.5.

## [2.0.5] - 2026-11-22

Faster nebhash on NVIDIA and AMD.

### Changed
- **Faster nebhash** on NVIDIA cards. The miner now adjusts how it mines nebhash
  to each card while it runs, so there is nothing to set.
- **nebhash on AMD** makes better use of cards with a lot of GPU memory.
- Other algorithms are unchanged. Existing configs and Hive OS flight sheets keep
  working; 2.0.5 is a drop-in update from 2.0.4.

## [2.0.4] - 2026-11-21

Faster nebhash on NVIDIA and AMD, and a new option to limit how much GPU memory
nebhash uses.

### Added
- **`--neb-table-mb N`** (config `neb_table_mb`) limits the GPU memory, in MiB,
  that nebhash may use to mine faster. By default nebhash uses the card's free
  memory less a reserve; set a limit on a card that also drives a display or is
  shared with other programs, or `0` to turn the extra memory use off.

### Changed
- **Faster nebhash** on NVIDIA and AMD.
- **nebhash on AMD** gives the extra GPU memory back while the miner waits for
  work, and takes it again when work resumes, so an idle rig holds less memory.
- `--selftest --algo nebhash` also checks the faster mode. It shows that step as
  skipped (and the self-test still passes) when the option is `0` or the card has
  too little free memory for it.
- `--help` now lists RTX 50xx for nebhash (it already ran on RTX 50xx).
- Existing configs and Hive OS flight sheets keep working.

## [2.0.3] - 2026-11-20

A new algorithm — nebhash — on NVIDIA and AMD, faster qpow and bc3hash on more
cards, and `--tune performance` now returns the card to its defaults when the
miner exits.

### Added
- **nebhash**, a new proof-of-work algorithm (`--algo nebhash`), on NVIDIA (CUDA)
  — GTX 16xx and newer, including RTX 50xx (GTX 10xx is not supported) — and AMD
  (OpenCL, Linux and Hive OS). nebhash loads a one-time dataset file on first use
  (or pass `--neb-dataset`); the Docker images fetch it automatically. nebhash has
  no default pool — point `--pool` at a nebhash pool. (`--tune` is not available
  for nebhash.)

### Changed
- **Faster qpow** on GTX 16xx / RTX 20xx / 30xx / 40xx cards, and updated qpow
  Vulkan kernels on AMD.
- **Faster bc3hash** on GTX 16xx / RTX 20xx / 30xx / 40xx cards.
- **`--tune performance`**: the saved point is applied at start and returned to
  the card's defaults when the miner exits. Cards the miner did not set are left
  alone — to undo a saved point, delete its `.vf` file.
- **rgrpow01 on AMD on Linux** (the `linux-x64-amd` package, `run.sh`) now runs
  through the bundled OpenCL runtime, with Vulkan as a fallback — the same as on
  Hive OS and in Docker. (Windows AMD still uses Vulkan.)
- `--help` and `--list-algos` now cover nebhash; `--help` lists the `performance`
  tuning mode and the `h` panel key.
- Existing configs and Hive OS flight sheets keep working.

## [2.0.2] - 2026-11-14

A new algorithm — rgrpow01 — on NVIDIA and AMD, and a new safe auto-tuning mode on
NVIDIA.

### Added
- **rgrpow01**, a new proof-of-work algorithm (`--algo rgrpow01`), on NVIDIA (CUDA) and AMD
  (OpenCL or Vulkan). rgrpow01 has no default pool — point `--pool` at an
  rgrpow01 pool.
- **`--tune performance`** (NVIDIA): an automatic, safe core-clock overclock — every step is
  verified bit-exact before it is kept — for a higher sustained hash rate.

### Changed
- `--help` and `--list-algos` now cover poscan and rgrpow01.
- Existing configs and Hive OS flight sheets keep working.

## [2.0.1] - 2026-11-13

Faster qpow on AMD, and the bundled AMD OpenCL runtime now works out of the box on
more systems.

### Changed
- **Faster qpow** on AMD cards.
- The bundled AMD OpenCL runtime (for bc3hash, qpow and poscan) now sets itself up on
  more systems out of the box.
- Existing configs and Hive OS flight sheets keep working.

## [2.0.0] - 2026-11-12

A new algorithm — **poscan** — on NVIDIA and AMD, and faster whirlpool. One binary —
Windows, Linux and Hive OS.

### Added
- **poscan**, a new proof-of-work algorithm (`--algo poscan`), on NVIDIA (CUDA) and on AMD
  (OpenCL, Linux and Hive OS). On an AMD card `run.sh` and the Hive OS start script set up
  the bundled OpenCL runtime for poscan automatically; on NVIDIA nothing extra is needed.
  poscan has no default pool — point `--pool` at a poscan pool.
- A hash-rate readout for poscan and bc3hash in the status panel and page.

### Changed
- **Faster whirlpool** on NVIDIA cards.
- Existing configs and Hive OS flight sheets keep working.

## [1.9.3.1] - 2026-11-11

Fixes bc3hash mining on the CPU.

### Fixed
- bc3hash now runs on the CPU as documented (the CPU backend). GPU and Hive OS mining are unchanged.

## [1.9.3] - 2026-11-10

Faster qpow and bc3hash, and qpow on AMD through OpenCL. One binary — Windows, Linux and Hive OS.

### Changed
- **Faster qpow and bc3hash** on NVIDIA cards.
- **qpow now runs on AMD through OpenCL**, using the bundled runtime in the AMD package
  (faster than the Vulkan shader); without that runtime, qpow falls back to Vulkan automatically.
- Existing configs and Hive OS flight sheets keep working.

## [1.9.2] - 2026-11-08

Faster qpow and bc3hash. One binary — Windows, Linux and Hive OS.

### Changed
- **qpow and bc3hash are faster** on NVIDIA cards (GTX 16-, RTX 30- and RTX 40-series).
- **bc3hash is faster** on the AMD RX 580.
- **Integrated GPUs are skipped by default** when the Vulkan backend selects devices; add
  `--vulkan-igpu` (or `vulkan_igpu = 1` in the config) to include them.
- Existing configs and Hive OS flight sheets keep working.

## [1.9.1] - 2026-11-05

Faster bc3hash on more NVIDIA cards. One binary — Windows, Linux and Hive OS.

### Changed
- **bc3hash is faster** on GTX 16-, RTX 20- and RTX 30-series cards.
- No configuration changes — existing configs and Hive OS flight sheets keep working.

## [1.9] - 2026-11-04

Dashboards and rig-safety options, faster bc3hash, and a Linux package for AMD. One
binary — Windows, Linux and Hive OS.

### Added
- **Monitoring endpoints:** read-only, XMRig-compatible `/1/summary` and `/2/summary`,
  and Prometheus `/metrics`, on the `--http` port.
- **Several backup pools:** `--fallback host:port[,host:port...]`.
- **Optional rig safety:** `--watchdog-timeout S` restarts a miner whose device stops
  making progress, and `--shutdown-temperature C` powers the host off when a device
  reaches C. Both are off by default.
- **`--log-file PATH`** with rotation by size.
- **`--report [PATH]`** writes a diagnostic bundle with the wallet and password hidden.
- **`--list-algos` and `--list-devices`**, and a fuller `--help`.
- **Hide IDs:** one key (`h`) in the panel or one button on the status page blanks the
  pool, wallet and worker for a screenshot.
- **A per-device result verification counter** in the control API.
- **`linux-x64-amd` package** with the OpenCL runtime and loader for bc3hash on AMD
  cards, started with `run.sh`. The `linux-x64` package stays small for NVIDIA and CPU.

### Changed
- **bc3hash is faster** on NVIDIA and AMD cards.
- **A clearer message** when a GPU generation has no kernel for the chosen algorithm.
- **Updated AMD OpenCL runtime** in the Hive OS package.
- No configuration changes — existing configs and Hive OS flight sheets keep working.

## [1.8] - 2026-11-01

A fourth algorithm, and faster bc3hash. One binary — Windows, Linux and Hive OS.

### Added
- **New algorithm: `qpow`.** Select it with `--algo qpow`, with `algo = qpow` in
  `axehub-miner.conf`, or on a Hive OS flight sheet. Runs on NVIDIA and AMD GPUs and on
  the CPU.

### Changed
- **bc3hash is faster** on NVIDIA cards.
- No configuration changes — existing configs and Hive OS flight sheets keep working.

## [1.7.2] - 2026-10-25

Faster bc3hash, and a miner you can steer while it runs — from its panel or its status
page. One binary — Windows, Linux and Hive OS.

### Added
- **Controls in the live panel and on the `--http` status page.** Pause or resume the
  rig or a single device; change the wallet, pool, worker and temperature limit on the
  fly; save them to the config; tune a device or the whole rig; restart. Over HTTP every
  change needs `--http-token`, read-only status stays open.
- **More statistics:** energy used, session average, hashrate history and time since the
  last share.
- **bc3hash on the CPU** (`--cpu`, or `backend = cpu`), on any processor (AVX2 makes it
  faster). All three algorithms now mine on the CPU; it is far slower than a GPU, for
  machines without one or for spare cores beside it.

### Changed
- **bc3hash is faster** on NVIDIA and AMD cards.
- **bc3hash on AMD also runs with AMD's own OpenCL driver** (amdgpu-pro) on Linux.
- No configuration changes — existing configs and Hive OS flight sheets keep working.

## [1.7.1] - 2026-10-21

Broader GPU coverage for bc3hash — BitcoinIII's proof of work now runs on the newest and
the older NVIDIA generations. One binary — Windows, Linux and Hive OS.

### Added
- **bc3hash on RTX 50-series and GTX 10-series GPUs.** These join the already-supported
  RTX 20/30/40 and GTX 16 cards; CapStash (whirlpool) and sha3-256t are unchanged and
  cover the full range.

### Changed
- No configuration changes — existing configs and Hive OS flight sheets keep working.

## [1.7] - 2026-10-19

Adds bc3hash — BitcoinIII's current proof of work — on NVIDIA and AMD GPUs, and brings AMD
cards to it on Hive OS. One binary — Windows, Linux and Hive OS.

### Added
- **bc3hash (`--algo bc3hash`)** on NVIDIA (CUDA) and AMD or other discrete GPUs (OpenCL).
  BitcoinIII adopted it at its hard fork; the pre-fork `sha3-256t` stays selectable.
- **AMD cards mine bc3hash on Hive OS** out of the box — no setup, and NVIDIA and the other
  algorithms are unaffected.
- **`power_cap`** — on AMD (Linux), `--tune` picks and saves a per-GPU power cap.

### Changed
- Packaging and reliability improvements across all three builds.

## [1.6] - 2026-08-18

An OpenCL backend for AMD cards, and a tuner that now also tunes the GPU
memory clock. Same two coins (CAP, BC3), one binary — Windows, Linux and Hive OS.

### Added
- **OpenCL compute backend for AMD.** `--backend opencl` (or `cuda,opencl` on a mixed
  NVIDIA+AMD rig) drives AMD GPUs through OpenCL, using the OpenCL runtime already on the
  system. NVIDIA keeps running CUDA by default; add
  `opencl` only for the AMD card.
- **Memory-clock tuning in `--tune`.** It measures on your card whether a lower memory
  clock saves power without costing hashrate, pins it when it pays off, and reports what it
  saved. New `mem_lock` config key, same grammar as `clock_lock`. NVIDIA Ampere or newer
  only; any other card is told plainly and keeps mining.
- **Board-power reporting for AMD cards on Linux**, from the same kernel sensor node as
  temperature and fan, so watts and efficiency show on a Linux AMD rig.

### Changed
- The core clock is tuned with the memory clock already set — they are one operating point,
  so re-run `--tune` after upgrading.
- Clearer output while the tuner runs, and smoother behaviour on long unattended runs.

## [1.5] - 2026-08-16

Temperature and fan monitoring for AMD cards, alongside NVIDIA. Same two coins (CAP,
BC3), same three backends (CUDA / Vulkan / CPU), one binary — Windows, Linux and Hive OS.

### Added
- **Temperature and fan readings for AMD GPUs.** The miner reads AMD's control library on
  Windows and the kernel's sensor nodes on Linux, matching each card by its PCI bus id; on
  Linux, any card whose driver exposes a sensor node is read the same way. The readings
  appear in the status display, in the HTTP API and on the Hive OS panel, and `temp_limit`
  acts on them.
- A card whose sensors are unavailable reports no value, and the thermal limit stays out
  of the way on that device.
- Every CPU kernel proves itself against the reference implementation on your own machine
  before it is used to mine.

### Changed
- `--selftest` on the CPU device checks every CPU kernel that could be selected on your
  machine.
- The status display's device column shows the card model, with the vendor and brand words
  dropped so the model itself has the room.

## [1.4] - 2026-08-13

Clock tuning now sticks on Hive OS, and the CPU backend is more careful about which of
its kernels it picks. Same two coins (CAP, BC3), same three backends (CUDA / Vulkan /
CPU), one binary — Windows, Linux and Hive OS.

### Fixed
- **On Hive OS, a clock chosen by `--tune` no longer disappears.** It is saved beside
  the config in its own file, which applying a flight sheet does not touch, so the
  miner re-applies it at every start with nothing to copy into the panel by hand.

### Changed
- **`--tune` keeps its pick in its own file, `axehub-miner.conf.clock`, beside the
  config.** The config itself is left alone. To clear a saved clock, delete that file;
  `nvidia-smi -i <pci-bus-id> -rgc` releases the lock on a card that is already running
  (the miner prints the bus id when it saves). If you upgraded from
  an earlier version and have a `clock_lock` line in your config, that line still wins —
  remove it to let tuning take over.
- A `clock_lock` line you set yourself in the flight sheet's **Extra config arguments**
  box wins outright, and the saved file is ignored. Pin every card you want in that
  single line, or leave the key out of the box and let tuning own it.

### Added
- The Hive OS package now ships its `README.md`, covering the flight-sheet fields and
  tuning end to end: running it from a Hive Shell, which field in the OC tab takes an
  absolute locked clock rather than an offset, and how to clear one.
- The CPU backend picks its best setting for the machine more reliably.

## [1.3] - 2026-08-11

Adds **Hive OS** support and native Blackwell (RTX 50xx) GPU code. Same two coins
(CAP, BC3), same three backends (CUDA / Vulkan / CPU), one binary — Windows, Linux
and Hive OS. All three packages ship the Vulkan loader (`vulkan-1.dll` /
`libvulkan.so.1`) beside the binary — your GPU vendor's Vulkan driver is still
required — and the Linux and Hive OS builds run on glibc 2.31 or newer.

### Added
- **Hive OS package** — `axehub-miner-1.3.tar.gz`. Paste the asset URL as the
  custom miner **Installation URL**, fill in the flight sheet and mine.
  Hashrate, accepted/rejected shares and uptime report to the Hive OS dashboard;
  per-GPU temperature and fan are reported on the CUDA (NVIDIA) path, and read 0
  with no card mapping on the Vulkan path.
- Flight-sheet support for the algorithm via **Hash algorithm** (`whirlpool` or
  `sha3-256t`; coin names accepted as aliases), for a fallback pool (a second
  `host:port` in the Pool URL field), and for tuning keys such as
  `backend = vulkan` in the extra config box.
- **Native Blackwell (RTX 50xx) GPU code** — the supported NVIDIA range spans
  GTX 10xx through RTX 50xx.
- On an AMD rig, or an Intel-only rig, whose Hive OS image ships no Vulkan driver,
  the start script attempts to install `mesa-vulkan-drivers` once per boot (needs
  working apt and network); if it fails it prints that on the miner console and the
  Vulkan backend stays unavailable.

## [1.2] - 2026-08-09

Tuning, monitoring and reliability improvements. Same two coins (CAP, BC3),
same three backends (CUDA / Vulkan / CPU), one binary, Windows and Linux.

### Added
- **`--tune MODE`** picks what the clock tuner optimizes for:
  `hashrate` | `efficiency` | `balanced` | `profit` (profit uses `--kwh` and
  `--rev`). It sweeps on the algorithm you selected, saves the chosen clock to the
  conf, and re-applies it at startup. (`--tune-eff` is a shorthand for `--tune efficiency`.)
- **`--http-bind` and `--http-token` command-line flags** — `--http-bind lan`
  serves the status page on the LAN (e.g. the phone app); `--http-token SECRET`
  gates remote pool/wallet changes over the API. Localhost only unless you pass `lan`.

### Changed
- Smoother behavior on long unattended runs and across pool reconnects.

## [1.1] - 2026-07-13

Adds a second coin: **BitcoinIII (BC3)**, triple-SHA3-256. One binary now mines
either CapStash (CAP) or BitcoinIII (BC3), on CUDA / Vulkan / CPU, on Windows and
Linux.

### Added
- **BitcoinIII (BC3) support** — `--algo sha3-256t` (aliases: `bc3`, `sha3`).
  Point at `pool.axehub.app:3338` with a `bc1...` wallet. Bit-exact GPU==CPU
  self-test against the SHA3 NIST vector: `--algo sha3-256t --selftest`.
- Optional BC3 block and an `algo` key in `axehub-miner.conf`; `--algo` is
  documented in `--help` and the README.

### Changed
- The 1% disclosed dev fee applies to BC3 the same way as to CAP. The optional
  Monero (XMR) dual-mine remains 0% fee.
- An unrecognized `--algo` value now exits with a clear error instead of silently
  defaulting (which could mine the wrong coin on a mismatched pool).

## [1.0] - 2026-06-14

First public release.

### Added
- Multi-backend solo miner for **CapStash (CAP)** — whirlpool.
- Backends from one binary: CUDA (NVIDIA), Vulkan (AMD / Intel & others), CPU.
- Live TUI + HTTP status page, bit-exact GPU==CPU self-test, automatic efficiency
  tuner.
- Optional Monero (XMR) CPU dual-mine at 0% dev fee.
- 1% disclosed dev fee. Windows and Linux builds.
