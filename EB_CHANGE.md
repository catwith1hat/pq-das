# `pq-das` `v1.1` Plan: 3-Week Linear BLS `effective_balance` Modifier (`100% → 60%`)

*Design analysis, protocol mechanics, and concrete migration plan for replacing `pq-das` `v1.0`'s `(1 - p^4) / 2` PQ reward boost with a 3-week linear BLS `effective_balance` modifier floored at `60%`.*

---

## 1. Summary & Motivation (`v1.1` Proposal)

In `pq-das` `v1.0`, migrated PQ validators earn a temporary issuance bonus:

$$\text{bonus}(p) = \frac{1 - p^4}{2}$$

peaking at `+0.245%/yr` temporary extra ETH issuance around `p = 66.9%` PQ stake before tapering to `0%`.

In **`v1.1`**, we remove the special PQ reward boost completely and replace it with a **linear BLS `effective_balance` modifier** anchored to `PQ_DAS_FORK_EPOCH`:

- **Start:** `100%` (`10,000 bps`) at `PQ_DAS_FORK_EPOCH` (`BLS_HAIRCUT_START_DELAY_EPOCHS = 0`).
- **Linear ramp:** Recomputed every epoch linearly over **3 weeks (`21 days` = `4,725` mainnet epochs, ~1.90%/day)** down to `60%` (`BLS_HAIRCUT_FLOOR_BPS = 6000`, a 40% reduction):
  - End of Week 1 (day 7): **`86.7%`**
  - End of Week 2 (day 14): **`73.3%`**
  - End of Week 3+ (day 21+): **`60.0%`** (permanent floor until Stage 3 BLS sunset)
- **Instant recovery:** Once a validator reaches `pq_activation_epoch`, the modifier no longer applies and its `effective_balance` recovers to its full balance (subject to `max_effective_balance`).
- **Upgrade headroom:** At `1,024` EIP-8483 (`0x05`) validator registrations per execution payload, Ethereum has the throughput to onboard all ~880k validators in **~3 hours** (~860 blocks) — well inside the 3-week linear transition window.
- **Overflow-safe config:** Anchoring via `BLS_HAIRCUT_START_DELAY_EPOCHS` and `BLS_HAIRCUT_DURATION_EPOCHS` relative to `PQ_DAS_FORK_EPOCH` ensures default `FAR_FUTURE_EPOCH` configs never overflow.

---

## 2. Economic & Consensus Dynamics (`60%` Floor vs. `v1.0` Curve B)

Let $p \in [0, 1]$ be the active PQ stake share, $B_0$ the pre-modifier total staked ETH (~44M ETH), and $h(e) \in [0.60, 1.00]$ the linear BLS factor at epoch $e$. Effective total active balance is:

$$B_{\text{eff}}(p, h) = B_0 \cdot \bigl(p + (1 - p)h\bigr) = B_0 \cdot f(p, h)$$

Because `base_reward_per_increment` scales as $1 / \sqrt{B_{\text{eff}}}$ while total rewards scale as $\sqrt{B_{\text{eff}}}$:

- **Zero extra issuance (temporary disinflation):** Total consensus issuance scales as $\sqrt{f(p, h)} \le 1$, replacing `v1.0`'s `+0.245%/yr` peak extra issuance with *temporarily lower* issuance until migration completes.
- **Stronger, persistent PQ-to-BLS pull (`1.67×`):** At the `60%` floor, PQ validators permanently earn **`1 / 0.60 = 1.67×` (+66.7%)** the consensus APR of unmigrated BLS validators — stronger than `v1.0`'s `+50%` peak, and it **never fades away** for late laggards at 80–95% adoption.
- **Moves EL MEV & proposer duties to PQ:** Unlike `v1.0` (which only boosted CL issuance), reducing BLS `effective_balance` lowers BLS selection probability in `compute_proposer_index` and `get_ptc`, shifting priority fees, ePBS builder bids, and proposer attestation-inclusion rewards toward PQ validators.
- **No security or liveness cliff:** Even at `p = 0%` adoption after 3 weeks, `f >= 60%` (`~8.8M ETH` accountable safety), and a `32 ETH` PQ vs. `19 ETH` BLS ratio (`1.68×`) is minor compared to Electra's existing `64×` (`32` vs. `2,048 ETH`) spread.

