# Alternative Migration Incentive: Linear BLS `effective_balance` Haircut

*Design analysis for a candidate `pq-das` `v1.1` revision replacing the `v1.0` `(1 - p^4) / 2` PQ reward boost with a time-phased linear haircut on legacy BLS `effective_balance`.*

---

## 1. Motivation & Mechanism

In `pq-das` `v1.0`, migrated PQ validators earn a temporary issuance bonus:

$$\text{bonus}(p) = \frac{1 - p^4}{2}$$

peaking at `+0.245%/yr` temporary extra ETH issuance around `p = 66.9%` PQ stake before tapering to `0%`.

The proposed alternative removes the special PQ reward boost completely and instead applies a **linear haircut factor** $h(e) \in [h_{\min}, 1]$ to the effective balance of every unmigrated BLS validator across a 3-month window (`~90 days` = `20,250 epochs` between `BLS_HAIRCUT_START_EPOCH` and `BLS_HAIRCUT_END_EPOCH`):

- For `e <= BLS_HAIRCUT_START_EPOCH`: $h(e) = 1$ (100% effective balance).
- For `BLS_HAIRCUT_START_EPOCH < e < BLS_HAIRCUT_END_EPOCH`: $h(e)$ decreases linearly each epoch toward $h_{\min}$:
  $$h(e) = 1 - (1 - h_{\min}) \cdot \frac{e - E_{\text{start}}}{E_{\text{end}} - E_{\text{start}}}$$
- For `e >= BLS_HAIRCUT_END_EPOCH`: $h(e) = h_{\min}$.
- Once a validator reaches `pq_activation_epoch`, the haircut lifts immediately and its `effective_balance` returns to its full balance (subject to `max_effective_balance`).

---

## 2. Economic & Consensus Dynamics vs. `v1.0` Curve B

Let $p \in [0, 1]$ be the active PQ stake share, $B_0$ the pre-haircut total staked ETH (~44M ETH), and $h \in [h_{\min}, 1]$ the current BLS haircut factor. The effective total active balance becomes:

$$B_{\text{eff}}(p, h) = B_0 \cdot \bigl(p + (1 - p)h\bigr) = B_0 \cdot f(p, h)$$

Because Ethereum's `base_reward_per_increment` scales as $1 / \sqrt{B_{\text{eff}}}$ while total rewards scale as $\sqrt{B_{\text{eff}}}$:

- **Zero extra issuance (temporary disinflation):** Total consensus issuance scales as $\sqrt{f(p, h)} \le 1$, replacing `v1.0`'s `+0.245%/yr` peak extra issuance with *temporarily lower* issuance until migration completes.
- **Automatic two-sided APR spread:** PQ validators automatically earn $1 / \sqrt{f(p, h)} \ge 1\times$ base APR, while BLS validators earn $h / \sqrt{f(p, h)} \le 1\times$ base APR — yielding a **$1 / h$ PQ-to-BLS yield ratio** with no bespoke bonus curve.
- **Moves EL MEV & proposer duties to PQ:** Unlike `v1.0` (which only boosted CL issuance), lowering BLS `effective_balance` lowers BLS selection probability in `compute_proposer_index` and `get_ptc`, shifting priority fees, ePBS builder bids, and proposer attestation-inclusion rewards toward PQ validators.
- **Gradual BLS weight deprecation:** Unresponsive or cold legacy BLS keys gradually lose Casper FFG and LMD-GHOST voting weight, reducing the risk of stalled finality and bounding the consensus weight of quantum-vulnerable BLS keys without requiring an immediate sunset fork.
- **Framing shift:** `v1.0` uses a pure issuance carrot with zero balance reduction. A linear haircut is a **zero-issuance relative carrot paired with gradual BLS weight deprecation** — still substantially gentler than a hard forced-exit deadline if paired with the guards in Section 3.

### Illustrative Economics Table

Relative to the pre-haircut baseline (`p = 0%, h = 100%`, full security = $B_0$):

| PQ Share ($p$) | BLS Factor ($h$) | Effective Stake ($f$) | PQ APR Multiplier | BLS APR Multiplier | PQ / BLS Ratio | Total Issuance Delta |
|---:|---:|---:|---:|---:|---:|---:|
| `0%` | `100%` | `100.0%` | `1.000×` (`+0.0%`) | `1.000×` (`+0.0%`) | `1.00×` | `+0.0%` |
| `20%` | `75%` | `80.0%` | `1.118×` (`+11.8%`) | `0.839×` (`-16.1%`) | `1.33×` | `-10.6%` |
| `50%` | `50%` | `75.0%` | `1.155×` (`+15.5%`) | `0.577×` (`-42.3%`) | `2.00×` | `-13.4%` |
| `50%` | `25%` | `62.5%` | `1.265×` (`+26.5%`) | `0.316×` (`-68.4%`) | `4.00×` | `-20.9%` |
| `80%` | `25%` | `85.0%` | `1.085×` (`+8.5%`) | `0.271×` (`-72.9%`) | `4.00×` | `-7.8%` |
| `90%` | `10%` | `91.0%` | `1.048×` (`+4.8%`) | `0.105×` (`-89.5%`) | `10.00×` | `-4.6%` |
| `100%` | `0%` | `100.0%` | `1.000×` (`+0.0%`) | `0.000×` (`-100.0%`) | — | `+0.0%` |

