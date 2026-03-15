# Performance Baselines

## Mainnet (First Full Sync — v0.3.0-alpha)

| Metric | Value |
|--------|-------|
| Total blocks | 13,159,707 |
| Blocks applied | 13,159,705 (99.98%) |
| Replay duration | 1h 58m |
| Average throughput | 1,857 blk/s |
| Byron era speed | 127,000-136,000 blk/s |
| Shelley era speed | 10,000-100,000 blk/s |
| Alonzo era speed | 3,400-10,000 blk/s |
| Babbage/Conway speed | 1,800-3,400 blk/s |
| UTxO count at tip | 11,164,054 |
| Memory (RSS) at tip | 19.7 GB |
| Delegations | 1,687,711 |
| Registered pools | 2,949 |
| Era transitions | All 7 clean |
| Panics | 0 |

## Preview Testnet (v0.2.0-alpha)

| Metric | Value |
|--------|-------|
| Replay throughput | 13,728 blk/s (LSM backend) |
| Mithril import | ~9 min for 4M blocks |
| Memory at tip | ~5.8 GB RSS |
| UTxO store on disk | ~1.8 GB |
| UTxO count | 2,939,027 |
| Blocks synced | 4,109,330 (100%) |
| Validation errors | 0 |

## Mainnet Byron Sync (v0.2.0-alpha)

| Metric | Value |
|--------|-------|
| Blocks synced | 115,493 |
| Byron epoch boundaries | 5 (all EBBs handled) |
| Throughput | 95-115 blk/s (from genesis) |
| Memory | 122 MB RSS |
| Errors | 0 |
