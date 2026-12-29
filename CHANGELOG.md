# Changelog

`pq-das` uses **`vMAJOR.MINOR`** proposal versioning:

- **Major versions (`v1.0`, `v2.0`, …):** protocol-, consensus-, or economic-design-breaking revisions.
- **Minor versions (`v1.1`, `v1.2`, …):** non-breaking refinements, clarifications, documentation updates, and ecosystem or client implementation milestones.

---

## [v1.1] — 2026-12-29

*Pre-mainnet proposal iteration replacing `v1.0`'s temporary `(1 - p^4) / 2` PQ issuance bonus curve with a zero-issuance, 3-week linear legacy BLS `effective_balance` modifier (`100% → 60%`).*

### Proposal & Economics
- **Linear BLS `effective_balance` modifier ([`README.md`](./README.md), [`EB_CHANGE.md`](./EB_CHANGE.md), [`PRIOR_ART.md`](./PRIOR_ART.md)):**
  - Starts at `100%` (`10,000 bps`) at `PQ_DAS_FORK_EPOCH` (`BLS_HAIRCUT_START_DELAY_EPOCHS = 0`) and recomputes linearly every epoch over **3 weeks (`21 days` = `4,725` mainnet epochs)** down to a permanent **`60%` floor** (`BLS_HAIRCUT_FLOOR_BPS = 6000`).
  - Eliminates all extra ETH issuance (temporary disinflation converging back to `0%` at 100% PQ) and creates a permanent `1.67×` (`+66.7%`) PQ-over-BLS APR, proposer-selection, and EL MEV advantage (`>= 8.8M ETH` accountable safety even at `p = 0%`).
  - Pre-scales `balance` before standard Electra/Gloas hysteresis (`[effective_balance - 0.25 ETH, effective_balance + 1.25 ETH]`) and resets unconditionally on `pq_activation_epoch` (`or validator.pq_activation_epoch == next_epoch` closes the Day 1–2 `1-ETH` trap).
  - Consciously leaves `process_registry_updates` and all withdrawal functions unmodified (healthy 32-ETH validators stop at `19 ETH`, above `EJECTION_BALANCE = 16 ETH`; distressed `17–28 ETH` exits and paused `0x01`/`0x02` partial withdrawals are accepted transitional inconveniences with zero loss of funds).
  - Explicitly documents the non-locking post-fork `32 ETH` legacy BLS deposit side effect (`19–31 ETH < 32 ETH` effective balance blocks BLS activation while direct PQ-native deposits activate normally and `0x05` unblocks unactivated legacy deposits in 2 epochs).
- **Also included since `v1.0` tag:** Public-good off-chain `leanXMSS` aggregation certificates section (`6.3`, explicitly out of consensus) and random 1-of-`S` cumulative FFG accumulation explanation (`5.1`).

### Consensus Specification
- **`vendor/consensus-specs` @ `0a35e92f7` (`pq-das` branch):**
  - Added `BLS_HAIRCUT_START_DELAY_EPOCHS: 0`, `BLS_HAIRCUT_DURATION_EPOCHS: 4725` (mainnet) / `16` (minimal), `BLS_HAIRCUT_FLOOR_BPS: 6000`, and `BLS_HAIRCUT_SCALE = 10000`.
  - Removed `PQ_BONUS_SCALE`, `get_pq_reward_bonus_bps`, and `apply_pq_bonus`; added `get_bls_effective_balance_factor_bps` (with `FAR_FUTURE_EPOCH` and `DURATION == 0` guards) and modified `process_effective_balance_updates`.
  - Updated `validator.md` block attestation packing to rank by descending `effective_balance` (PQ tie-break).
  - Replaced `test_rewards_curve_b_adversarial.py` with `test_bls_eb_haircut_adversarial.py` and updated `test_fork_upgrade.py`.

### Beacon API Specification
- **`vendor/beacon-APIs` @ `f37bf23` (`pq-das` branch):** Unchanged (no schema changes required).

### Client Implementations (5 Clients)
- **`vendor/lighthouse` @ `4005274c8` (`pq-das` branch):**
  - Replaced `PQ_BONUS_SCALE` / Curve B helpers with `BLS_HAIRCUT_*` config fields (including bundled `mainnet.yaml` / `minimal.yaml`) and `ChainSpec::get_bls_effective_balance_factor_bps`.
  - Updated `single_pass.rs` (`process_single_effective_balance_update`, covering normal, pending-deposit, and post-consolidation updates), removed Curve B from `per_block_processing/pq_das.rs`, `per_epoch_processing/pq_das.rs`, and `beacon_block_reward.rs`, and updated `pq_das_attestations.rs` ranking.
  - Replaced Curve B test with `audited_only_rewards_penalties_bls_eb_haircut_and_builder_payments` covering ramp, `1-ETH` trap reset, post-fork deposit behavior, `1.67×` ratio, and builder quorum.
- **`vendor/nimbus` @ `c63571bf9` (`pq-das` branch):**
  - Full `pq-das` `v1.1` implementation across spec types/presets, dual BLS/`leanXMSS`/VRF, STF, fork choice & `SupernodeFastConfirmationStore`, 128-subnet P2P & `MetaDataV4`, Beacon API dual-signature attestation selection, validator client, and 3-clause slashing protection (with debug `nimbus_beacon_node` & `nimbus_validator_client` builds and PQ regression suites passing).
