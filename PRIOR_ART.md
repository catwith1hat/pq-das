# Prior Art & Research Context for `pq-das`

This document maps each architectural pillar of **`pq-das`** ([`README.md`](./README.md)) to existing Ethereum research on `ethresear.ch` and `ethereum-magicians.org`, separating **established building blocks** from the **genuinely novel synthesis** introduced by `pq-das`.

> **Executable protocol specification & test suite:** [`catwith1hat/consensus-specs` (`pq-das` branch)](https://github.com/catwith1hat/consensus-specs/tree/pq-das/specs/_features/pq_das)

---

## 1. Positioning Against Active Post-Quantum Consensus Proposals

In the late-2026 Ethereum post-quantum consensus debate, three primary architectural paths are being compared (notably in EthLabs' PQ-Orbit proposal and Csaba Király's PQ slot-networking benchmarks on `ethresear.ch`):

| Architecture | Key EIPs / Threads | Core Mechanism | Home-Node Bandwidth / Slot Load | Accountable Safety & Finality | Migration Path |
|---|---|---|---|---|---|
| **PQ-Orbit** | EIP-8558, [Magicians `#30718`](https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718), EIP-8483, EIP-8566 | Unaggregated `leanXMSS` restricted to Core (largest validators) + small rotating Orbit | ~566 KB blocks; ~2.7 MB/slot total in PQ benchmarks | 12.8 min finality, but accountable safety drops to **$1/3$ of Core stake only** | 2 hard forks + forced-exit deadline + `0x00` lockup |
| **PQ-Gasper** | [EIP-8530 (`#30592`)](https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592), [EIP-8292 (`#28778`)](https://ethereum-magicians.org/t/eip-8292-pq-attestation-aggregators/28778), `leanVM` | Full Gasper participation compressed by opt-in STARK aggregators (`leanVM`) | ~9.5–22 MB/slot across aggregator/subnet flows; requires `leanVM` readiness | Full $1/3$ of all ETH, 12.8 min | Blocked on production `leanVM` prover + audit |
| **PQ-Decoupled (PQDC)** | EIP-8453, [Unblocking faster finality (`#19246`)](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/19246) | Ebb-and-Flow split: small (~512) available-chain committee + separate finality gadget | ~19 MB+/slot in PQ benchmarks | ~3 min finality, full stake | Major consensus redesign + high home-node load |
| **`pq-das` (this proposal)** | [`README.md`](./README.md) | 100% of stake broadcasts raw `leanXMSS` across 128 PeerDAS-style subnets; proposers privately VRF-audit 1 committee/slot | **~563 KB blocks; < 235 KB/s home/proposer** (~40 Mbps for opt-in supernodes) | **Full $1/3$ of all 44M ETH**: 12s FCR & 6.4m slashable supernode finality + cumulative full-stake on-chain FFG | **1 fork**, hybrid BLS + PQ, voluntary APR carrot, zero forced exits |

**Core positioning:** `pq-das` matches **PQ-Orbit's ~563 KB block size and lean home-node bandwidth** (without waiting for `leanVM` or needing a new broadcast layer like SEACAST) while preserving **PQ-Gasper's 100%-stake accountable safety and 32-slot economic finality**, in a **single fork with zero forced exits**.

---

## 2. Component-by-Component Prior Art Survey

### 2.1 Unaggregated `leanXMSS` Consensus & EL Key Registration

| Prior Art (Forum / EIP) | What It Proposes | Relationship to `pq-das` |
|---|---|---|
| **[The fastest path to pqai consensus: pq-orbit](https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718)** (`ethereum-magicians.org`, `#30718`, EthLabs — Dec 2026) & **EIP-8558** (*Post-Quantum Orbit Consensus*) | Carries unaggregated `leanXMSS` signatures (~2.2 KB) directly in beacon blocks by limiting voting to a Core set of large validators plus a rotating Orbit sample; also evaluates Top-N-with-reserve validators and lazy-reserve risks. | Direct lineage for unaggregated `leanXMSS` inclusion formats and sizing. `pq-das` removes the Core/Orbit caste split, 2-fork runway, forced exits, and `0x00` lockup by sharding 100% of validators across 128 P2P subnets. |
| **EIP-8450** (*Post-Quantum Validator Key Registry*) & **EIP-8483** (*Post-Quantum Material Registration* — Potuz, Traglia, Hagopian, Wahrstätter, Silva; `ethereum-magicians.org`) | EL predeploy contracts + EIP-7685 execution requests binding `leanXMSS` + hash-based VRF roots (with Proof of Possession) to existing validator indices ahead of a cutover fork. | Reused directly by `pq-das` (`0x05` validators / `0x06` builders), but activated **live in a single fork** with `epoch + 2` activation instead of a dormant pre-registration fork. |
| **[EIP-8530: Post-Quantum Consensus Signatures](https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592)** (`ethereum-magicians.org`, `#30592`) | Replaces BLS12-381 across Gasper with hash-based `leanXMSS` paired with STARK aggregation. | Target cryptographic primitive (`leanXMSS` + hash-based VRF); `pq-das` decouples shipping `leanXMSS` from enshrining L1 STARK aggregation. |
| **EIP-8560** (*Temporarily Disable Attester Slashings*, `ethereum-magicians.org`) | Pauses attester slashings ahead of *Izar* to mitigate mass-slashing surfaces from EIP-7549 131k-validator aggregated BLS bitfields. | In `pq-das`, ending BLS attestation aggregation immediately at the fork eliminates the mass-aggregate slashing surface **without disabling attester slashings**. |
| **EIP-8365** (*Disallow new `0x00` validators*, `ethereum-magicians.org` / `ethresear.ch`) | First stage of a staged deprecation for legacy `0x00` BLS withdrawal credentials while leaving existing `0x00` validators untouched. | Adopted directly: `pq-das` disallows new `0x00` deposits at the fork while allowing existing `0x00` validators to keep operating uninterrupted on BLS. |

### 2.2 128-Subnet Sharding, Lean Nodes vs. Supernodes & PQ Networking

| Prior Art (Forum / EIP) | What It Proposes | Relationship to `pq-das` |
|---|---|---|
| **[PeerDAS — a simpler DAS approach using battle-tested p2p components](https://ethresear.ch/t/peerdas-a-simpler-das-approach-using-battle-tested-p2p-components/16538)** (and follow-ups: [PeerDAS Documentation](https://ethresear.ch/t/peerdas-documentation/16892), [PeerDAS with significantly less bandwidth consumption](https://ethresear.ch/t/peerdas-with-significantly-less-bandwidth-consumption/20427), [Block & Blob Propagation with PeerDAS](https://ethresear.ch/t/block-blob-propagation-with-peerdas/21356) on `ethresear.ch`) | Shards large erasure-coded blob matrices across 128 libp2p gossip subnets; lean/home nodes custody a few subnets while exchanges, rollups, and infrastructure providers run **supernodes** subscribing to all 128. | Direct architectural inspiration. `pq-das` applies PeerDAS's 128-subnet lean-node/supernode split to **raw unaggregated consensus attestations** rather than EL blob columns. |
| **[DAS fork-choice](https://ethresear.ch/t/das-fork-choice/19688)** (`ethresear.ch`) | Tight vs. trailing fork-choice filters and `(block, slot)` abandonment rules so validators reject blocks whose sampled data is unavailable, defending against targeted partial release attacks. | Closest precursor to `pq-das`'s **conservative 4-subnet lean-node block abandonment** (rejecting clearly unsupported or equivocating blocks locally while refusing to trigger on near-50/50 splits). |
| **SEACAST: fast, lean, sampled broadcast for Ethereum** (Csaba Király, Oct 2026), **[Efficient networking for a post-quantum slot](https://ethresear.ch/t/efficient-networking-for-a-post-quantum-slot/26514)** (Dec 2026), & **[Post-quantum blocks and payloads: how large can they get, and can home nodes keep up?](https://ethresear.ch/t/post-quantum-blocks-and-payloads-how-large-can-they-get-and-can-home-nodes-keep-up/26527)** (`ethresear.ch`), plus **EIP-8529** (WOOF/Waggle aggregate transport) & **EIP-8554** (fast block chunking) | Simulates 50/25 Mbps home stakers under PQ-Orbit, PQ-Gasper, and PQ-Decoupled; introduces coded sampled broadcast (SEACAST) and recipe-based block reconstruction so home nodes meet slot deadlines under multi-MB PQ slots. | Complementary transport research. Whereas SEACAST solves diffusing multi-MB PQ payloads to home nodes, `pq-das` avoids multi-MB home-node traffic altogether (**< 235 KB/s**, ~563 KB blocks) on standard attestation subnets. |
| **[Unbundling staking: Towards rainbow staking](https://ethresear.ch/t/unbundling-staking-towards-rainbow-staking/18919)** & **[Rainbow roles & incentives: ABPS + FOCILR + AS](https://ethresear.ch/t/rainbow-roles-incentives-abps-focilr-as/20857)** (Barnabé Monnot, `ethresear.ch`) | Formalizes separating "light" home-staker participation from "heavy" professional/supernode infrastructure. | `pq-das` applies light/heavy unbundling purely at the **observation & confirmation layer** (supernodes for fast finality & off-chain proving) while keeping **all consensus duties** equally light for solo stakers. |

### 2.3 Secret Proposer VRF Sampling & $S\times$ Anti-Shirking Audits

| Prior Art (Forum / EIP) | What It Proposes | Relationship to `pq-das` |
|---|---|---|
| **[A non-interactive proof of custody using polynomial commitments](https://ethresear.ch/t/a-non-interactive-proof-of-custody-using-polynomial-commitments/5853)**, *A 0.001 bit proof of custody*, **[Mass-slashable unavailability faults](https://ethresear.ch/t/mass-slashable-unavailability-faults/7984)**, & **[Rewards in Serenity: design Vs code](https://ethresear.ch/t/rewards-in-serenity-design-vs-code/5940)** (`ethresear.ch`) | Classic Ethereum anti-shirking mechanisms tackling the "honest-but-lazy validator" problem and Verifier's Dilemma via probabilistic audits and calibrated rewards/penalties. | Those targeted **shard/blob data custody** via secret custody bits and delayed reveals. `pq-das` adapts probabilistic anti-shirking to **raw attestation broadcasting** via a secret, ungrindable proposer VRF reveal (or legacy BLS `randao_reveal`) choosing 1 of $S$ subnets with $S\times$ EV-neutral rewards and penalties. |
| **Goldfish / RLMD-GHOST** — **[A simple Single Slot Finality protocol](https://ethresear.ch/t/a-simple-single-slot-finality-protocol/14881)** (`ethresear.ch`) | Uses ephemeral / recency-limited votes ($\eta = 1$ in Goldfish, finite $\eta$ in RLMD-GHOST) so old votes expire rather than accumulating indefinitely. | `pq-das` enforces strict `inclusion_delay == 1` (`MAX_AUDITED_SLOTS_PER_BLOCK = 1`, zero missed-slot rollover) for an economic reason: closing the **"wait-until-you-win"** lazy-broadcast loophole and keeping block sizes flat. |

### 2.4 Two-Tier Finality, 32-Slot Off-Chain Economic Finality & Slashing

| Prior Art (Forum / EIP) | What It Proposes | Relationship to `pq-das` |
|---|---|---|
| **[Confirmation Rule for Ethereum PoS](https://ethresear.ch/t/confirmation-rule-for-ethereum-pos/15474)** (D'Amato, Zanolini, Saltini, Kalinin, `ethresear.ch`) | Fast Confirmation Rule (FCR) providing 12–24s `safe` block confirmation from real-time gossip attestations under synchrony and `< 25%` Byzantine stake, with safe fallback under synchrony loss. | `pq-das` extends FCR to **unsampled 128-subnet supernodes** (`SupernodeFastConfirmationStore`), adding a finite-sample $\sqrt{k}$ margin (collapsing to `0` at $S = 1$) and continuous multi-epoch round tracking. |
| **[A lazy approach to slashers](https://ethresear.ch/t/a-lazy-approach-to-slashers/19597)** (`ethresear.ch`) | Opt-in slasher nodes retain compact attestation histories to detect equivocations and surround votes without burdening every beacon node. | In `pq-das`, supernodes generalize this into **off-chain finality enforcement**: a ~10–12 GB rolling evidence store over *unincluded* 128-subnet attestations backs 6.4-minute supernode finality with full on-chain $1/3$-of-44M-ETH slashing teeth. |
| **[Unblocking faster finality with decoupled consensus](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/19246)** (`ethresear.ch`) & **EIP-8453** (*Decoupled Consensus*, `ethereum-magicians.org`) | Ebb-and-Flow consensus separating a small available-chain committee from a decoupled finality gadget. | `pq-das` achieves an Ebb-and-Flow-like two-tier separation **without retiring Gasper or incurring PQ-Decoupled's ~19 MB/slot load**: lean nodes follow audited Gasper + cumulative FFG while supernodes verify 100% of stake in real time. |
| **[Orbit SSF: solo-staking-friendly validator set management for SSF](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928)**, **[Paths to SSF revisited](https://ethresear.ch/t/paths-to-ssf-revisited/20406)**, **[3-Slot-Finality: SSF is not about "Single" Slot](https://ethresear.ch/t/3-slot-finality-ssf-is-not-about-single-slot/20261)**, & **[A model for cumulative committee-based finality](https://ethresear.ch/t/a-model-for-cumulative-committee-based-finality/10360)** (Vitalik Buterin, `ethresear.ch`) | Balance-weighted subsampling (Orbit SSF) and accumulating finality weight across sequential committees (cumulative committee-based finality). | `pq-das` accumulates distinct audited Casper FFG target votes over **100% of active ETH** across multi-epoch rounds, accelerating automatically from ~26.2 h → 38.4 m → 12.8 m as MaxEB consolidation shrinks $S \to 1$. |

### 2.5 Single-Fork Hybrid BLS + PQ & Bounded Effective-Balance Migration Modifier

| Prior Art (Forum / EIP) | What It Proposes | Relationship to `pq-das` |
|---|---|---|
| **Decoupled Registry vs. Quantum Emergency Sunset Threads** (`ethresear.ch` — Coratger, Drake, et al.; `ethereum-magicians.org` EIP-8483 / PQ-Orbit) | Mainstream roadmap favors two forks (pre-registration → hard cutover with forced exits/lockups). Emergency-fork threads discuss sticks (penalties/freezes on unmigrated keys). Hybrid discussions focus on *cryptographic* combiners (signing with classical + PQ simultaneously). | `pq-das` introduces **protocol-level validator-set hybrid mode** in **one fork** (unmigrated validators stay on unaggregated BLS; migrated validators switch to `leanXMSS`) and replaces forced-exit deadlines with a bounded, zero-issuance migration incentive. |
| **EIP-8363** (*Tapered Issuance Burn* — pintail, de Tychey, dapplion, Drake; `ethereum-magicians.org`, withdrawn Oct 2026) | Closest issuance-taper precedent: progressively burns validator issuance as total staking ratio rises above 50% to curb over-staking. | `pq-das` `v1.0` initially used a smooth temporary $(1 - p^4)/2$ PQ issuance bonus peaking at $p^* \approx 66.9\%$ (`+0.245%/yr`). `v1.1` replaces it with a **3-week linear legacy BLS `effective_balance` modifier (`100% → 60%`)** — yielding zero extra ETH issuance (temporary disinflation converging back to `0%` at 100% PQ), a permanent `1.67×` PQ-over-BLS APR and proposer/MEV advantage, and safe retention of `60%` active weight (`19 ETH` for healthy 32-ETH validators). |

### 2.6 Permissionless Off-Chain `leanXMSS` Aggregation for L2s, Bridges & Rollups

| Prior Art (Forum / EIP) | What It Proposes | Relationship to `pq-das` |
|---|---|---|
| **[EIP-8292: PQ Attestation Aggregators](https://ethereum-magicians.org/t/eip-8292-pq-attestation-aggregators/28778)** (`ethereum-magicians.org`, `#28778`) & **`leanVM` / `leanMultisig` threads** (`ethresear.ch`) | Opt-in zkVM/STARK aggregators compressing `leanXMSS` votes into ~256 KiB proofs **for L1 consensus inclusion**. | `pq-das` flips the sequencing: because all 128 raw `leanXMSS` attestation subnets are live from day one, **bridges, rollups, and L2s can adopt `leanXMSS` STARK aggregation permissionlessly off-chain** into contract-verifiable certificates immediately — battle-testing `leanVM` in production before L1 enshrines it. |
| **EIP-8566** (*PQ Light Client Verification* / *Light clients after the sync committee: verifying PQ Orbit core votes directly*, `ethereum-magicians.org` & `ethresear.ch`) | Retires BLS sync committees in favor of direct verification of PQ-Orbit Core votes via a `core_root` commitment. | Complementary to `pq-das` supernode certificates; under `pq-das`, bridges and light clients are never capped at Core-only accountable safety. |

### 2.7 Validator Client Simplicity (Dual-Signature VC-to-BN Submission)

| Prior Art (Forum / EIP) | What It Proposes | Relationship to `pq-das` |
|---|---|---|
| **Distributed validator middlewares and post-quantum signatures** (`ethresear.ch`, PRAWNS / Charon / Web3Signer analysis) | Analyzes stateful `leanXMSS` leaf-management risks, signing-root fencing, and stricter typed Beacon API contracts between middleware, BN, and VC. | `pq-das`'s **dual-signature (BLS + `leanXMSS`) VC-to-BN submission** during the hybrid transition (letting the BN select the active signature from `BeaconState` so VCs stay stateless across `pq_activation_epoch` and reorgs) has **no direct prior art** on either forum. The PRAWNS analysis highlights the essential operational invariant: VCs must still enforce monotonic per-slot leaf state keyed by signing root so a reorg never causes two distinct roots to reuse an XMSS leaf. |

---

## 3. What Appears Genuinely Novel in `pq-das`

While individual primitives in `pq-das` draw on established Ethereum research (`leanXMSS`, EIP-8483, PeerDAS 128-subnet supernodes, FCR, Lazy Slashers, cumulative FFG), **no prior thread on `ethresear.ch` or `ethereum-magicians.org` proposes these five mechanisms or their combination**:

1. **PeerDAS Applied to Attestations (Distributed Attestation Sampling):** Sharding 100% of raw unaggregated PQ attestations across 128 P2P subnets so home nodes and proposers stay under **< 235 KB/s (~563 KB blocks)** while opt-in supernodes verify all ~27,500 votes/slot (**~40 Mbps**).
2. **Secret Proposer VRF Audit Sampling + Strict `inclusion_delay == 1` + $S\times$ EV-Neutral Accounting:** Solving both the free-rider / lazy-broadcaster problem and large-pool committee-cherry-picking in a single slot without custody bits, extra rounds, or rollover bloat.
3. **Full-44M-ETH 32-Slot Off-Chain Slashable Finality Paired with Cumulative Full-Stake On-Chain FFG:** Preserving Ethereum's original 6.4-minute economic finality (plus 12s FCR) for exchanges, bridges, and rollups immediately without Core/Orbit castes or PQ-Decoupled's ~19 MB/slot home-node overhead.
4. **Single-Fork Voluntary Hybrid Migration via a 3-Week Linear BLS `effective_balance` Modifier** (`100% → 60%`): Replacing multi-fork cutovers, forced-exit deadlines, and `v1.0`'s issuance bonus curve with a zero-issuance `1.67×` PQ-over-BLS APR and proposer/MEV advantage that stays above `EJECTION_BALANCE` for healthy 32-ETH validators.
5. **Bridge/L2-First Permissionless Off-Chain `leanXMSS` Aggregation as a Proving Ground for L1:** Turning the live 128-subnet raw PQ attestation firehose into an immediate substrate for rollups and bridges to ship `leanVM`/STARK certificate verifiers before L1 enshrines them.

---

## 4. Open Research Directions Informed by Prior Art

- **Interaction with SEACAST / Gossipsub-Plus:** If future validator counts or signature sizes ever push individual subnets beyond ~50 KB/s, SEACAST's coded sampled broadcast drops cleanly underneath `pq-das` without altering consensus rules.
- **DVT / PRAWNS Dual-Signature Signing Contracts:** Formalizing the Beacon API dual-signature endpoint alongside PRAWNS-style signing-root fencing for distributed validator middleware during the hybrid window.
- **Formal FCR Safety Margins Under Dynamic $S$:** Tightening the finite-sample supernode FCR margin and lean-node 4-subnet abandonment threshold under adversarial targeted-release models from *DAS fork-choice*.
