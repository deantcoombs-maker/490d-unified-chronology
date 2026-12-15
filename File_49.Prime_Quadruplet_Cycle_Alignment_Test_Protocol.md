File: File_49

Title: Prime-Quadruplet Cycle-Alignment Axiom and Test Protocol — Repository Summary and External-Source Pointer

Status: Final

Edition: 15 December 2026 · Review 28a

Primary domain: Methodological; Statistical; Prime

Traditions: MT; SP; LXX

Canonical source: Markdown

Revision basis: Repository_Change_Archive · File_49

# File_49 — Prime-Quadruplet Cycle-Alignment Axiom and Test Protocol (Repository Summary and External-Source Pointer)

## File map

File_49 §§1–3 specifies a repeatable cycle test and reports the separate scaling experiment described in the external article.

For the MT and SP lanes in §1.2, 1876 BC becomes 1870 before the admission test. A 30-unit shift in §1.1 moves the rails. Neither step is the Base-90 projection of File_50a. Nisan is the default unless the passage names another setting.

> **Noah and Shem · Three-Gear reading key** · File_11 §§1.1–1.6  
> **Order.** G1 Japheth, G2 Shem, G3 Ham. Count 0, +2, +4 years from G1 or −2, 0, +2 from G2. A larger BC numeral is earlier.  
> **Regular MT.** With 430 years in Egypt, Terah +60 OFF and second Cainan OFF, the G1/G2/G3 Flood starts are 2456/2458/2460 BC. Arphaxad stays at 2456 BC. Use the Regular Gears for Noah and Shem alone. Moving to a matched Flood row differs from changing Shem’s reference at a held Flood.  
> **Shem’s 100.** Hold G2 Noah at 3058 and the G2 Flood at 2458 BC. Shem’s G2 birth reference (2558 BC) gives age 100 at the Flood and 102 at Arphaxad’s birth. His G1 elected station (2556 BC) gives 98 and 100 respectively. One man, two reckonings. From Noah to Arphaxad, 500 + 102 = 502 + 100 = 602.  
> **Regular SP, native G2.** At the Flood opening (2893 BC) Noah is 600 reckoned from 3493 BC, or in his 600th year (599+) reckoned from 3492 BC. Count the distinction once per path. Only Noah and Shem have the one-year companion. The Flood closes in 2892 BC (File_18 §3.1).  
> **Cumulative.** Carry the chosen position once through linked lifetimes, back to Adam and forward to Moses. Aaron’s 123 and Moses’ 120 supply the middle three in 2 + 3 + 2 = 7 years. Use 2 + 3.5 + 2 = 7.5 only for the explicit phase comparison. Never add two years per patriarch.  
> **Scale.** In the MT, ±2 years at 360 days per year give ±720 **days**. Under the day-for-year comparison, the Sumerian King List (SKL) positions are −720, 0, +720 **years** about the primary. Each ruler’s local ±2 is separate. Keep any optional +30 distinct. The biblical three years do not transfer to the SKL. Choose the source positions before rounding (Files 78–79).

In Regular chronology the author considers backward propagation likely intended. Use it only in a named side comparison such as Kenan and second Cainan (File_11 §4). The ordinary Year 6 openings at 4116 BC and 3901 BC already occupy the proposed earlier positions.

## 0. File-function

This file is the repository-side summary of File_49 and a pointer to its full raw form. The full File_49 — axioms, prime tables, prime-quadruplet start lists (Pn), chronology-derived target lists, the 10x scaling-experiment report, and the companion polarity-comparison Python script — is held externally as the source of record (§5), not carried in the repository, by author decision.

The external article supplies the data and full protocol. The files in §4 govern the shared prime calculations. The audit below distinguishes the results reproduced from the October 9 lists from those that still depend on the article’s report.

### 0.1 Claim-status control

Style Guide §2B labels as used here:

| Label | Function here |
|---|---|
| Methodological datum | The locks, rails, gates, and null model defining the protocol — specification, not chronology. |
| Statistical result | Z-scores and family rankings reported by the external article — reported outputs of a defined test, not proof. |
| Structural inference | The article's two-regime ("two-octave") and handoff reading. |
| Theological note | The article's punishment-number and order/complement readings — meaning-context, not arithmetic burden. |
| Audit note | Items routed to the raw article or a controlling file for verification. |