*(Penalties for missed audits continue scaling with `effective_balance` as well, so BLS validators also lose relative weight without experiencing amplified downside.)*

---

## 3. Protocol Edge Cases & Interactions (Electra / Gloas / `pq-das`)

Mutating `validator.effective_balance` directly interacts with five consensus mechanisms that must be handled explicitly:

1. **Accidental forced exits (`EJECTION_BALANCE = 16 ETH`) and solo-staker asymmetry**
   - `process_registry_updates` forcibly exits any active validator whose `effective_balance <= EJECTION_BALANCE`.
   - On a 90-day linear ramp to `0%`, a **32-ETH solo staker** hits `16 ETH` at **50% haircut (day 45)**, while a **2,048-ETH consolidated BLS validator** remains active until **99.2% haircut (day 89.3)**.
   - Hundreds of thousands of 32-ETH validators crossing `16 ETH` in the same epoch would trigger a months-long exit-queue stampede.
   - **Mitigation:** Guard `process_registry_updates` to test un-haircut `state.balances[i] <= EJECTION_BALANCE` (or impose a floor above 50%, though balances between 17–31 ETH would still require the guard).

2. **`0x01` / `0x02` withdrawals (reward freeze vs. principal drain)**
   - Automatic partial sweeps (`is_partially_withdrawable_validator`) require `effective_balance == max_effective_balance && balance > max_effective_balance`:
     - Lowering `effective_balance` while leaving `max_effective_balance` unchanged **freezes reward auto-sweeps** for every BLS validator as soon as its effective balance drops by 1 ETH.
     - Conversely, lowering `max_effective_balance` alongside the haircut **forcibly drains principal ETH** out of `0x01`/`0x02` validators step-by-step (while leaving `0x00` validators untouched).
   - Execution-triggered `0x02` partial withdrawals (`is_eligible_for_partial_withdrawals`) require `effective_balance >= MIN_ACTIVATION_BALANCE` (32 ETH) and stop working once a BLS validator falls below 32 ETH.
   - **Mitigation:** Check raw `balance` (or un-haircut effective balance) rather than haircut `effective_balance` in both withdrawal eligibility checks.

3. **Effective-balance hysteresis blocks the haircut**
   - Standard `process_effective_balance_updates` only recomputes `effective_balance` when `balance` exits the `[effective_balance - 1.25 ETH, effective_balance + 0.25 ETH]` hysteresis band.
   - For a healthy 32.01-ETH BLS validator, that condition is `False` every epoch, so capping `effective_balance` only inside the hysteresis branch would silently do nothing.
   - **Mitigation:** Compute the haircut cap for every `!is_pq_validator(validator, next_epoch)` unconditionally each epoch and lower `effective_balance` whenever `validator.effective_balance > haircut_cap`. Once `is_pq_validator` flips true, normal upward evaluation restores `effective_balance` immediately.

4. **Security & liveness cliff if $h \to 0$ while PQ adoption $p$ lags**
   - **Degenerate proposer selection at 0 EB:** `compute_proposer_index` loops until `effective_balance * max_random_value >= max_effective_balance * random_value`. If `effective_balance == 0` across all active validators (e.g., `p = 0%` at `END_EPOCH`), selection succeeds only on `random_value == 0` (~65,536 iterations per slot), and an audited committee of all-0-EB validators breaks the 60% ePBS builder payment quorum check.
   - **Accountable safety shrinkage:** Slashable stake (and Casper FFG economic security) shrinks to $\frac{1}{3} B_{\text{eff}}$. If custodial stake lags after 3 months (for example `p = 20%, h = 5%`), $f = 0.24$ and accountable safety drops from `~14.7M ETH` to `~3.5M ETH`.
   - **Higher per-committee weight variance & block-space drag:** Because `pq-das` partitions validators into $S$ committees by *count* (~256 validators/committee), extreme ratios between 32–2,048 ETH PQ validators and 1-ETH BLS validators widen per-committee weight variance for builder payment quorums and supernode fast confirmation (`SUPERNODE_SAMPLING_MARGIN_BPS`), while low-EB BLS signatures still consume `MAX_ATTESTATION_SIGNATURES_PER_BLOCK` slots.
   - **Mitigation:** Enforce a **non-zero floor** (e.g., `BLS_HAIRCUT_FLOOR_BPS` = `1,000`–`2,500`, i.e., `10%`–`25%`, plus a minimum `1 ETH` per active validator) **and/or** gate the final ramp below ~25% on PQ stake crossing a supermajority threshold (e.g., $p \ge 2/3$) so a fixed calendar deadline cannot hollow out Ethereum's security budget.