### Economics at the `60%` Floor (vs. `2.51%` Pre-Fork Base APR)

| PQ Share ($p$) | Effective Stake ($f$) | PQ APR (`2.51%` base) | BLS APR | PQ / BLS Spread | Issuance Delta |
|---:|---:|---:|---:|---:|---:|
| `0%` | `60.0%` | **3.24%** (`+29.1%`) | 1.94% (`-22.5%`) | **+130 bps** (`1.67×`) | `-22.5%` |
| `20%` | `68.0%` | **3.04%** (`+21.3%`) | 1.83% (`-27.2%`) | **+122 bps** (`1.67×`) | `-17.5%` |
| `50%` | `80.0%` | **2.81%** (`+11.8%`) | 1.68% (`-32.9%`) | **+112 bps** (`1.67×`) | `-10.6%` |
| `80%` | `92.0%` | **2.62%** (`+4.3%`) | 1.57% (`-37.4%`) | **+105 bps** (`1.67×`) | `-4.1%` |
| `90%` | `96.0%` | **2.56%** (`+2.1%`) | 1.54% (`-38.8%`) | **+103 bps** (`1.67×`) | `-2.0%` |
| `100%` | `100.0%` | **2.51%** (`+0.0%`) | — | — | `+0.0%` |

*(Missed-audit penalties scale with `effective_balance` as well, so BLS validators lose relative weight without suffering amplified downside.)*

### Trade-Off & Optional Phase-2 Extension
- **Trade-off vs. ramp to `0%`:** Because unmigrated BLS keys retain `60%` voting weight indefinitely, complete BLS removal still happens in the Stage 3 sunset fork (just as in `v1.0`).
- **Optional Phase-2 leg:** If stronger eventual deprecation is desired without risking a security cliff, a follow-on rule can lower the factor from `60% → 10%` (or `0%`) **only after PQ stake crosses `p >= 2/3`**, ensuring legacy BLS weight only phases out once PQ stake can already finalize on its own.

---

## 3. Exact Effective-Balance & Hysteresis Mechanics

### Modifier Helper

```python
def get_bls_effective_balance_factor_bps(epoch: Epoch) -> Uint64:
    """
    Linearly scale legacy BLS effective balance from 100% (10,000 bps) down to
    ``BLS_HAIRCUT_FLOOR_BPS`` (6,000 bps = 60%) over ``BLS_HAIRCUT_DURATION_EPOCHS``
    epochs starting at ``PQ_DAS_FORK_EPOCH + BLS_HAIRCUT_START_DELAY_EPOCHS``.
    Safe when ``PQ_DAS_FORK_EPOCH == FAR_FUTURE_EPOCH``.
    """
    if PQ_DAS_FORK_EPOCH == FAR_FUTURE_EPOCH:
        return BLS_HAIRCUT_SCALE
    start_epoch = PQ_DAS_FORK_EPOCH + BLS_HAIRCUT_START_DELAY_EPOCHS
    if epoch <= start_epoch:
        return BLS_HAIRCUT_SCALE
    elapsed = Uint64(epoch - start_epoch)
    if BLS_HAIRCUT_DURATION_EPOCHS == 0 or elapsed >= BLS_HAIRCUT_DURATION_EPOCHS:
        return BLS_HAIRCUT_FLOOR_BPS
    reduction = (
        (BLS_HAIRCUT_SCALE - BLS_HAIRCUT_FLOOR_BPS)
        * elapsed
        // BLS_HAIRCUT_DURATION_EPOCHS
    )
    return Uint64(BLS_HAIRCUT_SCALE - reduction)
```

### Modified `process_effective_balance_updates`

Scaling `balance` **before** the standard Electra/Gloas hysteresis check makes the modifier work seamlessly with existing hysteresis:

