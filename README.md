# `pq-das` — Post-Quantum Distributed Attestation Sampling

**Version:** `v1.1` ([`CHANGELOG.md`](./CHANGELOG.md)) · **Status:** Consensus Spec, Beacon API & 5 Client Implementations Complete

**An economic design and ecosystem upgrade path for post-quantum Ethereum consensus — single fork, zero forced exits, full-stake security, and PeerDAS-style scaling.**

**`pq-das` Overview — Post-Quantum Distributed Attestation Sampling** ([Watch on YouTube](https://youtu.be/XbjLBIrExIc)):

https://github.com/user-attachments/assets/51730aa6-8c56-42b5-85ba-e8703a2fadbb

**Off-Chain Data, On-Chain Teeth — The Slashing Security Argument Behind `pq-das`** ([Watch on YouTube](https://youtu.be/eF6nOCc2qeU)):

https://github.com/user-attachments/assets/cf47279c-c2a0-4a73-b31e-1d96eabf1f3d

---

<!-- TOC -->
- [1. Summary](#1-summary)
- [2. The Post-Quantum Trilemma & Core Idea](#2-the-post-quantum-trilemma--core-idea)
  - [2.1 PeerDAS Applied to Attestations](#21-peerdas-applied-to-attestations)
  - [2.2 How `pq-das` Compares to Alternative Designs](#22-how-pq-das-compares-to-alternative-designs)
- [3. Distributed Auditing Economics (Solving the Free-Rider Problem)](#3-distributed-auditing-economics-solving-the-free-rider-problem)
  - [3.1 Why Honest Broadcasting Strictly Dominates](#31-why-honest-broadcasting-strictly-dominates)
  - [3.2 Proposer Alignment, Builder Quorums & Bribery Resistance](#32-proposer-alignment-builder-quorums--bribery-resistance)
  - [3.3 Missed-Slot Tolerance & Variance](#33-missed-slot-tolerance--variance)
- [4. Voluntary Migration Economics: 3-Week Linear BLS Effective-Balance Modifier](#4-voluntary-migration-economics-3-week-linear-bls-effective-balance-modifier)
  - [4.1 Schedule Calibration & Issuance Impact](#41-schedule-calibration--issuance-impact)
  - [4.2 Two-Sided Pull, Post-Fork Deposits & Transitional Trade-Offs](#42-two-sided-pull-post-fork-deposits--transitional-trade-offs)
- [5. Two-Tier Finality, Exchange Supernodes & Consolidation Scaling](#5-two-tier-finality-exchange-supernodes--consolidation-scaling)
  - [5.1 Scaling Automatically with Validator Consolidation](#51-scaling-automatically-with-validator-consolidation)
  - [5.2 Exchange & Bridge Supernodes: 12s Confirmation, 6.4m Slashable Finality](#52-exchange--bridge-supernodes-12s-confirmation-64m-slashable-finality)
  - [5.3 Lean Nodes & Conservative Sampled Block Abandonment](#53-lean-nodes--conservative-sampled-block-abandonment)
- [6. Ecosystem Upgrade Path & Stakeholder Rollout](#6-ecosystem-upgrade-path--stakeholder-rollout)
  - [6.1 Single-Fork Hybrid Rollout (Zero Forced Exits)](#61-single-fork-hybrid-rollout-zero-forced-exits)
  - [6.2 Simple Validator Clients: Dual-Signature Submission](#62-simple-validator-clients-dual-signature-submission)
  - [6.3 Public-Good Off-Chain `leanXMSS` Aggregation Certificates](#63-public-good-off-chain-leanxmss-aggregation-certificates)
  - [6.4 Stakeholder-by-Stakeholder Experience](#64-stakeholder-by-stakeholder-experience)
- [7. Endgame: BLS Sunset & `leanVM` STARK Aggregation](#7-endgame-bls-sunset--leanvm-stark-aggregation)
- [8. Prior Art & Research Context](#8-prior-art--research-context)
- [9. Alternatives Considered](#9-alternatives-considered)
- [10. Versioning](#10-versioning)
<!-- /TOC -->

---

## 1. Summary

`pq-das` is:

- **A single-fork upgrade to post-quantum Consensus Layer (CL) cryptography** — activating live EL-to-CL key registration (`leanXMSS` + hash-based VRF) directly on Gloas with zero forced exits and no two-tier validator castes.
- **Hybrid BLS + PQ operation with strong zero-issuance economic pull** — keeps BLS and PQ active simultaneously (ending BLS aggregation immediately for parity) while scaling legacy BLS `effective_balance` linearly from `100%` to `60%` over 3 weeks (`21 days` / `4,725` epochs) — creating a permanent `1.67×` PQ-over-BLS APR and proposer/MEV advantage with zero extra ETH issuance.
- **Fair, ungrindable proposer sampling over raw attestation subnets** — instead of aggregating attestations, each proposer fairly and privately samples one committee from the previous slot's raw attestation subnets via its secret VRF reveal (or legacy BLS `randao_reveal`), preventing large pools from exploiting committee-assignment variance.
- **Lean proposer & home-staker bandwidth by construction** — sampling lets proposers and home validators stay on a lean connection (< 235 KB/s) with flat ~563 KB blocks, while $S\times$ scaled audit rewards and penalties keep honest broadcasting across all 128 subnets strictly dominant.
- **Original 32-slot full-stake economic finality** — because 100% of active validators still vote once every 32 slots (1 epoch / 6.4 minutes) with valid, on-chain slashable attestations, supernodes observing all 128 subnets preserve Ethereum's original full-44M-ETH economic finality (plus 12-second fast confirmation) immediately, while on-chain Casper FFG accumulates full-stake finality automatically.
- **Permissionless off-chain `leanXMSS` aggregation for L2s, bridges, and rollups** — lets L2s, bridges, and rollups adopt cutting-edge off-chain `leanXMSS` STARK/ZK attestation aggregation into contract-verifiable certificates immediately, keeping experimental proving systems out of L1 consensus until battle-tested.

---

## 2. The Post-Quantum Trilemma & Core Idea

Today's Ethereum Beacon Chain relies on BLS12-381 signature aggregation to compress ~27,500 attestations per slot (~44M ETH across ~880,000 active validators) into a few hundred bytes on-chain. Hash-based post-quantum signatures (`leanXMSS`, ~2.26 KB each) **cannot be natively aggregated** without heavyweight recursive SNARK/STARK proving. Packing all ~27,500 unaggregated PQ votes into every block would bloat blocks to **~62 MB/slot**, pricing out home stakers overnight.

Existing approaches break this trilemma by sacrificing either **full-stake security** or **fast confirmation**:

- **Two-tier validator castes (`PQ-Orbit` / [`pq-hof`](./alternatives/pq-hof.md)):** Restrict fast finality to a small "Core" set (~7,168 validators) and sideline the rest into an "Orbit". Accountable safety drops to $1/3$ of Core stake only, and `PQ-Orbit` requires two hard forks plus forced-exit deadlines and `0x00` credential lockups.
- **Slow validator rotation ([`pq-fast`](./alternatives/pq-fast.md)):** Have only ~1% of validators attest each epoch (~8,192/epoch). Blocks stay small and accountable safety remains over 100% of ETH, but because 99% of stake stays silent in any given epoch, even well-provisioned exchanges and bridges wait ~23 hours for finality.

### 2.1 PeerDAS Applied to Attestations

In Ethereum's **PeerDAS** blob architecture, massive erasure-coded data moves ephemerally across **128 P2P subnets** while blocks remain small: home nodes sample only a few subnets, while exchanges, bridges, and rollups run supernodes subscribing to all 128.

**`pq-das` applies the exact same economic architecture to post-quantum attestations:**

1. **100% of validators attest every epoch across 128 subnets:** Every slot, all ~27,500 scheduled validators broadcast valid, **on-chain slashable** unaggregated attestations across $S$ dynamic committees per slot ($S = 108$ today, ~255 validators/committee, mapped across the 128 static P2P subnets at ~47 KB/s per subnet).
2. **Proposers stay lean via secret, fair VRF-audited sampling:** Instead of subscribing to all 128 subnets or packing 62 MB into a block, proposer $s + 1$ privately derives **one ungrindable audit committee** (1 of $S$) for slot $s$ from its secret slot VRF reveal (or from its legacy BLS `randao_reveal` if the proposer has not yet migrated to PQ), pre-subscribes only to that subnet (plus 2 decoy subnets, **< 235 KB/s total**), and includes only those **~255 signatures (~563 KB/block)** on-chain. Binding committee selection to an ungrindable reveal prevents large staking pools from cherry-picking whichever committee happens by random assignment variance to contain an unusually high share of their own validators.
3. **Full-stake security with two-tier confirmation speed:**
   - **Home stakers and lean nodes** pay ~47–235 KB/s bandwidth and get cumulative on-chain Casper FFG finality backed by **all 44M ETH**.
   - **Exchanges, bridges, and rollups** run **Supernode Mode** across all 128 subnets (**~4.95 MB/s ≈ 40 Mbps**, **< 50 ms CPU/slot** on 16 cores) to verify all ~27,500 slashable PQ votes every 12 seconds — achieving **12-second fast confirmation** and **6.4-minute full-44M-ETH slashable finality** from day one.
4. **Voluntary single-fork migration:** BLS attestation aggregation ends at the fork (making BLS and `leanXMSS` equal-sized citizens on-chain), live zero-fee EL registration contracts onboard keys with **12.8-minute (`epoch + 2`) activation**, healthy 32-ETH validators are never forcibly exited, and a **3-week linear BLS `effective_balance` modifier (`100% → 60%`)** pulls stake to PQ with zero extra ETH issuance.

### 2.2 How `pq-das` Compares to Alternative Designs

| Dimension | `PQ-Orbit` | [`pq-fast`](./alternatives/pq-fast.md) | [`pq-hof`](./alternatives/pq-hof.md) | **`pq-das` (this proposal)** |
|---|---|---|---|---|
| **Hard forks to begin PQ** | 2 (+ months runway) | **1** | **1** | **1** |
| **Validators attesting / epoch** | Core (`7,168`) + Orbit (`1,024`) | Clock (`8,192`) | Core (`7,168`) + Orbit (`1,024`) | **100% of active stake** (sharded across $S$ committees over 128 subnets) |
| **Block size (100% PQ)** | ~566 KB/slot | ~567 KB/slot | ~566 KB/slot | **~563 KB/slot** |
| **Home / lean node bandwidth** | ~48 KB/s | ~48 KB/s | ~48 KB/s | **~47–235 KB/s** (1–4 subnets) |
| **Exchange / supernode finality** | 12.8 min (Core stake only) | ~23 h (only 1% attest/ep) | 12.8 min (Core stake only) | **12s FCR / 6.4m slashable finality over ALL 44M ETH** |
| **On-chain Casper FFG finality** | **12.8 min** (Core only) | ~23 h → 12.8 min | **12.8 min** (Core only) | ~26.2 h → 38 min → 12.8 min (full 44M ETH) |
| **Accountable safety** | $1/3$ of Core only | **Full $1/3$ of 44M ETH** | $1/3$ of Core only | **Full $1/3$ of 44M ETH** (on-chain & off-chain) |
| **Forced exits / `0x00` lock** | Yes (73-day deadline) | **None** | **None** | **None** |
| **Migration mechanism** | Forced-exit stick | PQ APR carrot | PQ APR carrot + Core tie-break | **3-week BLS EB modifier** (`100% → 60%`, `1.67×` PQ/BLS, zero extra issuance) |

---

## 3. Distributed Auditing Economics (Solving the Free-Rider Problem)

Sending ~27,500 unaggregated PQ signatures over P2P every slot raises an immediate economic question: **bandwidth is not free**. If only $1/S$ (~1/108 today) of broadcasted attestations are ever included in a block, why would rational validators broadcast every epoch instead of shirking — or waiting to see whether their committee gets chosen?

### 3.1 Why Honest Broadcasting Strictly Dominates

`pq-das` closes the free-rider gap with three coupled mechanisms:

1. **Secret, ungrindable audit selection:** At slot $s$, no attester knows which committee (`0 .. S - 1`) proposer $s + 1$ will audit, because the winning committee is derived from proposer $s + 1$'s private slot VRF secret (or legacy BLS `randao_reveal` prior to PQ migration) — which is only revealed **inside Block $s + 1$ simultaneously with the audited attestations**. Making committee selection strictly non-discretionary also prevents large staking pools from cherry-picking whichever committee has an above-average share of their own validators (at $S = 108$, a 30% pool picking the best committee out of 108 would average **+24.7%** more of its own validators per proposed block — a **+7.4% net APR steal** — while starving competitors and shielding its own brief outages).
2. **Strict 1-slot inclusion window (anti-"wait-until-you-win"):** Once Block $s + 1$ reveals the audit committee for slot $s$, Block $s + 2$ is strictly barred from including slot $s$ attestations. Any lazy attester who waits for the reveal is guaranteed to miss the audit.
3. **$S\times$ scaled rewards and penalties (EV neutrality):**
   - Each epoch, a validator is audited with probability $1/S$.
   - When audited and timely, the validator earns **$S \times$** its standard epoch reward.
   - When audited and absent, the validator pays **$S \times$** its standard missed-attestation penalty.

Expected yield and expected downtime penalty per epoch are therefore **mathematically identical** to today's Ethereum:

$$\mathbb{E}[\text{reward}_{\text{honest}}] = \frac{1}{S} \cdot (S \cdot R) = R, \qquad \mathbb{E}[\text{penalty}_{\text{shirk}}] = \frac{1}{S} \cdot (S \cdot P) = P$$

Because broadcasting one 2.26 KB attestation once every 6.4 minutes consumes ~0.00005 Mbps (effectively \$0 marginal cost), skipping an epoch sacrifices the full expected yield $R + P$ (~0.00001–0.0006 ETH per validator depending on balance) to save near-zero bandwidth. **Honest broadcasting across all 128 subnets is strictly dominant.**

### 3.2 Proposer Alignment, Builder Quorums & Bribery Resistance

- **Proposer inclusion incentives:** Proposers earn **$S \times$** proposer attestation rewards for packing the audited committee (~0.04–0.08 ETH/block, boosted further by the PQ incentive curve for PQ attestations). Omitting valid audited attestations directly burns proposer revenue.
- **ePBS builder payment alignment:** Settling an execution payload's builder payment requires **≥ 60% quorum** from that slot's secret audited committee. Builders and proposers are jointly aligned to propagate and include the audited committee promptly.
- **Decoy-subnet privacy:** Because proposers are known one epoch ahead, an upcoming proposer privately pre-subscribes to its single upcoming audit subnet mixed with **2 random decoy subnets** (< 150 KB/s total), preventing network observers from fingerprinting which committee will be audited.
- **Bribery / secret-leak futility (peak-capacity economics):** Could a proposer sell its secret audit committee ahead of slot $s$ to a staking pool so non-audited validators skip broadcasting? The economics break down because commercial infrastructure bandwidth is priced on **peak provisioned throughput**, not sustained trickle volume: colocation and bare-metal data centers predominantly bill via **95th-percentile burstable peak rate** or **flat-rate unmetered ports** (often bundling 10–50 TB/month of transfer). Because a pool cannot reliably bribe every proposer — unbribed home stakers and rival pools still force the pool to broadcast normally in a large share of epochs — the pool **must provision full peak port capacity anyway**. Once peak capacity is paid for, the incremental cost of transmitting 2.26 KB/epoch attestations is effectively **\$0** (and even on metered hyperscaler cloud egress at \$0.08/GB, one validator's attestation egress is only ~0.186 GB/year ≈ **\$0.015/year**), making any bribe pointless against the risk of $108\times$ rewards + $108\times$ penalties on a botched leak, reorg, or missed block.

### 3.3 Missed-Slot Tolerance & Variance

- **Audit cadence & variance:** Today ($S = 108$), each validator is audited on average once every 108 epochs (~11.5 hours), smoothing out quickly over days and shrinking toward every ~19 minutes ($S = 3$) and every epoch ($S = 1$) as validators consolidate.
- **Strict single-slot auditing (no missed-slot rollover):** Each block audits **at most one prior slot (`s - 1`)**. If slot $s + 1$ is missed, slot $s$ simply goes un-audited — with **zero unfair penalties** to slot $s$'s attesters, **zero block-size bloat** during network stress or outages (keeping attestation payload flat at ~563 KB/block), and **zero reorg bounty** for proposer $s + 2$ to steal slot $s$'s $S\times$ attestation rewards by reorging a weak slot $s + 1$ block. Missed slots (~0.5–1% on mainnet) add less than 1% to on-chain FFG accumulation time (~124 vs. ~123 epochs) and have zero effect on 12s/6.4m supernode confirmation.
- **Slashed validators stay at 1×:** Slashed validators continue paying standard 1× per-epoch penalties (never $S$-multiplied), preserving Ethereum's exact slashing-drain economics.

---

## 4. Voluntary Migration Economics: 3-Week Linear BLS Effective-Balance Modifier

Forced-exit migration designs create immense social coordination risk: cold-stored institutional stake, multisig withdrawal vaults, and legacy `0x00` custodians face sudden cliff dates or involuntary slashing/ejection.

`pq-das` `v1.1` replaces forced exits (and `v1.0`'s temporary `(1 - p^4)/2` issuance bonus) with a **zero-issuance, market-driven `effective_balance` modifier**:

- **Immediate BLS = PQ parity:** Stopping BLS attestation aggregation at the fork removes BLS's block-space subsidy immediately. Both BLS and `leanXMSS` attestations compete on equal footing.
- **Zero-fee, 12.8-minute self-service upgrade:** Any validator or builder upgrades live via a single zero-ETH-fee EL transaction (`0x05` / `0x06`) from its withdrawal address, switching seamlessly to PQ **2 epochs (~12.8 minutes)** later with zero exit queue and zero downtime. At 1,024 registrations/block, all ~880k validators can onboard in **~3 hours**.
- **3-week linear modifier (`100% → 60%`):** Starting at `PQ_DAS_FORK_EPOCH` (`BLS_HAIRCUT_START_DELAY_EPOCHS = 0`), legacy BLS `balance` is pre-scaled linearly every epoch over **3 weeks (`21 days` = `4,725` epochs)** down to a permanent **`60%` floor** (`BLS_HAIRCUT_FLOOR_BPS = 6000`) before standard hysteresis (`Week 1: 86.7%`, `Week 2: 73.3%`, `Week 3+: 60.0%`). Activating PQ unconditionally resets `effective_balance` to full balance on `pq_activation_epoch` (avoiding the 1-ETH upward-hysteresis trap).

### 4.1 Schedule Calibration & Issuance Impact

Let $p \in [0, 1]$ denote the share of active ETH operating in PQ mode and $h(e) \in [0.60, 1.00]$ the linear BLS modifier factor at epoch $e$. Total effective active balance is $B_{\text{eff}}(p, h) = B_0 \cdot (p + (1 - p)h) = B_0 \cdot f(p, h)$. Because `base_reward_per_increment` scales as $1 / \sqrt{B_{\text{eff}}}$:

- **Zero extra issuance (temporary disinflation):** Consensus issuance scales as $\sqrt{f(p, h)} \le 1$, eliminating `v1.0`'s `+0.245%/yr` temporary extra issuance.
- **Permanent `1.67×` PQ-over-BLS pull:** At the `60%` floor, PQ validators earn `1 / 0.60 = 1.67×` (+66.7%) the APR of unmigrated BLS validators — stronger than `v1.0`'s `+50%` peak, and it **never tapers off for late laggards** at 80–95% adoption.
- **No security or liveness cliff:** Even at `p = 0%` adoption after 3 weeks, `60%` of stake remains active (`~8.8M ETH` accountable safety), and healthy 32-ETH validators stop at **`19 ETH`** — staying **3 ETH above** `EJECTION_BALANCE = 16 ETH`.

Assuming ~44M ETH staked (~2.51% base consensus APR):

| PQ Stake Share ($p$) | Effective Stake ($f$) | **PQ Validator APR** | Legacy BLS APR | PQ / BLS Spread | Issuance Delta |
|---:|---:|---:|---:|---:|---:|
| **0%** (3+ weeks, worst case) | `60.0%` | **3.24%** (`+29.1%`) | 1.94% (`-22.5%`) | **+130 bps** (`1.67×`) | `-22.5%` |
| **20%** (early adopters) | `68.0%` | **3.04%** (`+21.3%`) | 1.83% (`-27.2%`) | **+122 bps** (`1.67×`) | `-17.5%` |
| **50%** (mid-rollout) | `80.0%` | **2.81%** (`+11.8%`) | 1.68% (`-32.9%`) | **+112 bps** (`1.67×`) | `-10.6%` |
| **80%** (late tail) | `92.0%` | **2.62%** (`+4.3%`) | 1.57% (`-37.4%`) | **+105 bps** (`1.67×`) | `-4.1%` |
| **90%** (near-complete) | `96.0%` | **2.56%** (`+2.1%`) | 1.54% (`-38.8%`) | **+103 bps** (`1.67×`) | `-2.0%` |
| **100%** (full migration) | `100.0%` | **2.51%** (`+0.0%`) | — | — | `0.0%` |

- **No penalty distortion:** Missed-audit penalties scale with `effective_balance` as well, so BLS validators lose relative weight without suffering amplified downside.

### 4.2 Two-Sided Pull, Post-Fork Deposits & Transitional Trade-Offs

1. **Attester-side pull:** Early-upgrading solo stakers and LST pools immediately keep `100%` `effective_balance` while BLS peers slide toward `60%`, capturing a persistent **+103 to +130 bps (`1.67×`)** yield advantage with zero extra ETH issuance.
2. **Proposer-side & EL MEV pull:** Unlike `v1.0` (which only boosted CL issuance), lowering BLS `effective_balance` shifts block-proposer (`compute_proposer_index`) and PTC selection toward PQ validators, moving **EL priority fees, ePBS builder bids, and attestation-inclusion rewards** to PQ as well. Block builders/proposers pack audited attestations by descending `effective_balance` (with PQ status as tie-break).
3. **New post-fork `32 ETH` BLS deposits (non-locking side effect):** Once `h < 100%`, new legacy `32 ETH` BLS deposits get `19–31 ETH` (`< 32 ETH`) effective balance and **won't enter the activation queue on BLS** — a natural disincentive against new BLS debt. Direct PQ-native deposits (`XMSS_DEPOSIT_PREFIX`) activate normally at `32 ETH`, and accidental legacy BLS deposits **aren't stuck** because `process_validator_pq_registration_request` accepts unactivated validators (`0x05` snaps `effective_balance` to `32 ETH` in 2 epochs).
4. **Consciously accepted transitional BLS inconveniences:** To keep the consensus diff confined solely to `process_effective_balance_updates`, `process_registry_updates` and all withdrawal functions remain unmodified (see [`EB_CHANGE.md`](./EB_CHANGE.md)): healthy 32-ETH BLS validators stay active at `19 ETH`, while distressed `17–28 ETH` BLS validators may eject early, `0x01` reward auto-sweeps pause safely in `state.balances` (zero principal drain), and `0x02` partial withdrawals pause for `32–53 ETH` balances — all restoring automatically within 2 epochs of PQ activation.

---

## 5. Two-Tier Finality, Exchange Supernodes & Consolidation Scaling

### 5.1 Scaling Automatically with Validator Consolidation

Unlike fixed-Core architectures whose security ceiling stays capped at 7,168 validators, `pq-das` keeps **100% of all ~44M ETH active** and automatically tightens its sampling factor $S = \max(1, \lceil N_{\text{active}} / 8{,}192 \rceil)$ as MaxEB validator consolidation shrinks the validator count.

On-chain Casper FFG accumulates distinct audited target votes across epochs until **$\ge 2/3$ of all 44M ETH** has been audited on-chain (or a $3S$-epoch timeout fires, accommodating up to ~30% offline stake before triggering a round-denominated inactivity leak):

- **Random sampling with deduplication (no clock state):** Each epoch, 32 blocks audit 32 secret committees ($1/S$ of active stake, ~8,192 validators) and deduplicate each audited validator's `TIMELY_TARGET` vote in a per-round bitlist (`current_round_target_votes`). With independent per-epoch RANDAO re-shuffling, unique stake accumulates like a partial coupon collector:

  $$1 - \left(1 - \frac{1}{S}\right)^k \approx 1 - e^{-k / S}$$

  Crossing $\ge 2/3$ requires $k \approx S \ln 3 \approx 1.099\,S$ epochs at 100% participation (~119 epochs/round at $S = 108$, or ~123 epochs/round at ~97% mainnet participation → **~26.2 h** for two rounds to justify and finalize).
- **Why no withdrawal clock (and why already-voted validators keep getting audited):** A deterministic sweep (as in [`pq-fast`](./alternatives/pq-fast.md)) reaches $2/3$ on-chain ~1.65× faster ($\frac{2}{3} S \approx 0.67\,S$ epochs/round) with zero duplicate hits. However, any deterministic schedule — or excluding validators whose bit is already set in `current_round_target_votes` — would reveal when a validator cannot be audited, causing ~99% of stake to stop broadcasting on P2P and sacrificing 12-second / 6.4-minute supernode visibility. Auditing 1 of $S$ committees uniformly at random across *all* active validators every epoch preserves the anti-shirking incentive that keeps all 128 subnets live every 6.4 minutes.

| Mainnet Consolidation (~44M ETH) | Audit Groups ($S$) | Vals / Group | Block Size (100% PQ) | Lean Node BW (1 Subnet) | Supernode BW (All Subnets) | **On-Chain Finality** | **Exchange Supernode Finality** |
|---|---:|---:|---:|---:|---:|---:|---:|
| Today (~880k validators) | 108 | 255 | 563 KB | 46.9 KB/s | **4.95 MB/s** | **26.2 h** | **12s FCR / 6.4m** |
| 50% @ 2,048 ETH (~450k) | 55 | 256 | 565 KB | 47.1 KB/s | 2.53 MB/s | 13.4 h | **12s FCR / 6.4m** |
| 80% @ 2,048 ETH (~193k) | 24 | 251 | 556 KB | 46.3 KB/s | 1.09 MB/s | 5.8 h | **12s FCR / 6.4m** |
| Full 2,048 ETH (~21.5k) | 3 | 224 | 495 KB | 41.3 KB/s | 0.12 MB/s | **38.4 m** | **12s FCR / 6.4m** |
| Full 8,192 ETH (~5.4k) | 1 | 169 | 373 KB | 31.1 KB/s | 0.03 MB/s | **12.8 m** | **12s FCR / 6.4m** |

Key takeaway: **block size stays flat (~563 KB) and home bandwidth stays tiny (~47 KB/s/subnet) across every regime**, while on-chain finality drops automatically from ~26.2h → **38.4m** → **12.8m** with zero protocol changes — and exchanges never wait more than **12 seconds / 6.4 minutes** even at today's 880k validator count!

### 5.2 Exchange & Bridge Supernodes: 12s Confirmation, 6.4m Slashable Finality

Exchanges, cross-chain bridges, market makers, and rollup sequencers already run high-bandwidth infrastructure (and PeerDAS supernodes). Under `pq-das`, enabling **Supernode Mode** means subscribing to all `128` attestation subnets:

- **Resource budget today (880k validators):** ~4.95 MB/s (~40 Mbps) sustained ingress, < 50 ms/slot `leanXMSS` verification on 16 cores, and ~10–12 GB of rolling slashing evidence covering the last 4 FFG rounds (~2.1 GB/round) plus 2 recent epochs.
- **12-second fast confirmation:** Observes all ~27,500 verified off-chain votes every slot (~1.38M ETH/slot), running Ethereum's Fast Confirmation Rule over 100% of slot stake.
- **6.4-minute full-44M-ETH slashable finality:** Within a single epoch (~6.4 minutes), $\ge 2/3$ of all 44M ETH (~29.3M ETH) broadcasts verified target votes for the active FFG round. Because every off-chain attestation is **valid and slashable on-chain** under `pq-das`'s 3-clause slashing rules (same-epoch equivocation, FFG double vote, FFG surround vote), reverting that supernode-confirmed checkpoint requires **burning $\ge 1/3$ of all 44M ETH (~14.7M ETH)**!
- **Real on-chain slashing throughput:** Even in a worst-case 300,000-validator cartel attack, supernodes submit 4.5 KB slashing proofs at 64 slashed validators/block — slashing all 300,000 equivocators on-chain in **~15.6 hours**, comfortably inside Ethereum's **27.3-hour (`256`-epoch)** withdrawability delay.
- **Permissionless off-chain `leanXMSS` aggregation for bridges & rollups:** Because 100% of active validators already broadcast valid `leanXMSS` attestations across the 128 subnets, bridges and rollups do not need to wait for Ethereum L1 to enshrine recursive STARK aggregation. A bridge or rollup supernode can independently fold those off-chain attestations into compact aggregated finality certificates (e.g., via `leanVM` or custom STARK/SNARK provers) for destination-chain or L1 bridge contracts to verify — letting bridges and rollups adopt cutting-edge aggregation immediately while keeping experimental proving complexity out of L1 consensus until battle-tested.

### 5.3 Lean Nodes & Conservative Sampled Block Abandonment

Home stakers and lean nodes do not need to watch all 128 subnets to benefit from off-chain attestations. Canonical fork choice stays deterministic across lean nodes (driven by on-chain audited attestations plus gossip-only 32-member PTC votes), while subscribing to **4 persistent random subnets** (~1,020 shuffled validators/slot, ~1.5% standard error) enables **conservative high-margin block abandonment ("block disbandonment")**:

- If ≥ 80% of a lean node's sampled stake is observed at slot $s$, and **≥ 70%** of that observed stake votes *against* a late or equivocating block $B$, the probability that $B$ holds a true > 50% global majority is **$< 10^{-35}$**.
- Near-50/50 splits never trigger abandonment (preventing lean-node oscillation across different subnet samples), while clearly rejected or equivocating blocks are rapidly abandoned locally.

---

## 6. Ecosystem Upgrade Path & Stakeholder Rollout

### 6.1 Single-Fork Hybrid Rollout (Zero Forced Exits)

`pq-das` activates in a **single hard fork** on top of Gloas:

- **Zero forced exits and zero balance lockups:** Existing validators (including `0x00`, `0x01`, and `0x02` credentials) continue validating uninterrupted on BLS at fork slot 0.
- **Live EL key registration (`0x05` validators / `0x06` builders):** Up to 1,024 validator and 1,024 builder PQ registrations per execution payload at **0 ETH fee** (~16k–20k gas for on-chain `leanXMSS` Proof of Possession). Keys activate automatically **2 epochs (~12.8 minutes)** later.
- **No new legacy debt:** New `0x00` BLS-credential deposits are disallowed at the fork, while direct PQ-native deposits (`XMSS_DEPOSIT_PREFIX`) activate immediately at `32 ETH`. Once the linear BLS modifier pushes `h < 100%`, new legacy `32 ETH` BLS deposits receive `19–31 ETH` (`< 32 ETH`) effective balance and won't enter the activation queue on BLS — though funds are never stuck because `process_validator_pq_registration_request` accepts unactivated validators (`0x05` snaps `effective_balance` to `32 ETH` in 2 epochs).
- **Long-lived stateful keys:** At 1 attestation per epoch (~82,181 epochs/yr) plus occasional proposals and PTC duties (~85,000 signatures/yr), a single `leanXMSS` key ($2^{32} \approx 4.29 \times 10^9$ leaves) lasts **> 50,000 years**.

### 6.2 Simple Validator Clients: Dual-Signature Submission

One of the sharpest operational hazards in any hybrid BLS/PQ upgrade is **validator client (VC) complexity**: if a VC must track on-chain `pq_activation_epoch` per validator across reorgs (or poll beacon state right before every slot), a chain reorg shifting a registration transaction across an epoch boundary can cause the VC to sign with the wrong scheme and suffer a **$108\times$ missed-audit penalty**.

`pq-das` avoids this completely at the **Beacon API boundary** (see [`validator.md#ethereum-beacon-apis`](https://github.com/catwith1hat/consensus-specs/blob/pq-das/specs/_features/pq_das/validator.md#ethereum-beacon-apis)):

1. **Validator client signs once with both schemes:** Once a validator has PQ key material loaded, the VC simply signs the identical `AttestationData` with **both** BLS and `leanXMSS` (advancing its crash-safe leaf counter by 1 and running standard EIP-3076 slashing protection) and submits **both signatures** to the beacon node.
2. **Beacon node picks the active signature from `BeaconState`:** The CL node checks whether the validator is PQ-active at `attestation_epoch` in its current head `BeaconState`, picks the single valid signature (`leanXMSS` if active, BLS otherwise), and broadcasts **only** that single signature on P2P.
3. **Why this simplifies the entire signing stack:**
   - **Stateless VCs & remote signers:** Web3Signer, hardware signers, and DVT middleware never need to track EL registration confirmations or `pq_activation_epoch`.
   - **Reorg-proof activation:** If a reorg shifts a validator's `0x05` registration from epoch $E$ to $E + 1$, the beacon node seamlessly broadcasts BLS on one fork and `leanXMSS` on the other — zero missed audits, zero extra round-trips, and never slashable (identical `AttestationData`).
   - **Clean retirement:** Before PQ keygen, legacy VCs submit only BLS; once `pq_activation_epoch` is finalized, VCs can stop attaching the legacy BLS signature altogether.

### 6.3 Public-Good Off-Chain `leanXMSS` Aggregation Certificates

> **Out of consensus — rely on at your own risk:** Off-chain `leanXMSS` aggregation certificates (and any reshuffled attestation feeds below) are **not** part of the `pq-das` consensus design. We make **no guarantees** that any third-party certificates, feeds, or prover/verifier implementations are correct, available, or bug-free, nor that any off-chain format or spec will remain stable. Anyone choosing to rely on them does so **entirely at their own risk**. **Slow, built-in on-chain cumulative Casper FFG finality remains the core protocol guarantee and canonical source of truth.**

Until Ethereum L1 enshrines `leanVM` STARK aggregation directly in consensus (Stage 4 below), less-resourced participants do not have to choose between streaming all 128 attestation subnets themselves (~4.95 MB/s) or waiting for cumulative on-chain Casper FFG finality:

- **Intermediate bridge for non-supernodes:** Home nodes, wallets, lightweight services, smaller rollups, and light clients can verify compact off-chain `leanXMSS` aggregation certificates instead of ingesting and checking all ~27,500 raw attestations every 12 seconds.
- **Public-good provisioning (no protocol incentivization needed):** Verifying all ~27,500 raw `leanXMSS` signatures per 12-second slot is already inexpensive (`< 50 ms/slot` on 16 cores at ~40 Mbps ingress on a standard supernode), and folding those verified votes into succinct aggregation certificates is cheap enough that benevolent actors already running supernodes — foundations, client teams, block explorers, bridges, rollups, or staking pools — can publish them as a public good, much like public checkpoint-sync endpoints and explorers today. No in-protocol prover rewards, fee markets, or consensus changes are required.
- **1-of-N self-verification & safe fallback:** Assuming a sound verifier implementation, aggregated certificates are cryptographically self-verifying so non-supernodes rely on math rather than trusting the publisher — a single honest actor serves the network, and if publishers go offline or a prover bug or spec change occurs, nodes fall back to canonical built-in on-chain cumulative Casper FFG finality.
- **Zero-STARK alternative — EB-ranked minimal-quorum reshuffling (off-chain `PQ-Orbit`):** Under the exact same benevolent-supernode assumption used for public-good STARK certificates, supernodes do not even need a ZK/STARK prover to serve lean consumers. A benevolent supernode watching all 128 subnets can simply **reshuffle and stack-rank** each epoch's received `leanXMSS` attestations from **highest to lowest effective balance (EB)** and republish only the **minimal prefix of raw attestations** — drawn from the largest consolidated accounts first — whose combined stake reaches **$\ge 2/3$ (~66.7%) of total active stake per epoch**. In effect, this off-chain reshuffling service closely resembles **`PQ-Orbit`** — making per-epoch finality data available in descending-EB order — while preserving two major advantages: consumers verify **standard raw `leanXMSS` signatures directly against `BeaconState`** (zero STARK prover/verifier attack surface, still 1-of-N self-verifying), and because the high-EB prioritization lives purely off-chain rather than in consensus, `pq-das` avoids `PQ-Orbit`'s Core/Orbit validator castes, Core-only safety ceiling, and forced exits while falling back cleanly to full-stake on-chain cumulative Casper FFG finality if reshufflers ever disappear.

### 6.4 Stakeholder-by-Stakeholder Experience

| Stakeholder | What Changes at the Fork | Upgrade Effort & Economics |
|---|---|---|
| **Solo Stakers / Home Nodes** | Client upgrade; stays < 235 KB/s (4 subnets + 2 decoys) | Generate `leanXMSS` key + VRF seed → submit 1 zero-ETH EL tx → restore full `100%` EB in 12.8 min (`1.67×` APR & proposer odds vs. unmigrated BLS) |
| **Validator Clients & Signers** | Remove attestation aggregation; submit BLS + `leanXMSS` pair to BN during transition | No `pq_activation_epoch` state machine in VC; crash-safe monotonic XMSS leaf counter |
| **LST Pools & Custodians** | Batch up to 1,024 EL registrations/block at their own pace | Zero exit queue, zero downtime; competitive PQ APR pressure rewards fast rollout |
| **ePBS Builders & Relays** | Register builder PQ key via `0x06` (0 ETH fee, `epoch + 2` activation) | Bid payment settlement aligns with 60% audited-committee quorum |
| **Exchanges, Bridges & Rollups** | Opt into **Supernode Mode** (all 128 subnets, ~40 Mbps, ~12 GB evidence store); optionally aggregate off-chain `leanXMSS` attestations into ZK/STARK finality certificates | Keep **12s fast confirmation** and **6.4m full-44M-ETH slashable finality** from slot 0; bridges/rollups can ship cutting-edge `leanXMSS` aggregation for contract verification while keeping it out of L1 until mature |
| **Light Clients & Wallets** | Sync committees retired; track cumulative on-chain Casper FFG checkpoints | Full-stake cryptographic finality without a trusted sub-committee; accelerates as $S \to 1$ |

---

## 7. Endgame: BLS Sunset & `leanVM` STARK Aggregation

`pq-das` is deliberately designed as a **clean, forward-compatible bridge** to Ethereum's long-term post-quantum architecture rather than a dead-end detour:

1. **Stage 1 — Immediate Post-Quantum Readiness (Single Fork):** Hybrid BLS/`leanXMSS` goes live on Gloas with 128-subnet distributed sampling, the 3-week `100% → 60%` BLS `effective_balance` modifier, zero forced exits for healthy 32-ETH validators, home-friendly < 235 KB/s validation, and 12s/6.4m full-stake finality for exchanges and bridges.
2. **Stage 2 — Organic Consolidation & Majority PQ Adoption:** The permanent `1.67×` PQ-over-BLS yield and proposer/MEV advantage pulls PQ stake past the 2/3 supermajority toward 90–100% with zero extra ETH issuance (temporary disinflation converges back to `0%` at 100% PQ). Simultaneously, ongoing MaxEB consolidation shrinks $S$ from `108` toward `3` and `1`, cutting on-chain FFG finality from ~26h to **38 min** and **12.8 min** automatically.
3. **Stage 3 — Minimal BLS Sunset Fork:** Once residual BLS stake is negligible, a small cleanup fork disables BLS verification and retires legacy BLS fields — closing Ethereum's quantum exposure completely.
4. **Stage 4 — Drop-In L1 `leanVM` STARK Aggregation:** Because **100% of validators are already broadcasting `leanXMSS` attestations every epoch across the 128 subnets**, bridges and rollups can battle-test off-chain `leanXMSS` STARK aggregation into contract-verifiable certificates in production first — keeping cutting-edge proving systems out of L1 until mature. Once `leanVM` aggregation is ready for L1 enshrinement, a STARK prover watching those exact same 128 subnets folds all ~27,500 off-chain signatures per slot into a single ~100 KB on-chain proof, instantly upgrading `pq-das`'s 12-second/6.4-minute supernode finality into **universal on-chain finality for every node and light client** with **zero change** to validator keys, EL registration contracts, or the 128-subnet P2P network.

---

## 8. Prior Art & Research Context

`pq-das` synthesizes established Ethereum primitives — unaggregated `leanXMSS` & EIP-8483 key registration ([PQ-Orbit / EIP-8558](https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718), [EIP-8530](https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592)), 128-subnet lean-node/supernode sharding ([PeerDAS](https://ethresear.ch/t/peerdas-a-simpler-das-approach-using-battle-tested-p2p-components/16538), [DAS fork-choice](https://ethresear.ch/t/das-fork-choice/19688)), real-time gossip confirmation ([Confirmation Rule for Ethereum PoS](https://ethresear.ch/t/confirmation-rule-for-ethereum-pos/15474)), opt-in slashing evidence ([A lazy approach to slashers](https://ethresear.ch/t/a-lazy-approach-to-slashers/19597)), probabilistic anti-shirking (Proof of Custody), and cumulative finality — into a design that achieves **PQ-Orbit's ~563 KB block size and lean home-node bandwidth** (even without new broadcast layers like SEACAST) while preserving **PQ-Gasper's 100%-stake accountable safety and 32-slot economic finality** in a single fork with zero forced exits.

For a full component-by-component survey across `ethresear.ch` and `ethereum-magicians.org` (including comparisons with **PQ-Orbit / EIP-8558**, **PQ-Gasper / EIP-8530 + EIP-8292**, **PQ-Decoupled / EIP-8453**, **SEACAST**, **EIP-8363/8365/8560/8566**, and what is genuinely novel in `pq-das`), see **[`PRIOR_ART.md`](./PRIOR_ART.md)**.

---

## 9. Alternatives Considered

Beyond the active `v1.1` design, the repository tracks superseded and alternative incentive and consensus architectures evaluated alongside `pq-das`:

- **3-week linear BLS `effective_balance` modifier (adopted in `v1.1` — replaces `v1.0`'s `(1 - p^4)/2` curve):** Full rationale, verified economics, pre-scaled hysteresis mechanics, conscious non-modifications, and migration plan live in **[`EB_CHANGE.md`](./EB_CHANGE.md)**.
- **Superseded `v1.0` tapered issuance bonus curve (`(1 - p^4) / 2`):** Awarded up to `+50%` relative consensus APR to PQ attesters and proposers (peaking temporary extra issuance at `+0.245%/yr` at `p = 66.9%`, tapering to `0%` at `100%`) without modifying BLS `effective_balance`. Replaced in `v1.1` to eliminate extra ETH issuance, shift EL MEV/proposer odds toward PQ, and keep migration pressure constant for late laggards.
- **Consensus architecture alternatives:**
  - **[`alternatives/pq-fast.md`](./alternatives/pq-fast.md):** Withdrawal-clock sweep throttling both on-chain and P2P attestations to `8,192` validators/epoch (single subnet, zero reward variance, but ~15–23h exchange/bridge finality today).
  - **[`alternatives/pq-hof.md`](./alternatives/pq-hof.md):** Single-fork hybrid `PQ-Orbit` variant preserving 12.8-minute on-chain finality via a `7,168`-validator Core + `1,024`-validator Orbit, at the cost of Core-only accountable safety and two-tier validator castes.

---

## 10. Versioning

`pq-das` uses **`vMAJOR.MINOR`** proposal versioning (currently **`v1.1`**, starting at `v1.0`):

- **Major versions** mark protocol-, consensus-, or economic-design-breaking revisions.
- **Minor versions** cover non-breaking refinements, clarifications, documentation updates, and client or tooling milestones.

See **[`CHANGELOG.md`](./CHANGELOG.md)** for release history and pinned specification/implementation commits.
