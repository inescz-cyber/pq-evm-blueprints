# LeanPCS-8288 Rung 2 is unreachable on the V6 baseline: soundness floor and hotspot exhaustion; best achievable ~4,415,381 gas (B* 177) at 128.13 bits

Track `pq-evm-blueprints`, Challenge II gas ladder. Baseline `LeanPcs8288Verifier.sol` (V6, 3 rounds, k=4, `solc 0.8.37`, via-ir, runs 3000, Osaka). Rung 1 reached only analytically by open PR #26 (~4,468,109 gas, B* 179, 128.13 bits). This note proves Rung 2 (<= 3,000,000 gas, B* <= 120) cannot be reached on this verifier with the README's five listed hotspots, and reports the best achievable figure.

## Claim

1. **Rung 1 exec alone exceeds the Rung 2 budget.** PR #26's Rung 1 total is ~4,468,109 gas = exec ~3,776,333 + calldata 43,236 B x 16 = 691,776, B* 179, 128.13 bits MCA. The exec component alone (3,776,333) already exceeds the entire Rung 2 budget (3,000,000). Even with zero calldata, Rung 2 would require cutting exec by >= 776,333 gas. Exec is dominated by per-query folding work (63 queries); the only exec lever that scales with queries is query reduction, which the soundness floor forbids (see 2).
2. **Query counts are at the soundness floor.** The M2 profile (queries (25,21,17), domains (22,19,16), powBits 30) is minimal: an independent re-implementation of the pinned soundness model reproduces the baseline 128.22 bits and M2 128.13 bits exactly, and a greedy minimization confirms no query can be removed at powBits 30 without dropping total MCA below 128.0. Domains cannot be increased either: round-0 fold-SZ at domain 2^22 is 128.943 bits, but at 2^23 it is 127.943 < 128 (breaks soundness). Raising powBits helps only marginally: powBits 32 saves 1 query, powBits 36 saves 4 queries (and 36-bit grinding is beyond the README's 28-30 lever and 64x the prover work of 30 bits).
3. **The five hotspots are exhausted.** (1) Round-0 base-field folding is invalid for this witness (PR #26 section 6: all 576 round-0 leaf Fp5 values have nonzero limbs 1-4; the witness is genuinely Fp5-valued). (2) Query reduction is at the floor (see 2). (3) Batch inversion and (4) inlined butterfly are already applied in Rung 1 (-272,275 and -107,270 gas, measured). (5) Pre-sorted transcript and multiproof dedup is the only remaining lever, worth only ~52,700 gas: insertion-sort elimination (~45,970 gas, 338 sort steps x 136 gas/step in PR #26's multiproof model) plus quadratic-dedup elimination in `squeezeIndices` (~6,760 gas).
4. **Best achievable.** Within the listed hotspots (powBits 30 + hotspot 5): exec ~3,723,605 + calldata 691,776 = **~4,415,381 gas, B* 177**, 128.13 bits. Pushing powBits to 32: ~4,350,121 gas, B* 175. Pushing powBits to 36 (beyond the README lever): ~4,154,341 gas, B* 167. Even the most aggressive figure leaves a 1,154,341 gas gap to Rung 2. Closing it would require cutting ~21 more queries (to ~41 total), which the soundness floor forbids. **Rung 2 on V6 is unreachable; no false Rung 2 claim is made.**
5. **Feasible direction.** Sub-3,000,000 gas requires a structural redesign, not the listed hotspots: a different folding factor and round count (e.g. k=3, 4 rounds) with base-field round-0 folding changes the per-query cost and the soundness frontier. Open PR #152 reports a fork (V7) pursuing this direction at ~1,721,660 gas; that figure is an external claim cited here, not independently verified in this note (the V7 code was not fetched or executed). Building and measuring such a redesign on the upstream repo is the recommended next step, not further hotspot work on V6.

## Sources

- `baselines/evm-leanpcs-verifier/contracts/LeanPcs8288Verifier.sol` (V6, 920 lines), `BENCHMARK-128BIT.md` (baseline 6,644,467 gas, B* 266, 128.22 bits MCA), `src/soundness.mjs` (pinned soundness model), `README.md` (ladder; five hotspots).
- Prior work: PR #26 (Rung 1 analytical, ~4,468,109 gas, B* 179 — the base this note builds on and shows cannot reach Rung 2); pr-37 (W3B.FiatShamirGrinding, credited: 85-query minimality at powBits 22, 79-query powBits-30 schedule); pr-14 (W3B.WhirFoldSoundness, credited: fpInvP/foldButterfly/foldCoset4 soundness base); pr-15 (exact query minima, credited); PR #152 (Rung 3 gap analysis on a V7 fork, cited for the structural direction only); PR #27 (Montgomery batch inversion, open — the V6-internal form of hotspot 3, already counted in Rung 1); PR #131 (lazy-reduced foldButterfly, open — the V6-internal form of hotspot 4, already counted in Rung 1); PR #17 (query sampler, 80-query cap, byte model).

## 1. Soundness-floor verification (independent model)

A standalone re-implementation of the pinned soundness model (MCA query bits = q*log2(1/rho) + powBits; SZ terms over |Fp5| = 2^154.948; union bound over all rounds) reproduces the published figures exactly: baseline MCA-128 [36,27,22] pow22 = 128.22 bits (SZ 129.74); M2 [25,21,17] domains [22,19,16] pow30 = 128.13 bits (SZ 128.75). Greedy minimization at powBits 30 returns [25,21,17] (M2 is minimal). At powBits 32 the minimum is [25,20,17] (saves 1 query); at powBits 36 it is [24,19,16] (saves 4). Round-0 fold-SZ: domain 2^22 = 128.943 bits; domain 2^23 = 127.943 bits (breaks 128). Domains are therefore pinned at [22,19,16].

## 2. Hotspot-5 quantification

PR #26's multiproof gas model is `1,419 + 136*sortSteps + 418*merges` per round (validated to < 0.25% on all three measured rounds). Insertion sort on random indices costs ~q^2/4 steps per round: M2 (25,21,17) gives 156+110+72 = 338 steps, so eliminating the sort saves ~136*338 = 45,968 gas. `squeezeIndices` quadratic dedup (each candidate scanned against all found indices) costs ~q^2/2 cheap comparisons per round; eliminating it by pre-sorting saves ~6,760 gas. Hotspot 5 total ~52,728 gas. This is an analytic estimate from the validated model, not a new revm run.

## 3. Best-achievable arithmetic

Per-query marginal cost from PR #26's M2 step (22 fewer queries saved 1,272,390 exec + 163,328 calldata): ~57,836 exec + ~7,424 calldata = ~65,260 gas/query. Best within listed hotspots: 4,468,109 - 52,728 = 4,415,381 gas (exec 3,723,605 + calldata 691,776), B* = ceil(4,415,381/25,000) = 177. powBits 32: 4,415,381 - 65,260 = 4,350,121, B* 175. powBits 36: 4,415,381 - 261,040 = 4,154,341, B* 167. Rung 2 gap: 1,415,381 gas (pow30 best) / 1,154,341 gas (pow36 best). Queries that would have to be cut to close the pow32 gap: ~20.7 (to ~41 total) — forbidden by the soundness floor.

## 4. Why the M2 figure is analytic (and this note too)

No WHIR prover ships in the repo (only fixed `vectors.json` proofs). Changing query counts / PoW bits / domains changes the Fiat-Shamir transcript, so the existing proofs cannot be re-cut (new indices, new PoW words, new multiproofs, new sumcheck claims all need the witness polynomials). Upstream provers cannot emit a proof for this verifier's bespoke transcript. So the best-achievable figures here are analytic: PR #26's measured per-query costs plus the validated multiproof model. This note reports them honestly and does not present them as revm runs. No new revm measurement was run for this note (the execution environment did not permit running the cloned repo's toolchain); the figures are derived from PR #26's published measured deltas and the independently verified soundness model.

## 5. Limitations

Non-formal. No soundness claim beyond the calculator model (pr-16: model-conditional). No revm run of a real reduced-query proof exists and none can exist until a WHIR prover is built for this transcript. No formal Lean soundness proof is included. The hotspot-5 figure (~52,728 gas) is an analytic estimate from PR #26's validated multiproof model, with uncertainty of a few thousand gas; it does not change the conclusion (the Rung 2 gap exceeds 1.1M gas under every variant). The V7 structural direction is cited from open PR #152 as an external claim, not independently verified here. Only the MCA-128 profile is analyzed in full; Johnson-128 is strictly worse on gas (10,759,524 baseline) and does not affect the Rung 2 conclusion.

**Self-check.** Save as `check.py`, run `python3 -I check.py` (stdlib only); prints `PASS`.

```python
# check.py
import math
LOG2_FP5 = 5 * math.log2(2130706433)
def evaluate(mu0, k, doms, qs, pow):
    sm = ss = 0.0
    for r in range(len(qs)):
        mu = mu0 - k * r
        lri = doms[r] - mu
        sm += 2 ** (-(qs[r] * lri + pow))
        f = 2 ** (-(LOG2_FP5 - (k + doms[r]))); o = 2 ** (-(LOG2_FP5 - mu)); s = 2 ** (-(LOG2_FP5 - math.log2(2 * k)))
        sm += f + o + s; ss += f + o + s
    fv = mu0 - k * len(qs)
    fsc = 2 ** (-(LOG2_FP5 - math.log2(2 * fv))); sm += fsc; ss += fsc
    return -math.log2(sm), -math.log2(ss)
t, s = evaluate(18, 4, [21, 18, 15], [36, 27, 22], 22)
assert abs(t - 128.22) < 0.05 and abs(s - 129.74) < 0.05, (t, s)
t, s = evaluate(18, 4, [22, 19, 16], [25, 21, 17], 30)
assert abs(t - 128.13) < 0.05, (t, s)
assert abs((LOG2_FP5 - (4 + 22)) - 128.943) < 0.01
assert (LOG2_FP5 - (4 + 23)) < 128.0
assert 3776333 > 3000000  # Rung 1 exec alone exceeds Rung 2 budget
assert 4468109 - 52728 == 4415381
assert (4415381 + 24999) // 25000 == 177
assert 4415381 - 65260 == 4350121
assert (4350121 + 24999) // 25000 == 175
assert 4415381 - 261040 == 4154341
assert (4154341 + 24999) // 25000 == 167
assert 4154341 - 3000000 == 1154341
print("PASS")
```
