# AxeHub Miner

[![Latest release](https://img.shields.io/github/v/release/dwespl/axehub-miner?color=ff8a1e&label=release)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/dwespl/axehub-miner/total?color=ff8a1e&label=downloads)](../../releases)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20Hive%20OS%20%7C%20RaveOS-54a8ff)
![GPU backends](https://img.shields.io/badge/GPU-CUDA%20%7C%20OpenCL%20%7C%20Vulkan%20%7C%20CPU-3fd07a)
![License](https://img.shields.io/badge/license-proprietary%20(binary--only)-8593a5)

A fast multi-backend **GPU & CPU miner** (solo, PPLNS & 19-pair GPU dual mining) for twelve proof-of-work algorithms from one binary:

- **CapStash (CAP)** — whirlpool (default)
- **BitcoinIII (BC3)** — bc3hash (`--algo bc3hash`; the pre-fork `sha3-256t` still works)
- **Quantus** — qpow (`--algo qpow`)
- **Numen** — poscan (`--algo poscan`; NVIDIA via CUDA, AMD via OpenCL)
- **RIGOR** — rgrpow01 (`--algo rgrpow01`; NVIDIA via CUDA, AMD via OpenCL or Vulkan)
- **NEB** — nebhash (`--algo nebhash`; NVIDIA via CUDA, AMD via OpenCL)
- **Proxima (PROX)** — blake2b-256z (`--algo blake2b-256z`; NVIDIA via CUDA, AMD via OpenCL)
- **Mercatura (MCA)** — mercahash (`--algo mercahash`, or `mca`; NVIDIA via CUDA, AMD via OpenCL)
- **QUBIQOIN (QBQ)** — kryptohash (`--algo kryptohash`, or `qbq` / `qubiqoin`; NVIDIA via CUDA, discrete AMD via OpenCL)
- **Tenrai (TRAI)** — tenq (`--algo tenq`, or `tenrai` / `trai`; NVIDIA via CUDA, discrete AMD via OpenCL)
- **Kvanta5 (KV5)** — randomx-kv5 (`--algo randomx-kv5`, or `kv5` / `kvanta5` / `rx/kv5`; CPU-only RandomX v2, 0% dev fee)

It mines on NVIDIA (CUDA), AMD (OpenCL or Vulkan), Intel &
other GPUs (Vulkan), or CPU (x86-64, with zero-GPU-driver execution on Windows and Linux), on **Windows, Linux, Hive OS and RaveOS**. Live TUI + HTTP status, bit-exact GPU==CPU self-test,
a built-in tuner, Prometheus metrics, 1% disclosed dev fee (0% on `randomx-kv5` and optional XMR Triple-Mining).

There is no pool hardcoded anywhere: point `--pool` at any pool serving these
coins. On [AxeHub Pool](https://pool.axehub.app):

- **0%-fee solo pools:** `cap.pool.axehub.app:3336` (CAP), `bc3.pool.axehub.app:3338` (BC3), `rigor.pool.axehub.app:3339` (RIGOR), `mca.pool.axehub.app:3340` (MCA), `neb.pool.axehub.app:3341` (NEB), `qbq.pool.axehub.app:3344` (QBQ), and `kv5.pool.axehub.app:3337` (KV5, TLS `:13337`).
- **1%-fee PPLNS pools:** `bc3.pool.axehub.app:4338` (BC3), `prox.pool.axehub.app:4342` (PROX), `numen.pool.axehub.app:4343` (NUMN), `qbq.pool.axehub.app:4344` (QBQ), and `kv5.pool.axehub.app:4337` (KV5).
- `qpow` (Quantus) and `tenq` (Tenrai) connect to external pools.

> Distributed in **binary form only**. See [Releases](../../releases) for the
> latest build.

## What it does

- **Four backends in one binary:** CUDA, OpenCL, Vulkan and CPU. `--list-algos` prints
  each algorithm with its backends, `--list-devices` the cards the miner sees. whirlpool,
  sha3-256t and qpow run on any backend; bc3hash on NVIDIA (CUDA), other GPUs (OpenCL) and
  the CPU; poscan, nebhash, blake2b-256z, mercahash, kryptohash and tenq on NVIDIA (CUDA) and discrete AMD (OpenCL) only; rgrpow01 on
  NVIDIA (CUDA) and AMD (OpenCL or Vulkan); randomx-kv5 on CPU only (0% dev fee, zero GPU libraries loaded).
- **Live control while mining:** a redesigned 78-column keyboard panel (dual rates in the header,
  `TOT` row, dual sparkline, separate CPU/`rx/0` row) and a compact 10-column built-in Web UI (`:8456`) with
  won-block history, pool-side effective rate display, and a multi-rig **Fleet** tab (`--fleet`) with bulk actions,
  parallel forwarding, and worker templates (`{i}`/`{ip}`) — pause per device,
  change the pool, wallet, worker, or dual split (`l`), adjust live GPU tuning (`--oc-live`), save to the config,
  or restart. Press `h`, or use **Hide IDs** on the page, to blank the pool, wallet and worker for a screenshot.
- **Monitoring & alerts:** XMRig-compatible `/1/summary` and `/2/summary` and a Prometheus
  `/metrics` endpoint (including pool `RTT` via `axehub_pool_rtt_ms`, stale shares via `axehub_shares_stale_total`,
  clocks/VRAM telemetry, and dual-mining split), live electricity cost (`--kwh`), and native Discord / Telegram / JSON
  webhooks (`--webhook`).
- **Stratum over TLS:** connect to TLS pools with `stratum+ssl://` or `stratum+tls://` (including through `--proxy socks5://`), with optional `--tls-no-verify`.
- **Manual OC, live tuning, thermal & fan control:** per-GPU `--cclock`, `--mclock`, `--coff` (`--cclock-offset`), `--moff` (`--mclock-offset`), `--pl` (`--power-limit`), `--mem-temp`, `--fan`, and `--target-temp` with automatic restore on exit, live controls via the Web UI / Fleet panel / `--oc-live` (persistent `.oc` profiles, `--reset-oc`, `--core-delay`), Windows high-refresh display option (`--keep-display-rate`), and board power, clock, VRAM/hotspot temperature telemetry, and fan control on AMD Radeon GPUs under Windows.
- **Desktop responsiveness, tariffs & scheduling:** per-GPU `--gpu-usage` duty-cycle limit, night electricity tariff (`--kwh-night`), time-based schedules (`--schedule`), config profile schedules (`--profile-schedule`), local profitability profile switching (`--profit-switch`), opt-in API-driven algorithm auto-switching (`--auto-switch`, `--autoswitch-init`), desktop pause/resume (`--idle-mine`), lowest-latency startup pool selection (`--pool-fastest`), and periodic CSV telemetry (`--stats-csv`).
- **Built-in tuner & offline benchmark:** `--tune hashrate|efficiency|balanced|profit` sets the core and
  memory clock on NVIDIA and the power cap on AMD on Linux, saves the point beside the
  config and re-applies it at start. `--tune performance` (NVIDIA) instead applies a safe
  automatic core-clock overclock — each step verified bit-exact — for a higher sustained
  hash rate; the card returns to its defaults when the miner exits. `--benchmark` / `--benchmark-all`
  (with optional `--benchmark-json`) run offline scorecards without a pool or wallet.
- **Correctness check:** `--selftest` proves every GPU kernel bit-exact against a CPU
  reference.
- **Pool-agnostic:** no hardcoded pool; `--fallback` takes one or more backup pools and
  the miner fails back to the first.
- **Rig safety:** per-device core and VRAM/hotspot temperature limits (`--temp`, `--mem-temp`) with automatic pause and resume,
  per-GPU soft watchdog (`--gpu-watchdog`) that restarts a single card without interrupting others, minimum-hashrate watchdogs
  (`--min-hashrate`, `--dual-min-hashrate`), plus an optional `--watchdog-timeout` and emergency power-off, both off by default.
- **Diagnostics:** `--log-file` with rotation, and `--report` for a bundle with the wallet
  and password hidden.

## Download

Grab the archive for your OS from the [latest release](../../releases/latest):

| OS | Archive | Backends |
|----|---------|----------|
| Windows x64 | `axehub-miner-v2.9.1-windows-x64.zip` | CUDA · OpenCL · Vulkan · CPU (zero-GPU-driver CPU mode) |
| Linux x64 — NVIDIA and CPU | `axehub-miner-v2.9.1-linux-x64.tar.gz` | CUDA · OpenCL · Vulkan · CPU |
| Linux x64 — AMD | `axehub-miner-v2.9.1-linux-x64-amd.tar.gz` | CUDA · OpenCL · Vulkan · CPU, with the AMD OpenCL runtime for bc3hash, qpow, poscan, rgrpow01, nebhash, blake2b-256z, mercahash, kryptohash and tenq |
| Hive OS     | `axehub-miner-2.9.1.tar.gz` | CUDA · OpenCL · Vulkan · CPU |
| RaveOS      | `axehub-miner-v2.9.1-raveos-x64.zip` | CUDA · OpenCL · Vulkan · CPU (solo & 19 dual-mining pairs) |

To mine bc3hash, poscan, nebhash, blake2b-256z, mercahash, kryptohash or tenq on an AMD card on Linux, take the **AMD** package. Everyone
else on Linux wants the smaller one. whirlpool and sha3-256t run on AMD there through Vulkan;
qpow and rgrpow01 use the bundled OpenCL runtime in the AMD package (Vulkan as a fallback);
poscan, nebhash, blake2b-256z, mercahash, kryptohash and tenq on AMD run only through that OpenCL runtime (no Vulkan form).

## Run with Docker

Three images on GHCR wrap the same release binary — one per GPU vendor. The
**[one-command setup wizard](https://axehub.app/start/)** (also in 中文, Español,
Português and Русский) writes the exact `docker run` line for your card, algorithm
and wallet; the images work directly too:

| Image | For |
|---|---|
| `ghcr.io/dwespl/axehub-miner:nvidia` | NVIDIA GPUs (CUDA) — needs the NVIDIA Container Toolkit |
| `ghcr.io/dwespl/axehub-miner:amd` | AMD GPUs (OpenCL) — exposes `/dev/dri` + `/dev/kfd` |
| `ghcr.io/dwespl/axehub-miner:cpu` | any x86-64 host, CPU only |

Each also has an immutable `:VERSION-<variant>` tag (e.g. `:2.9.1-nvidia`); images are `linux/amd64`.

```sh
# NVIDIA — set wallet and algorithm; the pool defaults to AxeHub's own
docker run -d --name axehub-miner --restart unless-stopped --gpus all \
  -e WALLET=cap1qYOUR_ADDRESS -e ALGO=whirlpool \
  ghcr.io/dwespl/axehub-miner:nvidia

# AMD, BitcoinIII (bc3hash) — the cache volume keeps the one-time OpenCL compile
docker run -d --name axehub-miner --restart unless-stopped \
  --device /dev/dri --device /dev/kfd -v axehub_cache:/root/.cache \
  -e WALLET=bc1qYOUR_ADDRESS -e ALGO=bc3hash \
  ghcr.io/dwespl/axehub-miner:amd

# CPU only
docker run -d --name axehub-miner --restart unless-stopped \
  -e WALLET=cap1qYOUR_ADDRESS -e ALGO=whirlpool \
  ghcr.io/dwespl/axehub-miner:cpu
```

`WALLET` and `ALGO` are all you need; `POOL` defaults per algorithm (`whirlpool`,
`bc3hash`, `rgrpow01`, `mercahash`, `nebhash`, `blake2b-256z`, `poscan`, `kryptohash` and `randomx-kv5` to AxeHub's pools; `sha3-256t`, `qpow` and `tenq` need
`-e POOL=host:port`). For nebhash the `nvidia` and `amd` images fetch its dataset file on first start.
Also accepted: `WORKER`, `PASS`, `BACKEND`, `FALLBACK`, `PROXY`
(`socks5://[user:pass@]host:port`, see [Mining through a SOCKS5 proxy](#mining-through-a-socks5-proxy)),
`HTTP`, `EXTRA_ARGS`, `CONFIG`. Watch it with `docker logs -f axehub-miner`; stop with `docker stop axehub-miner`.

The AMD image compiles its OpenCL kernel on the first start (a few minutes — keep
the cache volume). Confirm an NVIDIA host is set up with:

```sh
docker run --rm --gpus all --entrypoint /opt/axehub/axehub-miner \
  ghcr.io/dwespl/axehub-miner:nvidia --selftest   # prints: self-test PASS
```

On Windows the CPU image runs through Docker Desktop/WSL2, and NVIDIA passthrough
works there too, though the native zip stays the proven path for GPU mining on
Windows; for an AMD card on Windows use the zip. macOS and ARM are not supported —
use a Linux x86-64 host or the native packages.

## Quick start

**Windows**
1. Extract the zip.
2. Run `axehub-miner.exe` to launch the interactive first-run setup wizard (or edit
   `axehub-miner.conf` / one of the 28 ready-made solo and dual launcher scripts in `examples\`, including `start_trai.bat` and `start_dual_trai_*.bat`).
3. When using a script, run the edited file from `examples\`.

**Linux**
```sh
tar -xzf axehub-miner-v2.9.1-linux-x64.tar.gz
cd axehub-miner-v2.9.1-linux-x64
chmod +x axehub-miner libcap_cuda.so
# run ./axehub-miner for the setup wizard, or edit axehub-miner.conf / examples/ (28 scripts + autoswitch_example.json)
./axehub-miner
```

**Linux, an AMD card (bc3hash shown; qpow, poscan, rgrpow01, nebhash, blake2b-256z, mercahash, kryptohash and tenq start the same way)**
```sh
tar -xzf axehub-miner-v2.9.1-linux-x64-amd.tar.gz
cd axehub-miner-v2.9.1-linux-x64-amd
# edit axehub-miner.conf -> wallet = bc1..., algo = bc3hash,
# pool = bc3.pool.axehub.app:3338, password = x
sudo ./run.sh
```
`run.sh` sets up the bundled OpenCL runtime for this process only. The first run needs
root to install the GPU builtins to `/usr/lib/clc`, and the card needs its render node, so
later runs need root or membership of the `render` group. Requires glibc 2.35 or newer
(Ubuntu 22.04, Debian 12 or newer).

A live 78-column status panel appears (showing both GPU rates in the header during dual mining, a `TOT` row, dual sparkline, separate CPU/`rx/0` row, pool ping `RTT`, separate `stale` share counts, `nebhash` model class `heavy`/`med-heavy`/`mid`/`light`, live power cost with `--kwh`, and per-GPU readouts); the pool credits blocks or shares to your address (solo or PPLNS).
Its keys: `p` pause/resume (`0`-`9` one device), `w` wallet, `o` pool, `k` worker,
`t` temperature limit, `l` dual split (in dual mode), `s` save those to the config, `d` details, `u` tune,
`e` tune mode, `r` restart, `h` hide IDs, `q` stop. The `--http` status page has the same controls.

**Hive OS**

**1-click Flight Sheet JSON import (fastest):** browse all 33 ready-made templates (14 single-coin + 19 dual-mining) in [`flightsheets/`](flightsheets/) or at [axehub.app/flightsheets/](https://axehub.app/flightsheets/), copy or download the `.json`, open **Flight Sheets → Add New Flight Sheet → Import from Clipboard**, pick your wallet (for PROX use your 64-hex PROX address; for dual pairs replace `REPLACE_WITH_YOUR_<TICKER2>_ADDRESS`), and apply to your rig. Step-by-step coin guides: [axehub.app/how-to-mine/](https://axehub.app/how-to-mine/).

![Hive OS Flight Sheet JSON import](flightsheets/hiveos-import.gif)

Or configure a Flight Sheet manually:

1. **Wallets → Coins → Add Coin** — add a custom coin (e.g. `CapStash` or
   `BitcoinIII`); the algorithm you pick there is only a Hive label, the miner
   takes its algorithm from the **Hash algorithm** field below. Then **Add
   Wallet** for that coin with your `cap1...` / `bc1...` address. The template
   field also accepts a literal address instead of `%WAL%`.
2. Create a Flight Sheet, pick **Custom** as the miner, and set the pool to
   **Configure in miner**.
3. **Installation URL** — the URL of `axehub-miner-2.9.1.tar.gz` from the
   [latest release](../../releases/latest). **Miner name** — `axehub-miner`.
4. Fill in the flight sheet:

   | Field | Value |
   |---|---|
   | Pool URL (required) | `host:port` — the port is required. AxeHub Pool: `cap.pool.axehub.app:3336` (CAP, 0% solo), `bc3.pool.axehub.app:3338` (BC3, 0% solo) / `bc3.pool.axehub.app:4338` (BC3, 1% PPLNS), `rigor.pool.axehub.app:3339` (RIGOR, 0% solo), `mca.pool.axehub.app:3340` (MCA, 0% solo), `neb.pool.axehub.app:3341` (NEB, 0% solo), `prox.pool.axehub.app:4342` (PROX, 1% PPLNS), `numen.pool.axehub.app:4343` (NUMN, 1% PPLNS), `qbq.pool.axehub.app:4344` (QBQ, 1% PPLNS) / `qbq.pool.axehub.app:3344` (QBQ, 0% solo), `kv5.pool.axehub.app:3337` (KV5, 0% solo) / `kv5.pool.axehub.app:4337` (KV5, 1% PPLNS) |
   | Wallet and worker template (required) | `%WAL%.%WORKER_NAME%` |
   | Hash algorithm | `whirlpool` for CAP (the default if left blank) — **required for BC3**: set `bc3hash` (the pre-fork `sha3-256t` is still accepted); `qpow` for Quantus; `poscan` for Numen; `rgrpow01` for RIGOR; `nebhash` for NEB; `blake2b-256z` for Proxima; `mercahash` (or `mca`) for Mercatura; `kryptohash` (or `qbq` / `qubiqoin`) for QUBIQOIN; `tenq` (or `tenrai` / `trai`) for Tenrai; `randomx-kv5` (or `kv5` / `kvanta5`) for Kvanta5 |
   | Pass | optional — `d=1` asks the pool for fixed difficulty 1 (whirlpool only; for bc3hash use `x`) |
   | Extra config arguments | optional tuning keys, one per line |

5. Apply the flight sheet to your rig.

A second `host:port` in the same Pool URL field, separated by a space, is used as
a fallback; it must serve the same coin (a second line works too). Extra config
keys are appended last and override earlier values, so keep the pool, wallet and
algorithm in their own fields. `temp_limit` applies to any card whose temperature the
miner can read.

Hashrate, accepted/rejected shares and uptime report to the Hive OS dashboard.
Per-GPU temperature and fan are read from NVML on NVIDIA and from the kernel's
`hwmon` node on AMD, whichever backend the card is mining on. A card whose driver
exposes no sensor reports 0 — set your own fan curve there.

AMD rigs, and Intel-only rigs, without a Vulkan driver: the start script attempts
to install `mesa-vulkan-drivers` once per boot (needs apt + network); if that
fails it prints it on the miner console (not in the miner log) — install the
package yourself and reboot.

On Hive OS there is no `axehub-miner.conf` to edit: wherever this README says
"set X in the conf", put `X = ...` in the flight sheet's **Extra config
arguments** box instead.

**Tuning on Hive OS.** An NVIDIA card gets a locked core clock, an AMD card a power
cap (saved to `axehub-miner.conf.power`, or `.bc3hash.power` for bc3hash); on a CPU
device the tuner says so and exits without touching the config. It needs root, which
a Hive Shell already is. Stop the miner first — the tuner takes the same GPU as
the running one. From a Hive Shell:

```
miner stop
cd /hive/miners/custom/axehub-miner
./axehub-miner --algo <your algo> --tune hashrate
miner start
```

The `cd` matters: the miner resolves its config relative to the working
directory. The chosen clock is written to its own file next to the config —
`axehub-miner.conf.clock` (`axehub-miner.conf.bc3hash.clock` for bc3hash) — and re-applied at every start; the flight sheet
rebuilds the config and never touches it, so there is nothing to copy into the
panel. Your config is not modified by the tuner at all.

The value is an **absolute locked core clock** (what `nvidia-smi -lgc` sets), not
a `+/-` offset — if you prefer to set it in Hive's OC tab, it belongs in **Lock
Core Clock (MHz)**, not **Core Clock**. To clear a saved clock, delete that file
**and** run `nvidia-smi -i <pci-bus-id> -rgc` and then, as a separate command,
`nvidia-smi -i <pci-bus-id> -rmc` (the tuner may also have locked the memory clock) —
a lock outlives the process that set it, so deleting the file alone stops the clock coming back but does not
release a card that is already locked. The miner prints the bus id when it saves;
it is not the same as the miner's device index. A `clock_lock` you set in Extra config wins outright and
the file is ignored, so pin every card in that single line or leave the key out.

`--tune performance` (NVIDIA) works differently: it sets the power limit to the card's
maximum and applies a core-clock **offset**, not a locked clock. It is saved per algorithm
to `axehub-miner.conf.<algo>.vf`, applied at every start and returned to the card's
defaults when the miner exits. If you prefer Hive's OC tab, it belongs in **Core Clock**
(an offset), with **Power Limit** at the card's maximum — not in Lock Core Clock. To undo
it, delete that `.vf` file. Cards the miner did not set are left alone, so your own OC
from the OC tab stays in place.

**RaveOS, mmpOS and SimpleMining OS (SMOS)**

- **RaveOS:** dedicated package `axehub-miner-v2.9.1-raveos-x64.zip` — add via **Custom Mining -> MINERS -> Add** using the release URL. Supports solo and all 19 dual-mining pairs with PCI Bus ID stats reporting and the bundled AMD OpenCL runtime.
- Both Linux release tarballs (`axehub-miner-v2.9.1-linux-x64.tar.gz` for NVIDIA/CPU and
  `axehub-miner-v2.9.1-linux-x64-amd.tar.gz` for AMD) include built-in Custom Miner
  integrations — point the OS directly at the release tarball URL:

- **mmpOS:** includes `mmp-manifest.json` and `mmp-stats.sh` (reads the local HTTP API
  `/api/axehub/v1/info` for solo, dual, and mixed `--dual-gpus` telemetry).
- **SimpleMining OS (SMOS):** includes `smos-run.sh` as the Custom Miner entry point
  (forwards all CLI arguments to `axehub-miner`, and activates the bundled AMD OpenCL
  runtime automatically in the AMD package).

### Mining BitcoinIII (BC3) instead

BC3's proof of work is bc3hash (its pre-fork `sha3-256t` is still accepted). Switch
algorithm and pool, and use a BitcoinIII (`bc1...`) address:

```
--algo bc3hash --pool bc3.pool.axehub.app:3338 --wallet bc1...
```

or set `algo = bc3hash`, `pool = bc3.pool.axehub.app:3338` (0% fee, solo) — or `bc3.pool.axehub.app:4338` (1% fee, PPLNS) — and a `bc1...` wallet in
`axehub-miner.conf`. Runs on NVIDIA (CUDA) and AMD/other discrete GPUs (OpenCL) — on
Linux, AMD cards use the `linux-x64-amd` package; the 1% dev fee applies the same way.

### Mining Numen (poscan)

poscan is a **GPU-only** algorithm — NVIDIA (CUDA) or discrete AMD (OpenCL on Windows, Linux and Hive OS); it has no CPU
or Vulkan form. AxeHub runs a poscan pool (1% fee, PPLNS) — use your Numen address as the wallet:

```
--algo poscan --pool stratum+tcp://numen.pool.axehub.app:4343 --wallet YOUR_NUMEN_ADDRESS
```

Any other poscan pool works too: point `--pool` at it and use that pool's address format.

On NVIDIA nothing extra is needed. On an AMD card take the `linux-x64-amd` package and start
with `run.sh` (as root, or as a member of the `render` group); it sets up the bundled OpenCL
runtime for poscan automatically. On Hive OS set the **Hash algorithm** field to `poscan`.
The 1% dev fee applies the same way.

### Mining RIGOR (rgrpow01)

rgrpow01 is a **GPU-only** algorithm — NVIDIA (CUDA) or AMD (OpenCL or Vulkan). AxeHub runs
an rgrpow01 pool (0% fee, solo) — use your RIGOR address as the wallet:

```
--algo rgrpow01 --pool stratum+tcp://rigor.pool.axehub.app:3339 --wallet YOUR_RIGOR_ADDRESS
```

Any other rgrpow01 pool works too: point `--pool` at it and use that pool's address format.

On NVIDIA nothing extra is needed. On an AMD card on Linux take the `linux-x64-amd` package
and start with `run.sh` (as root, or as a member of the `render` group): it runs rgrpow01
through the bundled OpenCL runtime, with Vulkan as a fallback. Hive OS does the same, and
the Docker `amd` image runs it through OpenCL. On Windows an AMD card runs it through
Vulkan. On Hive OS set the **Hash algorithm** field to `rgrpow01`. The 1% dev fee applies
the same way.

### Mining NEB (nebhash)

nebhash is a **GPU-only** algorithm — NVIDIA (CUDA; GTX 16xx and newer, including RTX 50xx —
GTX 10xx is not supported) or discrete AMD (OpenCL on Windows, Linux and Hive OS); it has no CPU or Vulkan form.
AxeHub runs a nebhash pool (0% fee, solo) — use your NEB address as the wallet:

```
--algo nebhash --pool stratum+tcp://neb.pool.axehub.app:3341 --wallet YOUR_NEB_ADDRESS
```

Any other nebhash pool works too: point `--pool` at it and use that pool's address format;
the miner picks the pool's protocol on its own. From block 30420 on, a pool must support the
new rule. If a pool sends no work, the log says so.

**NEB network upgrade at block 30420:** from 2.3.2 the miner follows the new rule as
soon as the pool sends jobs for it — no restart, no new flags. 2.3.1 and earlier will not mine
nebhash correctly after block 30420, so update before it.

nebhash needs the network's dataset file (16 MB). The miner fetches it once on first use and
keeps it beside the binary; on a rig without internet, copy the file there and pass
`--neb-dataset FILE`. On an AMD card take the `linux-x64-amd` package and start with `run.sh`
(as root, or as a member of the `render` group). `--tune` works for nebhash as for the other
algorithms (NVIDIA: clocks; AMD on Linux: power cap). On Hive OS set the **Hash algorithm** field to `nebhash`. The 1% dev fee applies the same way.

By default nebhash uses the card's free GPU memory, less a reserve, to mine faster. On a card
that also drives a display or is shared with other programs, cap it with `--neb-table-mb N`
(MiB; or `neb_table_mb = N` in the config); `0` turns the extra memory use off.

### Mining Proxima (blake2b-256z)

blake2b-256z is a **GPU-only** algorithm — NVIDIA (CUDA) or discrete AMD (OpenCL on Windows, Linux and Hive OS);
it has no CPU or Vulkan form. AxeHub runs a blake2b-256z pool (1% fee, PPLNS):

```
--algo blake2b-256z --pool stratum+tcp://prox.pool.axehub.app:4342 --wallet YOUR_ACCOUNT_ID
```

Any other blake2b-256z pool works too: point `--pool` at it and use the account ID that pool gives you as the wallet.

On an AMD card take the `linux-x64-amd` package and start with `run.sh` (as root, or as a
member of the `render` group). `--tune` works for blake2b-256z as for the other algorithms.
On Hive OS set the **Hash algorithm** field to `blake2b-256z`. The 1% dev fee applies the
same way.

### Mining Mercatura (mercahash)

mercahash is a **GPU-only** algorithm — NVIDIA (CUDA) or discrete AMD (OpenCL on Windows, Linux and Hive OS);
it has no CPU or Vulkan form. Mine it on AxeHub Pool (0% fee, solo) with your Mercatura
address as the wallet:

```
--algo mercahash --pool stratum+tcp://mca.pool.axehub.app:3340 --wallet YOUR_MCA_ADDRESS
```

Any other mercahash pool works too: point `--pool` at it and use the account ID that pool
gives you as the wallet.

`--algo mca` is accepted as a short alias. On an AMD card take the `linux-x64-amd` package and
start with `run.sh` (as root, or as a member of the `render` group). `--tune` works for
mercahash as for the other algorithms. On Hive OS set the **Hash algorithm** field to
`mercahash`. The 1% dev fee applies the same way.

### Mining QUBIQOIN (kryptohash)

kryptohash is a **GPU-only** algorithm — NVIDIA (CUDA) or discrete AMD (OpenCL on Windows, Linux and Hive OS);
it has no CPU or Vulkan form. Mine it on AxeHub Pool (1% fee, PPLNS on `:4344`, or 0% fee, solo on `:3344`) with your QUBIQOIN (`qbq1...`)
address as the wallet:

```
--algo kryptohash --pool stratum+tcp://qbq.pool.axehub.app:4344 --wallet YOUR_QBQ_ADDRESS
```

Any other kryptohash pool works too: point `--pool` at it and use that pool's address format.

`--algo qbq` and `--algo qubiqoin` are accepted as aliases. Ready-to-edit launchers are in `examples/` (`start_qbq.bat`/`.sh`, `start_dual_qbq_prox.bat`/`.sh`, `start_dual_qbq_rigor.bat`/`.sh`, `start_dual_qbq_cap.bat`/`.sh`, `start_dual_qbq_numen.bat`/`.sh`). On an AMD card take the `linux-x64-amd` package and
start with `run.sh` (as root, or as a member of the `render` group). `--tune` works for
kryptohash as for the other algorithms. On Hive OS set the **Hash algorithm** field to
`kryptohash` (or `qbq` / `qubiqoin`). The 1% dev fee applies the same way.

### Mining Tenrai (tenq)

tenq is a **GPU-only** algorithm — NVIDIA (CUDA) or discrete AMD (OpenCL on Windows, Linux, Hive OS, and RaveOS);
it has no CPU or Vulkan form. Point `--pool` at any Tenrai pool using TLS (`stratum+tls://`):

```
--algo tenq --pool stratum+tls://YOUR_TENRAI_POOL:PORT --wallet YOUR_TRAI_ADDRESS
```

`--algo tenrai` and `--algo trai` are accepted as aliases. Ready-to-edit launchers are in `examples/` (`start_trai.bat`/`.sh` and `start_dual_trai_*.bat`/`.sh`). On an AMD card take the `linux-x64-amd` package and start with `run.sh` (as root, or as a member of the `render` group). `--tune` works for tenq as for the other algorithms. On Hive OS or RaveOS set the algorithm to `tenq` (or `tenrai` / `trai`). The 1% dev fee applies the same way.

### Mining Kvanta5 (randomx-kv5)

randomx-kv5 is a **CPU-only** RandomX v2 algorithm at **0% dev fee** (zero GPU libraries loaded on Windows and Linux). Mine it on AxeHub Pool (0% fee, solo on `:3337`, 1% fee, PPLNS on `:4337`, or TLS on `:13337`):

```
--algo randomx-kv5 --pool kv5.pool.axehub.app:3337 --wallet YOUR_KV5_WALLET
```

`--algo kv5`, `--algo kvanta5`, and `--algo rx/kv5` are accepted as aliases. Use `--cpu-threads N` to override automatic thread selection.

### Dual mining (nineteen GPU pairs)

Mine two algorithms at the same time on the same GPU (NVIDIA CUDA — including concurrent
`nebhash + mercahash`, `kryptohash + mercahash`, and `tenq + mercahash` on 8 GB VRAM cards — and discrete AMD OpenCL on Windows, Linux, Hive OS, and RaveOS).
Supported pairs:

- `blake2b-256z + mercahash` (`--algo blake2b-256z --dual-algo mercahash`)
- `rgrpow01 + mercahash` (`--algo rgrpow01 --dual-algo mercahash`)
- `whirlpool + mercahash` (`--algo whirlpool --dual-algo mercahash`)
- `poscan + mercahash` (`--algo poscan --dual-algo mercahash`)
- `nebhash + mercahash` (`--algo nebhash --dual-algo mercahash`)
- `nebhash + blake2b-256z` (`--algo nebhash --dual-algo blake2b-256z`)
- `nebhash + rgrpow01` (`--algo nebhash --dual-algo rgrpow01`)
- `nebhash + poscan` (`--algo nebhash --dual-algo poscan`)
- `nebhash + whirlpool` (`--algo nebhash --dual-algo whirlpool`)
- `kryptohash + blake2b-256z` (`--algo kryptohash --dual-algo blake2b-256z`)
- `kryptohash + rgrpow01` (`--algo kryptohash --dual-algo rgrpow01`)
- `kryptohash + whirlpool` (`--algo kryptohash --dual-algo whirlpool`)
- `kryptohash + poscan` (`--algo kryptohash --dual-algo poscan`)
- `kryptohash + mercahash` (`--algo kryptohash --dual-algo mercahash`)
- `tenq + blake2b-256z` (`--algo tenq --dual-algo blake2b-256z`)
- `tenq + rgrpow01` (`--algo tenq --dual-algo rgrpow01`)
- `tenq + whirlpool` (`--algo tenq --dual-algo whirlpool`)
- `tenq + poscan` (`--algo tenq --dual-algo poscan`)
- `tenq + mercahash` (`--algo tenq --dual-algo mercahash`)

```
--algo nebhash --pool stratum+tcp://neb.pool.axehub.app:3341 --wallet YOUR_NEB_ADDRESS \
  --dual-algo mercahash --dual-pool stratum+tcp://mca.pool.axehub.app:3340 --dual-wallet YOUR_MCA_ADDRESS \
  --dual-pass x --dual-split auto
```

- **`--dual-split SPEC`** (`dual_split` in config, default `50`): accepts `auto`, a global percentage `10..90`, or per-GPU specs (e.g. `45,60` or `0:45,1:auto`), and can be adjusted live (`l` in the panel or via HTTP `POST /api/axehub/v1/dual/split`).
- **Triple-Mining:** combine any GPU dual-mining pair with CPU RandomX (`--xmr-pool` + `--xmr-wallet`, 0% dev fee).
- **Mixed rigs (`--dual-gpus 0,2` / `dual_gpus = 0,2`):** run dual mining on the listed cards while the remaining cards in `--gpus` mine the primary `--algo` solo in the same process.
- **`--tune` in dual mode (`hashrate|efficiency|balanced|profit`):** tunes `clock x split` per GPU for the joint output and efficiency of both algorithms, saving separate `<conf>.dual_<algo1>_<algo2>.clock` and `.split` profiles while keeping `auto` dynamic adaptation active across `nebhash` model-class changes.
- **Automatic pool-outage fallback:** if either pool is temporarily unavailable, the miner redirects full GPU capacity to the active algorithm and returns smoothly to the configured split once the connection recovers.
- Optional flags: `--dual-pass P` (default `x`), `--dual-worker NAME`, `--dual-fallback h:p[,h:p...]`, `--dual-min-hashrate RATE[,S]`, and `--dual-vram-mb N` (MiB memory cap for `mercahash`, default: auto).

Config file equivalents (also usable in Hive OS **Extra config arguments**): `dual_algo`, `dual_pool`, `dual_wallet`, `dual_pass`, `dual_worker`, `dual_fallback`, `dual_split`, `dual_gpus`, `dual_min_hashrate`, and `dual_vram_mb`. The live status panel, HTTP API, Prometheus `/metrics`, Hive OS, and mmpOS stats report both algorithms. The 1% disclosed dev fee applies to each GPU algorithm.

### Mining through a SOCKS5 proxy

```
--proxy socks5://host:port
--proxy socks5://user:password@host:port
```

or `proxy = socks5://user:password@host:port` in `axehub-miner.conf`. Every pool connection
then goes through the proxy — all algorithms, the dev fee, fallback pools, Monero dual-mine
and the one-time nebhash dataset download — and the pool name is resolved at the proxy
(`socks5h://` is accepted and means the same). If the proxy is unreachable the miner reports
it and retries; it never connects around the proxy. The proxy password is not shown in the
log, the status page or `--report`.

- **Docker:** `-e PROXY=socks5://user:password@host:port`.
- **Hive OS:** put `proxy = socks5://user:password@host:port` in the flight sheet's
  **Extra config arguments** field.
- **Windows:** the nebhash dataset download through the proxy uses the `curl.exe` that
  ships with Windows 10 and 11 (`C:\Windows\System32`), whatever else is on `PATH`.
- In the config file a value ends at `#` (the rest of the line is a comment), so a proxy
  password stored there must not contain `#`; pass such a password with `--proxy` instead.
  Every other character (`@ : / % ; = " '`, spaces) works.

### Mining on the CPU

The CPU is a first-class backend (any x86-64). Turn it on in any of these ways:

```
--backend cpu          # CPU only, no GPU
--backend auto,cpu     # GPU and CPU at the same time
--cpu                  # shorthand: add the CPU on top of the default GPU backends
--cpu-threads N        # worker threads (omit or 0 = auto, leaves one core free)
```

or in `axehub-miner.conf` set `backend = cpu` (or `auto,cpu`), or
`cpu_threads = auto` (or a number). CPU mining honors `--algo` for whirlpool, bc3hash,
sha3-256t, qpow and randomx-kv5 (poscan, rgrpow01, nebhash, blake2b-256z, mercahash, kryptohash and tenq are GPU-only); bc3hash on the CPU
runs on any processor (AVX2 makes it faster). On Windows and Linux, GPU libraries are loaded
on demand, so CPU-only mining works on hosts without GPU drivers installed. It is much slower than a GPU —
use it on machines without one, or to mine on spare cores alongside the GPU.

## Verify the build

```sh
axehub-miner --selftest                  # CapStash (Whirlpool)
axehub-miner --algo bc3hash --selftest   # BitcoinIII (bc3hash)
axehub-miner --algo sha3-256t --selftest # BitcoinIII (pre-fork)
axehub-miner --algo qpow --selftest      # Quantus (qpow)
axehub-miner --algo poscan --selftest    # Numen (poscan)
axehub-miner --algo rgrpow01 --selftest  # RIGOR (rgrpow01)
axehub-miner --algo nebhash --selftest   # NEB (nebhash; needs its dataset file)
axehub-miner --algo blake2b-256z --selftest # Proxima (blake2b-256z)
axehub-miner --algo mercahash --selftest    # Mercatura (mercahash)
axehub-miner --algo kryptohash --selftest   # QUBIQOIN (kryptohash)
axehub-miner --algo tenq --selftest         # Tenrai (tenq)
axehub-miner --algo randomx-kv5 --selftest  # Kvanta5 (randomx-kv5, CPU-only)
```
Runs a bit-exact GPU==CPU correctness check against a known test vector. It must
print `self-test PASS`.

## Supported hardware

- **NVIDIA (CUDA):** GTX 10xx (Pascal), GTX 16xx / RTX 20xx (Turing),
  RTX 30xx (Ampere), RTX 40xx (Ada), RTX 50xx (Blackwell). On Linux keep the bundled `libcap_cuda.so` and `libvulkan.so.1`
  next to the binary — both load from the miner's own directory.
- **AMD / Intel / other:** any Vulkan-capable GPU (`--backend vulkan`). The
  Vulkan loader ships with the miner; you still need your GPU vendor's Vulkan
  driver.
- **CPU:** any x86-64.
- `--backend auto`: NVIDIA → CUDA, everything else → Vulkan (OpenCL for bc3hash, poscan, nebhash, blake2b-256z, mercahash, kryptohash and tenq; CPU for randomx-kv5).
- Integrated GPUs (iGPU/APU) are skipped by default when `--backend auto` or
  `vulkan` picks devices. Add `--vulkan-igpu` (or `vulkan_igpu = 1` in the config) to
  mine on them too.
- **OS:** Windows x64, Linux x86-64 (glibc 2.29+), Hive OS (custom miner package), RaveOS (custom miner package). AMD
  cards mining bc3hash, qpow, poscan, nebhash, blake2b-256z, mercahash, kryptohash or tenq through the bundled OpenCL runtime on Linux,
  Hive OS or RaveOS need glibc 2.35 or newer (Ubuntu 22.04 or newer; on Hive OS an image based on it).

## Key flags (override the conf)

```
--config FILE             use this config instead of axehub-miner.conf
--pool [scheme://]host:port
                          the pool to mine on; prefix with `stratum+ssl://` or
                          `stratum+tls://` for Stratum over TLS
--tls-no-verify           skip TLS certificate verification for TLS pools (config `tls_no_verify`)
--wallet ADDR             your payout address
--pass P                  the pool password (d=1: fixed difficulty 1, whirlpool only)
--worker NAME             names this rig to the pool
--fallback h:p[,h:p...]   backup pools, same algorithm; fails back to the first
--proxy socks5://[user:pass@]host:port
                          send every connection through a SOCKS5 proxy
                          (config `proxy`)
--algo NAME               whirlpool | bc3hash | sha3-256t | qpow | poscan | rgrpow01 |
                          nebhash | blake2b-256z | mercahash | kryptohash | tenq | randomx-kv5
--dual-algo ALGO          GPU dual-mine ALGO alongside --algo (CUDA, discrete AMD OpenCL):
                          mercahash | blake2b-256z | rgrpow01 | poscan | whirlpool (see "Dual mining")
--dual-pool host:port     stratum pool for the secondary algorithm (config `dual_pool`)
--dual-wallet ADDR        payout address for the secondary algorithm (config `dual_wallet`)
--dual-pass P             pool password for the secondary algorithm (default `x`, config `dual_pass`)
--dual-worker NAME        worker name for the secondary algorithm (config `dual_worker`)
--dual-fallback h:p[,...] backup pools for the secondary algorithm (config `dual_fallback`)
--dual-split SPEC         auto, 10..90, or per-GPU (e.g. 45,60 or 0:45,1:auto; config `dual_split`)
--dual-gpus 0,2           subset of GPUs for dual mode; other cards mine solo (config `dual_gpus`)
--dual-vram-mb N          memory cap (MiB) for mercahash in dual mode (default: auto, config `dual_vram_mb`)
--neb-dataset FILE        the nebhash dataset file (default: found beside the miner, or
                          fetched once)
--neb-table-mb N          limit the GPU memory (MiB) nebhash may use to mine faster
                          (0 = off; default: free memory less a reserve)
--backend LIST            auto | cuda | opencl | vulkan | cpu, comma-separated
                          (e.g. auto,cpu)
--gpus 0,1                use only these device indices (default: all)
--cpu                     add the CPU as a mining device (see "Mining on the CPU")
--cpu-threads N           CPU worker threads (0 or omitted = auto)
--cpu-wait on|off         on (default): the miner sleeps while a card works instead of
                          keeping a CPU core busy for it; off keeps the busy-wait
                          (config `cpu_wait`)
--tune MODE               find + save the best operating point for MODE, then exit
                          (NVIDIA: core + memory clock; AMD on Linux: power cap;
                          admin on Windows, root on Linux and Hive OS)
                          MODE = hashrate | efficiency | balanced | profit | performance
                          (profit needs --kwh + --rev; performance is NVIDIA-only: a safe
                          automatic core-clock overclock, each step verified bit-exact,
                          returned to default when the miner exits)
--no-tui                  plain scrolling log (headless / service use)
--selftest                bit-exact correctness gate
--list-algos              print the algorithms and their backends, then exit
--list-devices            print the devices the miner sees, then exit
--version                 print the version, then exit
--temp C                  pause a device above core temp C, resume 5 below
--mem-temp C              pause a device at VRAM/hotspot temp C (50..115, 0/off; config `mem_temp`)
--fan SPEC                per-GPU fixed fan speed % (restored on exit; config `fan`)
--target-temp SPEC        per-GPU closed-loop target temperature C (restored on exit; config `target_temp`)
--cclock SPEC             manual per-GPU core clock lock (MHz, restored on exit; config `cclock`)
--mclock SPEC             manual per-GPU memory clock lock (MHz, restored on exit; config `mclock`)
--coff SPEC               manual per-GPU core clock offset (MHz; alias `--cclock-offset`)
--moff SPEC               manual per-GPU memory clock offset (MHz; alias `--mclock-offset`)
--pl SPEC                 manual per-GPU power limit (W, restored on exit; alias `--power-limit`)
--oc-live                 enable live GPU tuning controls via the Web UI / Fleet panel (saves `.oc` profile)
--reset-oc                reset saved `.oc` profile and restore default GPU clocks/limits
--core-delay SEC          startup delay in seconds (0..120) before applying locked clocks/offsets (config `core_delay`)
--keep-display-rate       Windows: preserve high-refresh display behavior when low memory locks are applied (config `keep_display_rate`)
--gpu-usage SPEC          per-GPU duty cycle limit 10..100% for desktop responsiveness (e.g. `0:70,1:100`; config `gpu_usage`)
--gpu-watchdog PCT[,S]    per-GPU soft watchdog (0/off disables; config `gpu_watchdog`)
--min-hashrate RATE[,S]   restart if total rate stays below RATE for S s (config `min_hashrate`)
--dual-min-hashrate RATE[,S]
                          same minimum-hashrate watchdog for the dual coin (config `dual_min_hashrate`)
--kwh PRICE               electricity rate per kWh for live cost display (and `--tune profit`)
--kwh-night PRICE@HH:MM-HH:MM
                          optional off-peak electricity tariff window (config `kwh_night`)
--schedule HH:MM-HH:MM:ACT[,...]
                          time-based action schedule (e.g. `09:00-17:00:usage=60,23:00-07:00:fan=55`; config `schedule`)
--profile-schedule HH:MM=a.conf[,...]
                          switch between config profiles on a schedule (config `profile_schedule`)
--profit-switch FILE.json[,MIN]
                          optional local profitability profile switcher (config `profit_switch`)
--auto-switch FILE.json[,MIN]
                          opt-in API-driven algo/coin profile switcher (see `examples/autoswitch_example.json`)
--autoswitch-init [FILE.json]
                          generate a starter auto-switch JSON template beside the config
--idle-mine SEC           pause mining on desktop activity and resume after SEC seconds
--pool-fastest            pick the lowest-latency pool/fallback endpoint at startup
--stats-csv FILE[,SEC]    append periodic telemetry snapshots to a CSV log
--shutdown-temperature C  power the host off if a device reaches C (off by default)
--watchdog-timeout S      restart if a device makes no progress for S seconds
                          (off by default)
--benchmark [S]           offline single-algo benchmark scorecard (default 20 s; no pool/wallet)
--benchmark-all [S]       offline benchmark across supported algorithms
--benchmark-json FILE     write benchmark results to JSON
--fleet h1:p1[,h2:p2...]  enable the LAN **Fleet** dashboard tab in the Web UI (config `fleet`)
--webhook URL             Discord, Telegram, or generic JSON alerts (config `webhook`)
--webhook-interval MIN    periodic webhook status interval (config `webhook_interval`)
--webhook-test            send a test webhook message and exit
--log-file PATH           also append the log here (rotated)
--report [PATH]           write a diagnostic bundle with the wallet and password hidden
--http PORT               status page + API, localhost only
                          (/1/summary, /2/summary, /metrics)
--http-bind MODE|IP       bind address: `localhost` (default), `lan`, or a specific IPv4
                          adapter address (config `http_bind`); on LAN/IPv4 anyone able to
                          reach the port can read status, including wallet and worker name
--http-token SEC          required before the API or the status page may change
                          anything (pool, wallet, worker, pause, temperature limit,
                          tune, save, restart); without it those are refused,
                          read-only status stays open
```

## Dev fee

This build mines **1%** of the time to the developer's address (disclosed, and
announced in the log) on whirlpool, bc3hash, qpow, poscan, rgrpow01, nebhash, blake2b-256z, mercahash, kryptohash and tenq. The other 99% goes
entirely to your configured wallet.

**Kvanta5 (`randomx-kv5`)** and the optional **Monero (XMR) dual/triple-mine (`rx/0`) carry no dev fee (0%)**. (On AxeHub Pool, KV5 solo is 0% pool fee and KV5 PPLNS is 1% pool fee.)

## Monero (XMR) dual-mine / Triple-Mining (optional)

Spare CPU cores can mine **Monero (RandomX, `rx/0`)** at the same time the GPU mines
solo or dual — extra revenue at **0% dev fee** (100% of the XMR goes to your
wallet). Off by default; enable it by setting `xmr_pool` + `xmr_wallet` in
`axehub-miner.conf` (or `--xmr-pool` / `--xmr-wallet`). Needs ~2 GB RAM for the
RandomX dataset.

## Antivirus note

Like every crypto miner, this binary may be flagged by heuristic/ML antivirus
engines — it is not malware. If your AV quarantines it, add a folder exception.
The build is code-protected; please do not repackage it.

## License

Proprietary — **all rights reserved**. The binaries are provided under the
end-user terms in [`LICENSE.txt`](LICENSE.txt) (binary-only; no reverse
engineering, modification, or redistribution). Third-party components and their
licenses are listed in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt); the packages
with the AMD runtime also carry its license texts in `THIRD-PARTY-LICENSES-amd.txt`.