```python
def process_effective_balance_updates(state: BeaconState) -> None:
    next_epoch = Epoch(get_current_epoch(state) + 1)
    factor_bps = get_bls_effective_balance_factor_bps(next_epoch)
    HYSTERESIS_INCREMENT = Uint64(EFFECTIVE_BALANCE_INCREMENT // HYSTERESIS_QUOTIENT)
    DOWNWARD_THRESHOLD = HYSTERESIS_INCREMENT * HYSTERESIS_DOWNWARD_MULTIPLIER
    UPWARD_THRESHOLD = HYSTERESIS_INCREMENT * HYSTERESIS_UPWARD_MULTIPLIER

    for index, validator in enumerate(state.validators):
        balance = state.balances[index]
        # Pre-scale balance for legacy BLS validators BEFORE hysteresis evaluation
        if not is_pq_validator(validator, next_epoch):
            balance = Gwei(balance * factor_bps // BLS_HAIRCUT_SCALE)
        max_effective_balance = get_max_effective_balance(validator)

        if (
            balance + DOWNWARD_THRESHOLD < validator.effective_balance
            or validator.effective_balance + UPWARD_THRESHOLD < balance
            or validator.pq_activation_epoch == next_epoch  # Recompute balance on BLS haircut reset
        ):
            validator.effective_balance = min(
                balance - balance % EFFECTIVE_BALANCE_INCREMENT,
                max_effective_balance,
            )
```

### Why Pre-Scaling `balance` Above the `if` Works Cleanly
Standard Ethereum hysteresis uses the deadband **`[effective_balance - 0.25 ETH, effective_balance + 1.25 ETH]`** (`DOWNWARD_THRESHOLD = 0.25 ETH`, `UPWARD_THRESHOLD = 1.25 ETH`):

1. **Smooth 3-week progression:** `state.balances[index]` (real ETH) is untouched. As `balance * factor_bps // BLS_HAIRCUT_SCALE` crosses `0.25 ETH` below `validator.effective_balance`, downward hysteresis steps naturally (`32 → 31 → ... → 19 ETH`).
2. **Anti-flapping preserved:** Once at the `60%` floor, the normal hysteresis deadband prevents oscillation on minor reward/penalty changes.
3. **Instant recovery on PQ activation (including the `1-ETH` trap):** The epoch `is_pq_validator(validator, next_epoch)` flips true, `balance` reverts to full `state.balances[index]` (e.g., `32.01 ETH`), so `19 + 1.25 < 32.01` immediately snaps `effective_balance` back to `32 ETH`. Adding `or validator.pq_activation_epoch == next_epoch` closes the `1-ETH` Day 1–2 upward-hysteresis trap where a `32.05 ETH` `0x01` validator upgrading while at `31 ETH` would otherwise stay stuck until earning `+0.20 ETH` past `32.25 ETH` (~3–4 months at `2.51%` APR).
4. **Trap avoided:** By contrast, naively modifying only `max_effective_balance` *inside* the `if` body (the Electra/Izar pattern) while testing raw `state.balances[index]` in the `if` condition would leave healthy `32.01 ETH` BLS validators stuck at `32 ETH` forever.

---

## 4. Protocol Interactions & Conscious Non-Modifications

To keep the consensus spec diff strictly minimal (confined solely to `process_effective_balance_updates`), **`process_registry_updates`, `is_partially_withdrawable_validator`, `process_withdrawal_request`, and `is_eligible_for_partial_withdrawals` are intentionally left unmodified.** The resulting transitional inconveniences for unmigrated BLS validators are **consciously accepted**: there is zero loss of funds, full exits remain available at all times, and normal behavior restores automatically within 2 epochs of `0x05` PQ activation.

1. **Ejection (`EJECTION_BALANCE = 16 ETH`):**
   - At `h_min = 60%`, a healthy 32-ETH validator drops to **`19 ETH`** — staying **3 ETH above** `EJECTION_BALANCE = 16 ETH`, completely eliminating any 32-ETH exit-queue stampede.
   - Distressed BLS validators with raw balances in **`17–28 ETH`** crossing `<= 16 ETH` and exiting early is a **consciously accepted trade-off** rather than altering `process_registry_updates`.

2. **Withdrawals (`0x01` / `0x02`):**
   - Leaving `max_effective_balance` and the withdrawal eligibility functions unchanged means:
     - **`0x01` automatic reward sweeps** pause while BLS `effective_balance < max_effective_balance`. Rewards accumulate safely in `state.balances[index]` (zero principal drain, zero loss of ETH) and auto-sweep resumes automatically upon PQ activation.
     - **EIP-7002 `0x02` partial withdrawals** pause for BLS validators whose haircut `effective_balance` dips below `32 ETH` (raw balances `32–53 ETH` at the `60%` floor; `>= 54 ETH` validators and full exits remain unaffected) and resume within 2 epochs of PQ activation.
   - Both behaviors are **consciously accepted** transitional inconveniences rather than modifying the withdrawal spec.

