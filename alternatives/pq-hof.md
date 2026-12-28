# `pq-hof` ("Hair on Fire") — Rapid Hybrid Post-Quantum Orbit Upgrade

*A concise summary of the `pq-hof` design compared in [`../README.md`](../README.md).*

## Core Idea

`pq-hof` (**Hair on Fire**) fuses **`PQ-Orbit`'s Core + Orbit attesting set** with **`pq-fast`'s single-fork live hybrid BLS/PQ rollout and APR incentive pull**. It is designed for an emergency ("hair on fire") deployment where Ethereum must preserve **12.8-minute on-chain finality on day one** without waiting through `PQ-Orbit`'s two-fork (`Heze` → `Izar`) multi-month registration runway or forcibly exiting unregistered validators.

## Key Mechanisms

1. **Single-fork launch on Gloas (zero forced exits):** Eliminates `PQ-Orbit`'s separate `Heze` pre-registration fork, 73-day forced-exit withdrawal lockup, and `0x00` credential freeze. Existing validators continue operating uninterrupted on BLS while `proposer_lookahead` is preserved across the fork.
2. **Core (`7,168`) + Orbit (`1,024`) + 8,192 ETH MaxEB (EIP-8561):** Adopts `PQ-Orbit`'s two-tier attesting set immediately at the fork (`8,192` unaggregated attestations/epoch, ~566 KB/block, single subnet ~48 KB/s). Because Casper FFG finality and LMD-GHOST run solely over the `7,168`-validator Core, **12.8-minute on-chain finality and Fast Confirmation work from slot 0**.
3. **Live EL registration + PQ Core tie-breaking:** Zero-fee EIP-8483 EL predeploy contracts (`0x05` / `0x06`) activate keys in 2 epochs (~12.8 min) with **zero Core churn** for existing Core validators upgrading in place. All 7,168 Core seats can register in **7 EL blocks (~84 seconds)**, and a 1-line PQ tie-breaker lets PQ validators outrank equal-balance BLS validators for Core seats.
4. **APR incentive pull + emergency BLS kill-switch:** A self-terminating PQ APR bonus pulls Core, Orbit, and proposers onto `leanXMSS` rapidly. Once > 66.7% of Core stake has migrated (potentially within days of a single fork), an emergency Core-only soft fork can disable BLS immediately if quantum hardware emerges suddenly.

## Strengths & Trade-Offs vs. `pq-das`

| Dimension | `pq-hof` | `pq-das` |
|---|---|---|
| **On-chain Casper FFG finality today** | **12.8 minutes** (Core stake only) | ~26.2 hours → 38m → 12.8m (full 44M ETH) |
| **Exchange / supernode finality today** | 12.8 minutes (Core stake only) | **12s FCR / 6.4m slashable finality over ALL 44M ETH** |
| **Accountable safety** | **$1/3$ of Core stake only** (~7,168 largest validators) | **Full $1/3$ of all 44M ETH** (on-chain & off-chain) |
| **Validator equality & solo-staker variance** | Two-tier caste (Orbit solo stakers sampled ~1/852 epochs) | **Flat validator set** (100% attest every epoch, ~1/108 audit) |
| **Weak Subjectivity period** | Shortened (~5.4–5.8 days, Core-only) | **Unchanged from Gloas (~1–2 weeks, full 44M ETH)** |
| **Protocol & state complexity** | High (Core ranking, Core entry/exit churn, Orbit sampling, 8,192 MaxEB) | **Minimal** (no castes, no churn queues; standard shuffling) |

**Why `pq-das` evolved beyond `pq-hof`:** `pq-hof` achieves day-one 12.8-minute on-chain finality by splitting Ethereum into a privileged Core of 7,168 large validators and a sidelined Orbit — reducing accountable safety and Weak Subjectivity to Core stake alone and giving small solo stakers ~8× higher reward variance. `pq-das` avoids validator castes altogether, preserving full 44M-ETH accountable safety while giving exchanges and bridges **even faster** confirmation (12s FCR / 6.4m slashable finality) via PeerDAS-style supernodes.