Primary-burden rule: prime-aligned anchoring is a provisional organizing heuristic (per the protocol's §0.1), not an established chronological anchor. No statistical result, structural inference, or theological note in File_49 carries a chronological claim on its own.

## 1. Summary of the raw protocol

File_49 fixes the test conditions — rails, targets, cycles, polarity, null model — so prime-quadruplet cycle-alignment runs do not drift. The reusable core is the locks below.

### 1.1 Protocol axioms (locks)

| Lock | Content |
|---|---|
| A1 Calendar | Civil BC/AD, no year 0; `BC + AD − 1 = Total` across the boundary; any astronomical year-0 use is a separate named experiment family. |
| A2 Rail base | From each quadruplet-start prime `Q`: `B = Q − 11`, `M = B + 30`. Any other base (e.g. `Q − 5`) is a new family and must be renamed. |
| A3 Step lattice | Null shifts act on one discrete lattice: `STEP = 30`; shifts only `r ↦ r + k·30`. |
| A4 Null distribution | Uniform shift over the fundamental period: `k` uniform on `[0, K)`, `s = k·STEP`; `K = LCM` of the per-cycle shift periods. |
| A5 Cycle lock | Baseline claims use `C_BASE = [2300, 2520, 3430]` only; any other cycle-set is non-baseline and must be renamed and reported separately. |


For each cycle divide its length by its greatest common divisor with 30. The periods in shift steps are 230, 84 and 343. Their least common multiple gives K = 473340. The last shift tested is 473339 × 30 before the pattern repeats.

### 1.2 Rails, targets, and the decadal admission gate

Rails are generated per `Q` from the A2 base in fixed configurations (`no_mod30`, `pos_mod30`, `neg_mod30`, `both_mod30`, and cross variants). The prime table is admissible only on declared columns; `Minus Interim` is excluded as noise.

Targets are integer lists from chronology tables for six constructions (MT, SP, LXX × regular and cumulative), governed by the Naturalization-First Decadal Admission Gate:

- P2 lanes (MT/SP): naturalize first, `Y_nat = Y − 6`, before any admission.
- P1 lane (LXX): no naturalization, `Y_nat = Y`.
- Admission is a gate, not rounding: regular placements admit a decade only within `[Y_nat − 2, Y_nat + 2]`; cumulative placements are a 7-year band expanded by ±2 to an 11-year window, admitting every decade inside.

Forced anchors always unioned in: 1446 BC (Exodus), 1406 BC (Conquest), 1870 (decadal representative for the 1876 BC entry into Egypt), Enoch's Ascension. LXX(P1) uses split polarity (Adam→Terah negative; Abraham→Moses and later positive); other lanes are positive-polarity unless defined otherwise.

### 1.3 Scoring and significance

Observed score = hit count: for cycles `C`, rails `R`, targets `T`, the triples where `(t − r) ≡ 0 (mod c)`. Significance is a Monte-Carlo Z under the A4 shift-null, optionally cross-checked by an analytical mean/variance from the same residue structure. A run is a new (renamed) experiment family if the step lattice, rail base, rail generators, null shift domain, target-derivation rules, or cycle list change.

## 2. The 10x scaling experiment (reported in the same article)

The February 2026 draft on the source page asks whether alignment persists when the cycle lengths are multiplied by ten. The table summarizes the article. The [audit notes](#audit-notes) give the separate checks at P29 and P30.

In the reported Ezekiel example, 39000 is ten times 3900 and one hundred times 390. Retain the experiment title separately from the multiplier on the underlying 390.

| Reported finding | Article's stated result |
|---|---|
| Dominant 10x signal | The single 39000 cycle (both_mod30) gives Z ≈ +4.84 at P29 in the replication. The article reports Z above +3.5 through P50, with +3.53 at P50. The supplied lists end at P30. |
| Scale "throne swap" | TRIO strongest at 1x and weakening at 10x; Ezekiel weak at 1x and strongest at 10x — opposite responses to scale. |
| P16 handoff | P6–P16 read as a TRIO regime, P16–P30 as an Ezekiel regime, meeting near P16. |
| Polarity reversal | `neg_mod30` dominant at 1x; `pos_mod30` dominant at 10x. |
| Target-list robustness | Family ranking stable across three MT-derived target lists (65, 72, 76 entries). |

The article frames the Ezekiel result as independent of the TRIO reference frame, with a two-octave structural reading and a theological reading (390 and 430; the `390 = 3 × 130` order/complement motif) — structural inference and theological note under §0.1.

## 3. Epistemic status and permitted claims

Restated from the protocol's own §0.1. File_49 is not proof of any causal or historical relationship between prime-quadruplet structure and biblical chronology. The bounded claim: under the locked axioms, multiple independent target constructions have repeatedly produced nontrivial positive Z-scores on the baseline cycle-set, suggesting the alignment may exceed naive intuition.

- Provisional anchor policy: prime-aligned anchoring may serve as a tentative organizing heuristic until contradicted by stronger counter-evidence or by failures under the same locked protocol.
- Non-finality: absence of detected faults establishes only that the protocol has not yet produced a contradiction in the tested space — not truth.
- What counts as contradiction: sustained null-like or negative results under the same axioms across comparable target families, or a protocol flaw that inflates significance (leakage, improper null, phase bias, target-selection bias).

The article's §12 caveats hold by reference: interpretive scaling/grouping choices; the 10x multiplier is one of several; target-set uncertainty; randomized-target, alternative-scaling, and replication tests would strengthen the conclusions.

## 4. Cross-file relationships and dependency boundaries

- File_32 controls the prime-architecture states this protocol depends on: the prime-quadruplet scaffold, the `B`/`M`/`−B`/`−M` rail system, positive/negative polarity date outputs, Mod-30 / Mod-210 corridor logic, and the Formation Wobble. The File_49 rails are the File_32-controlled coordinate system, not a new operator.
- File_48 is the sibling cumulative-prime-harmonic file and nearest statistical control; its candor cluster (reproduce-or-remove; floors as floors; one null per section; no proof-promotion) governs how File_49's Z-scores are reported. Route statistical-verification questions there and to the raw article.
- File_50-series continues the prime branch (mod-30, polarity, bilateral-symmetry).
- File_51a controls the Rounded Scaffold (mod-5); adjacent but distinct — do not collapse the prime work into it.

Dependency note: target dates are MT/SP/LXX chronology outputs controlled in the chronology files; File_49 consumes them. The decadal admission gate and naturalization shifts are File_49-local conventions and must be cited as such if reused.

## 5. Pointer to the full raw article

Full raw File_49 — axioms, prime tables, Pn lists, target lists, the 10x experiment report, and the companion script — is held at:

https://490d.com/file_49-prime-quadruplet-cycle-alignment-axiom-and-test-protocol-ai-reference/

This article is the source of record for details omitted here.

## Audit notes

- The independent check uses the supplied P3–P30 lists and the stated target weights. Other family rankings and the P31–P50 extension remain attributed to the article.
- Narrative vs script discrepancy (raw article): the report prose and its companion script do not fully agree on some run parameters and labels (e.g. the Monte-Carlo sample count; whether "TRIO" denotes the 1x baseline `[2300, 2520, 3430]` or the script's 10x cycle pair). Recorded as an audit note; it belongs to the external source and to any future revision of the script.

### What the recovered lists establish

**P29 with the single 39000 cycle.** The article’s P29 list contains 79 values. Against 76 weighted targets, the unshifted score is 18 hits. Averaging the standardized scores of twenty simulations of 20000 draws each gives **+4.83994**, reproducing the printed **+4.84**. Checking every one of the 1300 distinct shifts gives **+4.85344**. The two methods agree closely. The match does not identify the original run.

P29 has the highest score among the supplied tiers P3 through P30. Only 28 of its 79 inputs are prime-quadruplet starts. The P21 list also omits seven members of P20. Use the article’s particular lists when interpreting its scores. **P31 through P50 remain reported results**, including the article’s +3.53 at P50. The available lists stop at P30.

**P30 with the paired 39000 and 43000 cycles.** The article’s §7.2 appears to exchange the results for the smallest and largest target lists. The check below keeps the weights attached to their respective lists.

| Weighted target entries | Simulated Z | Z over all 55900 shifts | Article §7.2 |
|---:|---:|---:|---:|
| 65 | +4.73 | +4.73 | +4.68 |
| 72 | +5.00 | +5.00 | +5.00 |
| 76 | +4.68 | +4.68 | +4.73 |

This comparison concerns the October 9 article and the labels on its P30 table. The separate single-cycle result at P29 stands.

The external article in §5 remains the source of record. The calculations in the audit apply only to the lists and cycles named there.

## Scope of the argument

The baseline periods give 473340 shifts. The separate single-cycle test at 39000 repeats in 1300 shifts. The recovered inputs reproduce the reported P29 peak to two decimals. The calculation is conditional on the supplied list, which includes values other than prime quadruplet starts. The extension through P50 remains a report.