5. **1-ETH quantization & lockstep step epochs**
   - Because `effective_balance` is quantized to `EFFECTIVE_BALANCE_INCREMENT = 1 ETH`, virtually all 32-ETH BLS validators drop by 1 ETH in the exact same epoch roughly once every `2.81 days` (~32 bulk-mutation epochs across a 90-day ramp).
   - This is functionally benign, but creates periodic state-update spikes compared to a continuous per-epoch reward curve.

---

## 4. Architectural Choice: Direct `effective_balance` vs. Virtual Effective Weight

| Approach | How It Works | Pros | Cons |
|---|---|---|---|
| **A. Direct `validator.effective_balance` haircut** | Apply the linear cap inside `process_effective_balance_updates`, paired with ejection, withdrawal, and floor guards | Single source of truth: proposer/PTC selection, Casper FFG, LMD-GHOST, fast confirmation, and rewards inherit it automatically | Requires explicit ejection/withdrawal guards; 1-ETH quantization and ~32 lockstep step epochs; BLS slashing penalties shrink with voting weight |
| **B. Virtual effective-weight accessor** | Keep `validator.effective_balance` raw; apply $h(e)$ only through a separate weighted-balance helper | Smooth basis-point granularity; no step-epoch bulk mutations; full raw-stake slashing on BLS; ejection and withdrawals untouched | Invasive across the spec: splits raw vs. weighted effective balance everywhere balances are summed, cached, or passed to fork choice and fast confirmation |

Approach A is significantly simpler at the specification level provided the Section 3 guards are included.

---

## 5. Specification & Beacon API Delta from `v1.0` (Approach A)

- **Configs & presets (`configs/{mainnet,minimal}.yaml`, `presets/*/pq_das.yaml`):**
  - Remove `PQ_BONUS_SCALE`.
  - Add `BLS_HAIRCUT_START_EPOCH`, `BLS_HAIRCUT_END_EPOCH`, `BLS_HAIRCUT_FLOOR_BPS`, and `BLS_HAIRCUT_SCALE = 10_000`.
- **`beacon-chain.md`:**
  - Remove `get_pq_reward_bonus_bps`, `apply_pq_bonus`, and their call sites in `get_flag_index_deltas` and `process_attestation`.
  - Add `get_bls_effective_balance_factor_bps(epoch)`.
  - Modify `process_effective_balance_updates` to clamp `!is_pq_validator(validator, next_epoch)` unconditionally every epoch and allow full restoration once `pq_activation_epoch` is reached.
  - Guard `process_registry_updates` (ejection) and `is_partially_withdrawable_validator` / `is_eligible_for_partial_withdrawals` to evaluate un-haircut `balance`.
- **`validator.md`:**
  - Rank block-packing attestation candidates by **`effective_balance` descending** (with PQ status as tie-breaker) instead of a pure `is_pq` flag, maximizing proposer rewards across both consolidation and the haircut.
- **`fork-choice.md` & `fast-confirmation.md`:**
  - Structurally unchanged; re-check `SUPERNODE_SAMPLING_MARGIN_BPS` assumptions under high effective-balance variance between PQ and BLS validators.
- **Beacon API (`vendor/beacon-APIs`):**
  - **No breaking changes required.** Dual-signature attestation submission is orthogonal, and existing validator state endpoints already expose both `balance` and `effective_balance`.

---

## 6. Open Design Questions for `v1.1`

1. **Haircut floor ($h_{\min}$) and adoption gating:** Should the 3-month linear ramp stop at a non-zero safety floor (e.g., `10%` or `25%`, minimum `1 ETH`), or continue to `0%` — and if `0%`, should the final leg be gated on PQ stake reaching $p \ge 2/3$ to prevent an accountable-safety collapse?
2. **Forced exits & withdrawals:** Should BLS validators remain immune to `EJECTION_BALANCE = 16 ETH` forced exits and retain uninterrupted reward sweeps during the haircut (preserving `pq-das`'s zero-forced-exit design), or is ejecting unmigrated 32-ETH BLS validators at 50% haircut desired?
3. **Version numbering:** Per [`CHANGELOG.md`](./CHANGELOG.md) (`vMAJOR.MINOR`, where major versions indicate consensus- or economic-breaking changes), should this revision be tagged `v1.1` (treating `v1.x` as pre-mainnet proposal iterations) or `v2.0`?