- **`vendor/prysm` @ `46e2dedcdc` (`pq-das` branch):**
  - Full `pq-das` `v1.1` implementation across config/params, proto/SSZ/state/DB, core STF, fork choice & `SupernodeFastConfirmationStore`, 128-subnet P2P & `MetaDataV4`, Beacon API dual-signature submission, validator client, and 3-clause slashing protection (with `beacon-chain` & `validator` builds and `pq_das` Go tests passing).
- **`vendor/lodestar` @ `6705393f55` (`pq-das` branch):**
  - Full `pq-das` `v1.1` implementation across Zig (`src/`, `bindings/napi/`) and TypeScript (`packages/*`), covering types, STF, fork choice & `SupernodeFastConfirmationStore`, `attestations.v2` dual-signature selection, 128-subnet P2P, and 3-clause slashing protection (with Zig `0.17.1` minimal/mainnet bindings, 17 TS packages, Zig tests, and 93/93 Vitest tests passing).
- **`vendor/teku` @ `f3ba361266` (`pq-das` branch):**
  - Full `pq-das` `v1.1` implementation across `SpecMilestone.PQ_DAS`, SSZ schemas, consensus/economics logic, `SupernodeFastConfirmationStore`, P2P & `MetaDataV4`, Beacon REST API dual-signature selection, validator client, and 3-clause slashing protection (with `:teku:compileJava` and Gradle suites passing).

---

## [v1.0] — 2026-12-28

Initial complete release of the `pq-das` proposal, spanning economic design, executable consensus specification, dual-signature Beacon API specification, and a full reference client implementation in Lighthouse.

### Proposal & Economics
- **Design & Upgrade Path ([`README.md`](./README.md), [`PRIOR_ART.md`](./PRIOR_ART.md), [`alternatives/`](./alternatives/)):**
  - Single-fork hybrid BLS + `leanXMSS`/VRF upgrade directly on Gloas (`PQ_DAS_FORK_VERSION = 0xda500000`, zero forced exits).
  - 128-subnet distributed attestation sampling keeping lean/proposer bandwidth under 235 KB/s (~563 KB blocks) while supernodes observe all 128 subnets.
  - Strict single-slot (`inclusion_delay == 1`), secret, ungrindable VRF-audited committee selection with `S`-scaled EV-neutral rewards and penalties.
  - Self-terminating PQ incentive curve `(1 - p^4) / 2` (+50% max relative bonus, peak temporary extra issuance at ~66.9% PQ stake, tapering smoothly to 0%).
  - Cumulative full-stake on-chain Casper FFG paired with 12-second supernode Fast Confirmation Rule (FCR) and 6.4-minute full-stake slashable finality.
  - 3-clause slashing (same-epoch equivocation, FFG double vote, FFG surround vote).
  - Live zero-ETH-fee EIP-8483 (`0x05` validator / `0x06` builder) execution-layer key registration with `epoch + 2` activation, plus EIP-8365 disallowing new `0x00` BLS-credential deposits.
  - Stateless dual-signature VC-to-BN attestation submission (BLS + `leanXMSS` submitted together; BN selects the active signature from `BeaconState`).

### Consensus Specification
- **`vendor/consensus-specs` @ `24afc75ed` (`pq-das` branch):**
  - Executable Python specification across `beacon-chain.md`, `fork.md`, `fork-choice.md`, `fast-confirmation.md`, `p2p-interface.md`, `validator.md`, and `builder.md`.
  - Mainnet and minimal presets/configs and adversarial test suite.

### Beacon API Specification
- **`vendor/beacon-APIs` @ `f37bf23` (`pq-das` branch):**
  - Dual-signature (`bls_signature` + `xmss_signature`) submission schema on `POST /eth/v2/beacon/pool/attestations` and `single_attestation` SSE event updates with CL-side active-signature selection from `BeaconState`.

### Reference Client Implementation
- **`vendor/lighthouse` @ `9ddee162d` (`pq-das` branch):**
  - Complete 5-milestone `pq_das` implementation (`0d4c9b332`, `18b166304`, `99cd2881f`, `397dfa7e2`, `9ddee162d`) atop `eaabe7c73`:
    - Consensus types, presets, config, dual-signature attestation DTO, and fork boilerplate.
    - State processing, fork upgrade, dual-mode BLS/`leanXMSS`/VRF verification, secret VRF-audited committees, 3-clause slashing, cumulative FFG rounds, and `(1 - p^4) / 2` rewards.
    - `proto_array`, `fork_choice`, and supernode `fast_confirmation`.
    - Dual-signature Beacon API endpoints, `SingleAttestationPoolPqDas`, `PubsubMessage::AttestationPqDas`, and validator client support (3-clause slashing protection DB, signing, Web3Signer, validator store/services).
    - Store HDiff v2 PQ validator persistence, Engine API (`new_payload_v5_pq_das`, `get_payload_v6`, `0x05`/`0x06` requests), operation pool, P2P/ENR/gossip (`MetaDataV4`, no `syncnets`), block production, HTTP API bid/slashing/exit endpoints, and E2E integration tests.
