# Changelog

`pq-das` uses **`vMAJOR.MINOR`** proposal versioning:

- **Major versions (`v1.0`, `v2.0`, …):** protocol-, consensus-, or economic-design-breaking revisions.
- **Minor versions (`v1.1`, `v1.2`, …):** non-breaking refinements, clarifications, documentation updates, and ecosystem or client implementation milestones.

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
