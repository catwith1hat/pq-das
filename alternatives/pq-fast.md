# `pq-fast` — Withdrawal-Clock Post-Quantum Upgrade

*A concise summary of the `pq-fast` design compared in [`../README.md`](../README.md).*

## Core Idea

`pq-fast` upgrades Ethereum's Beacon Chain to post-quantum consensus (`leanXMSS` + hash-based VRF) in a **single hard fork** on top of Gloas — without `PQ-Orbit`'s two-tier Core/Orbit caste system, without forced exits of unregistered validators, and without waiting for recursive STARK signature aggregation (`leanVM`).

Rather than having all ~880,000 validators broadcast every epoch across 128 subnets (as in [`pq-das`](../README.md)), `pq-fast` strictly throttles on-chain **and** P2P attestation volume to **`8,192` validators per epoch** (~256/slot, ~567 KB/block, ~48 KB/s total network bandwidth) via a deterministic **withdrawal-clock sweep**.

## Key Mechanisms

1. **Immediate end of BLS attestation aggregation:** BLS and `leanXMSS` share identical unaggregated containers (`ConsensusSignature`), eliminating BLS's block-space subsidy on day one and re-enabling attester slashings (resolving EIP-8560's 131k-validator mass-slashing surface).
2. **Shuffled-ring withdrawal-clock sweep (`8,192` validators/epoch):** A deterministic state cursor sweeps through a per-cycle shuffled permutation of all active validators. Every validator — whether a 32 ETH solo staker or a 2,048 ETH institution — attests **exactly once per clock cycle** with **zero sampling variance** and no operator index clustering.
3. **Clock-Cycle Casper FFG:** Casper FFG checkpoints operate per full clock revolution rather than per epoch, accumulating votes until 100% of active stake has had its turn. This preserves **full $1/3$-of-44M-ETH accountable safety** and automatically degenerates into standard 12.8-minute finality once active validators consolidate to $\le 8{,}192$.
4. **Live single-fork EL registration & APR incentive pull:** Zero-fee EIP-8483 EL predeploy contracts (`0x05` validators, `0x06` builders) go live at the fork with `epoch + 2` (~12.8 min) activation, zero forced exits, and a smooth self-terminating PQ APR bonus for both PQ attesters and block proposers.

## Strengths & Trade-Offs vs. `pq-das`

| Dimension | `pq-fast` | `pq-das` |
|---|---|---|
| **Global P2P attestation bandwidth** | **~48 KB/s total** (single subnet) | ~4.95 MB/s across 128 subnets (~47–235 KB/s per lean node) |
| **Validator reward variance** | **Zero** (deterministic 1-per-cycle turn) | Random `1/S` audit (~11.5h average interval today) |
| **Accountable safety** | Full $1/3$ of 44M ETH | Full $1/3$ of 44M ETH |
| **Exchange / bridge finality today** | **~15–23 hours** (99% of stake is silent each epoch) | **12s FCR / 6.4m slashable finality** (Supernode Mode) |
| **On-chain finality today** | ~15–23 hours → 38m → 12.8m | ~26.2 hours → 38m → 12.8m |
| **State complexity** | Requires shuffled clock ring + cursor state | No clock state; standard Phase 0 shuffling across `S` committees |

**Why `pq-das` evolved beyond `pq-fast`:** In `pq-fast`, because 99% of validators stay silent in any given epoch, even well-provisioned exchanges, bridges, and rollup sequencers cannot observe full-stake votes faster than ~15–23 hours until massive validator consolidation occurs. `pq-das` restores **12-second fast confirmation and 6.4-minute full-44M-ETH slashable finality** for supernodes immediately while keeping lean home nodes under ~235 KB/s.