3. **Security, liveness & committee variance (resolved by `60%` floor):**
   - `f >= 60%` even at `p = 0%`, keeping accountable safety at `>= 8.8M ETH`.
   - `compute_proposer_index` never degenerates into a 0-EB loop, and 60% ePBS builder payment quorums remain well-defined.
   - `32 ETH` vs. `19 ETH` (`1.68×`) adds minimal committee-weight variance for count-based $S$ committees and supernode fast confirmation.

4. **Quantization & step cadence:**
   - Because `effective_balance` is quantized to `EFFECTIVE_BALANCE_INCREMENT = 1 ETH`, healthy 32-ETH BLS validators move from `32 → 19 ETH` in **13 discrete step epochs** across 21 days (~1 step every **1.6 days** / `~363 epochs`).

5. **Brand-new post-fork BLS deposits & `0x00` validators:**
   - Direct PQ-native deposits (`XMSS_DEPOSIT_PREFIX`) set `pq_activation_epoch = GENESIS_EPOCH` and activate normally at `32 ETH`.
   - New legacy `32 ETH` BLS deposits post-fork receive `19–31 ETH` (`< 32 ETH`) effective balance once `h < 100%` and do not enter the activation queue on BLS — a natural disincentive against creating new BLS debt. Funds are never locked because `process_validator_pq_registration_request` accepts unactivated validators, so submitting `0x05` snaps `effective_balance` to `32 ETH` in 2 epochs.
   - Existing `0x00` BLS validators stay active at `19 ETH` with zero forced exits and migrate via `BLSToExecutionChange` (`0x00 → 0x01`, live in `pq-das`) followed by `0x05`.

---

## 5. Architectural Choice: Direct `validator.effective_balance` vs. Virtual Weight

| Approach | How It Works | Pros | Cons |
|---|---|---|---|
| **A. Direct `validator.effective_balance` (recommended)** | Pre-scale `balance` in `process_effective_balance_updates`, paired with the `60%` floor | Single source of truth; modifies **only** `process_effective_balance_updates` so proposer/PTC selection, Casper FFG, LMD-GHOST, fast confirmation, and rewards inherit it automatically | 1-ETH quantization (~13 step epochs over 3 weeks); consciously accepts transitional BLS ejection/withdrawal corner cases; BLS slashing penalties scale with voting weight |
| **B. Virtual effective-weight accessor** | Keep `validator.effective_balance` raw; apply $h(e)$ via a separate weighted-balance helper everywhere | Smooth bps granularity; no step-epoch bulk updates; full raw-stake slashing on BLS; ejection & withdrawals untouched | Invasive across the entire spec: splits raw vs. weighted effective balance everywhere balances are summed, cached, or passed to fork choice and fast confirmation |

Approach A is dramatically simpler and matches the single-source-of-truth philosophy of `pq-das`.

---

## 6. Concrete `v1.1` Migration Plan

### Phase 1 — Consensus Specification (`vendor/consensus-specs`)
- **`configs/mainnet.yaml` & `configs/minimal.yaml`:**
  - Add `BLS_HAIRCUT_START_DELAY_EPOCHS: 0`.
  - Add `BLS_HAIRCUT_DURATION_EPOCHS: 4725` (mainnet = 21 days) / `16` (minimal).
  - Add `BLS_HAIRCUT_FLOOR_BPS: 6000` (`60%`).
- **`specs/_features/pq_das/beacon-chain.md`:**
  - Replace `PQ_BONUS_SCALE` with `BLS_HAIRCUT_SCALE = Uint64(10000)`.
  - Remove `get_pq_reward_bonus_bps`, `apply_pq_bonus`, and their call sites in `get_flag_index_deltas` and `process_attestation`.
  - Add `get_bls_effective_balance_factor_bps(epoch)`.
  - Add modified `process_effective_balance_updates` (pre-scaling `balance` before hysteresis, Section 3).
  - Leave `process_registry_updates` and all withdrawal functions (`is_partially_withdrawable_validator`, `process_withdrawal_request`, `is_eligible_for_partial_withdrawals`) **unmodified** (conscious decision; Section 4).
