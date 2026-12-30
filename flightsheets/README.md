# Hive OS Flight Sheet Templates

Ready-made 1-click Hive OS Flight Sheet JSON templates for **AxeHub Miner v2.9.2** (14 single-coin sheets + 19 dual-mining sheets).

Every template points Hive OS at the official Custom Miner package:
`https://github.com/dwespl/axehub-miner/releases/download/v2.9.2/axehub-miner-2.9.2.tar.gz`

![Hive OS Flight Sheet JSON import](hiveos-import.gif)

## How to Import in Hive OS

1. Download or copy the raw contents of any `.json` file from this folder (or from [axehub.app/flightsheets/](https://axehub.app/flightsheets/)).
2. In Hive OS, open **Flight Sheets** → **Add New Flight Sheet** → **Import from Clipboard**.
3. Paste the JSON and select a matching **Wallet** (or replace `%WAL%` with your wallet address).
   - For **Proxima (PROX)**, use your 64-hex PROX address.
   - For **Quantus (QTC)**, replace `YOUR_QPOW_POOL_HOST:PORT` with your `qpow` pool endpoint.
   - For **Tenrai (TRAI)**, replace `YOUR_TENRAI_POOL:PORT` with your `tenq` TLS pool endpoint.
   - For **dual-mining** sheets, edit the miner config and replace `REPLACE_WITH_YOUR_<TICKER2>_ADDRESS` with your second coin's wallet address.
4. Click **Create Flight Sheet** and apply it to your rig.

For full coin-by-coin setup guides, see [axehub.app/how-to-mine/](https://axehub.app/how-to-mine/).

## Single-Coin Flight Sheets (14)

| File | Coin | Algorithm | Pool (`host:port`) | Pass |
|---|---|---|---|---|
| [`axehub-kv5-solo.json`](axehub-kv5-solo.json) | KV5 (Solo) | `randomx-kv5` | `kv5.pool.axehub.app:3337` | `x` |
| [`axehub-kv5-pplns.json`](axehub-kv5-pplns.json) | KV5 (PPLNS) | `randomx-kv5` | `kv5.pool.axehub.app:4337` | `x` |
| [`axehub-trai-solo.json`](axehub-trai-solo.json) | TRAI (Solo) | `tenq` | `stratum+tls://YOUR_TENRAI_POOL:PORT` | `x` |
| [`axehub-qbq-pplns.json`](axehub-qbq-pplns.json) | QBQ (PPLNS) | `kryptohash` | `qbq.pool.axehub.app:4344` | `x` |
| [`axehub-qbq-solo.json`](axehub-qbq-solo.json) | QBQ (Solo) | `kryptohash` | `qbq.pool.axehub.app:3344` | `x` |
| [`axehub-prox-pplns.json`](axehub-prox-pplns.json) | PROX (PPLNS) | `blake2b-256z` | `prox.pool.axehub.app:4342` | `x` |
| [`axehub-neb-solo.json`](axehub-neb-solo.json) | NEB (Solo) | `nebhash` | `neb.pool.axehub.app:3341` | `x` |
| [`axehub-numn-pplns.json`](axehub-numn-pplns.json) | NUMN (PPLNS) | `poscan` | `numen.pool.axehub.app:4343` | `x` |
| [`axehub-bc3-pplns.json`](axehub-bc3-pplns.json) | BC3 (PPLNS) | `bc3hash` | `bc3.pool.axehub.app:4338` | `x` |
| [`axehub-bc3-solo.json`](axehub-bc3-solo.json) | BC3 (Solo) | `bc3hash` | `bc3.pool.axehub.app:3338` | `x` |
| [`axehub-cap-solo.json`](axehub-cap-solo.json) | CAP (Solo) | `whirlpool` | `cap.pool.axehub.app:3336` | `x` |
| [`axehub-rigor-solo.json`](axehub-rigor-solo.json) | ORU (Solo) | `rgrpow01` | `rigor.pool.axehub.app:3339` | `x` |
| [`axehub-mca-solo.json`](axehub-mca-solo.json) | MCA (Solo) | `mercahash` | `mca.pool.axehub.app:3340` | `x` |
| [`axehub-qtc-qpow.json`](axehub-qtc-qpow.json) | QTC | `qpow` | `YOUR_QPOW_POOL_HOST:PORT` | `x` |

## Dual-Mining Flight Sheets (19)

Each dual template sets `dual_split = auto` and `pass = x`. Replace `REPLACE_WITH_YOUR_<TICKER2>_ADDRESS` in `user_config` with your second coin's address before applying to a rig.

| File | Pair | Primary Algo / Pool | Secondary Algo / Pool | Pass |
|---|---|---|---|---|
| [`axehub-dual-qbq-prox.json`](axehub-dual-qbq-prox.json) | QBQ + PROX | `kryptohash` — `qbq.pool.axehub.app:4344` | `blake2b-256z` — `prox.pool.axehub.app:4342` | `x` |
| [`axehub-dual-qbq-numn.json`](axehub-dual-qbq-numn.json) | QBQ + NUMN | `kryptohash` — `qbq.pool.axehub.app:4344` | `poscan` — `numen.pool.axehub.app:4343` | `x` |
| [`axehub-dual-qbq-cap.json`](axehub-dual-qbq-cap.json) | QBQ + CAP | `kryptohash` — `qbq.pool.axehub.app:4344` | `whirlpool` — `cap.pool.axehub.app:3336` | `x` |
| [`axehub-dual-qbq-rigor.json`](axehub-dual-qbq-rigor.json) | QBQ + ORU | `kryptohash` — `qbq.pool.axehub.app:4344` | `rgrpow01` — `rigor.pool.axehub.app:3339` | `x` |
| [`axehub-dual-neb-prox.json`](axehub-dual-neb-prox.json) | NEB + PROX | `nebhash` — `neb.pool.axehub.app:3341` | `blake2b-256z` — `prox.pool.axehub.app:4342` | `x` |
| [`axehub-dual-neb-numn.json`](axehub-dual-neb-numn.json) | NEB + NUMN | `nebhash` — `neb.pool.axehub.app:3341` | `poscan` — `numen.pool.axehub.app:4343` | `x` |
| [`axehub-dual-neb-rigor.json`](axehub-dual-neb-rigor.json) | NEB + ORU | `nebhash` — `neb.pool.axehub.app:3341` | `rgrpow01` — `rigor.pool.axehub.app:3339` | `x` |
| [`axehub-dual-neb-mca.json`](axehub-dual-neb-mca.json) | NEB + MCA | `nebhash` — `neb.pool.axehub.app:3341` | `mercahash` — `mca.pool.axehub.app:3340` | `x` |
| [`axehub-dual-cap-mca.json`](axehub-dual-cap-mca.json) | CAP + MCA | `whirlpool` — `cap.pool.axehub.app:3336` | `mercahash` — `mca.pool.axehub.app:3340` | `x` |
| [`axehub-dual-numn-mca.json`](axehub-dual-numn-mca.json) | NUMN + MCA | `poscan` — `numen.pool.axehub.app:4343` | `mercahash` — `mca.pool.axehub.app:3340` | `x` |
| [`axehub-dual-prox-mca.json`](axehub-dual-prox-mca.json) | PROX + MCA | `blake2b-256z` — `prox.pool.axehub.app:4342` | `mercahash` — `mca.pool.axehub.app:3340` | `x` |
| [`axehub-dual-rigor-mca.json`](axehub-dual-rigor-mca.json) | ORU + MCA | `rgrpow01` — `rigor.pool.axehub.app:3339` | `mercahash` — `mca.pool.axehub.app:3340` | `x` |
| [`axehub-dual-trai-prox.json`](axehub-dual-trai-prox.json) | TRAI + PROX | `tenq` — `YOUR_TENQ_POOL_HOST:PORT` | `blake2b-256z` — `prox.pool.axehub.app:4342` | `x` |
| [`axehub-dual-trai-rigor.json`](axehub-dual-trai-rigor.json) | TRAI + ORU | `tenq` — `YOUR_TENQ_POOL_HOST:PORT` | `rgrpow01` — `rigor.pool.axehub.app:3339` | `x` |
| [`axehub-dual-trai-cap.json`](axehub-dual-trai-cap.json) | TRAI + CAP | `tenq` — `YOUR_TENQ_POOL_HOST:PORT` | `whirlpool` — `cap.pool.axehub.app:3336` | `x` |
| [`axehub-dual-trai-numn.json`](axehub-dual-trai-numn.json) | TRAI + NUMN | `tenq` — `YOUR_TENQ_POOL_HOST:PORT` | `poscan` — `numen.pool.axehub.app:4343` | `x` |
| [`axehub-dual-trai-mca.json`](axehub-dual-trai-mca.json) | TRAI + MCA | `tenq` — `YOUR_TENQ_POOL_HOST:PORT` | `mercahash` — `mca.pool.axehub.app:3340` | `x` |
| [`axehub-dual-qbq-mca.json`](axehub-dual-qbq-mca.json) | QBQ + MCA | `kryptohash` — `qbq.pool.axehub.app:4344` | `mercahash` — `mca.pool.axehub.app:3340` | `x` |
| [`axehub-dual-neb-cap.json`](axehub-dual-neb-cap.json) | NEB + CAP | `nebhash` — `neb.pool.axehub.app:3341` | `whirlpool` — `cap.pool.axehub.app:3336` | `x` |

## Links

- Interactive Flight Sheet builder and copy buttons: [https://axehub.app/flightsheets/](https://axehub.app/flightsheets/)
- Step-by-step mining guides: [https://axehub.app/how-to-mine/](https://axehub.app/how-to-mine/)
- AxeHub Miner releases: [https://github.com/dwespl/axehub-miner/releases/latest](https://github.com/dwespl/axehub-miner/releases/latest)