- **`specs/_features/pq_das/validator.md`:**
  - Rank audited attestation packing candidates by **`effective_balance` descending** (with `is_pq` as tie-breaker) instead of a pure `is_pq` flag.
- **`specs/_features/pq_das/README.md`:**
  - Update the reward/incentive overview from Curve B `(1 - p^4) / 2` to the 3-week `100% → 60%` linear BLS `effective_balance` modifier.
- **`specs/_features/pq_das/{fork-choice.md, fast-confirmation.md}`:**
  - No structural changes; confirm `SUPERNODE_SAMPLING_MARGIN_BPS` remains sound under a `1.68×` PQ/BLS effective-balance ratio.

### Phase 2 — Executable Spec Tests (`vendor/consensus-specs`)
- Replace `tests/core/pyspec/eth_consensus_specs/test/pq_das/test_rewards_curve_b_adversarial.py` with `test_bls_eb_haircut_adversarial.py` covering:
  1. Linear ramp endpoints (`epoch <= start` → `10000`, week 1/2 interpolation, `epoch >= start + duration` → `6000`) and `FAR_FUTURE_EPOCH` safety.
  2. Pre-scaled hysteresis progression (`32 → 31 → ... → 19 ETH`) over `BLS_HAIRCUT_DURATION_EPOCHS` and anti-flapping at `60%`.
  3. Instant recovery at `pq_activation_epoch` for both `19 → 32 ETH` and the `1-ETH` trap (`31 → 32 ETH` with `32.05 ETH` balance).
  4. Healthy `32 ETH` BLS validators stay active at `19 ETH` without forced exit (confirming unmodified `process_registry_updates`).
  5. Unmodified `0x01` reward sweeps safely retain excess rewards in `state.balances` during the haircut (no principal drain) and resume sweeping once PQ activates.
  6. `1.67×` attester and proposer reward ratio at the `60%` floor with zero extra issuance.
  7. `p = 0%` liveness (`compute_proposer_index` and 60% ePBS builder payment quorum).
- Run the full `pq_das` pyspec suite (`pytest tests/core/pyspec/eth_consensus_specs/test/pq_das/`).

### Phase 3 — Beacon API (`vendor/beacon-APIs`)
- **No schema changes required.** Dual-signature attestation submission is orthogonal, and validator state endpoints already report `balance` and `effective_balance` separately.

### Phase 4 — Reference Client Implementation
- Replace `PQ_BONUS_SCALE` and Curve B helpers with `BLS_HAIRCUT_*` config fields and `get_bls_effective_balance_factor_bps`.
- Update epoch `effective_balance` processing (including post-consolidation updates) to pre-scale `balance` for non-PQ validators before hysteresis evaluation.
- Remove the Curve B bonus branch from block-reward estimation endpoints.
- Update block-production attestation packing to sort candidates by `(effective_balance descending, is_pq descending)`.
- Update unit and E2E tests and verify the full offline test suite.

### Phase 5 — Proposal Docs & Release (`pq-das` parent repo)
- Update `README.md`:
  - Section 1 (Summary), Section 2.2 (comparison table), Section 4 (replace Curve B with the 3-week `100% → 60%` linear BLS EB modifier), Section 6.4 (stakeholder table), Section 7 (Endgame), Section 9 (Alternatives Considered — archive `v1.0` Curve B), and version badge.
- Update `PRIOR_ART.md` (Sections 2.5 and 3) to reflect replacing the issuance bonus curve with the bounded `60%` linear effective-balance modifier.
- Update `CHANGELOG.md` with the new release entry and updated submodule commit pins.
- Commit, tag, and push the parent repo (and updated submodule branches).

---

## 7. Ready for Phase 1

Confirm to start executing Phase 1 with the **flat `60%` floor** (`BLS_HAIRCUT_DURATION_EPOCHS = 4725`, `BLS_HAIRCUT_FLOOR_BPS = 6000`) and release tag **`v1.1`** (noting it as a pre-mainnet proposal iteration in [`CHANGELOG.md`](./CHANGELOG.md), since `CHANGELOG.md` defines major versions for consensus/economic-breaking changes).
