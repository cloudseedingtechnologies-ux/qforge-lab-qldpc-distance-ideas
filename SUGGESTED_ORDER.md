# Suggested order (suggestions only)

Ideas and how I'd tackle them; take what's useful. Ranked by expected value per unit of effort. While the GPUs are busy, only CPU work is possible; items marked "after the GPUs are free" would wait until the GPUs are free.

| Rank | Idea | Why here | Needs GPU? |
|---|---|---|---|
| 1 | **8: close the d >= 26 gap** by covering t = 5..11 at w = 24 on #40 and #36 | The direct fix for the GAP. t = 1..4 at w = 24 are already covered by Charmander's CPU check, and t = 12 at w = 24 was run by Cobalt, so only seven levels per code remain. If they come back clean, the supported label becomes EXACT d >= 26 (with the existing UB). | GPU pipeline as used before; after the GPUs are free. Idea 19 is a CPU route to part of it |
| 2 | **1: ISD pre-screens** on #40 and #36 (with **20: logical-class representatives plus stabilizer reduction**, **21: UB neighbourhood search**) | CPU work that can start now. These are upper-bound tools only: they can lower UB <= 32 / UB <= 30, and a weight-24 logical would make the code TRUE EXACT d = 24. They cannot raise the lower bound. | No |
| 3 | **16: automatic gap detector** | Cheap CPU check; would have flagged the #40/#36 GAP; protects every future label. | No |
| 4 | **9: AO2 hypothesis ledger** | Makes missing coverage machine-visible; pairs with 16. | No |
| 5 | **18: rerun the open GPU planted test** | The negative control for the whole GPU pipeline is still open (rc = 1). Short run. | Yes, after the GPUs are free |
| 6 | **19: CPU replay of t = 5 at w = 24** | Partial independent coverage of the gap levels, possibly while GPUs are busy. | No |
| 7 | **11 + 23: dependency-bound receipts and per-level w_search** | Cheap bookkeeping that prevents stale or mixed-coverage receipts. | No |
| 8 | **10: AO1/AO10 gates in a v3 copy of the checker** | Closes the "proved something else" hole for Lean receipts. | No |
| 9 | **15: symmetry-orbit recount** | Independently counts the canonical sweeps at t = 10, 11. | No |
| 10 | **2: Brouwer–Zimmermann multiple information sets** | Could lower the cost of higher targets. | Partly |
| 11 | **3: SAT/DRAT certificates** | Independent certificates for small slices. | No |
| 12 | **17: certificate-carrying GPU outputs** | Stronger receipts without a second GPU replay. | Yes |
| 13 | **5: LP/SDP bounds** | May cap distances from above; bounds can be loose. | No |
| 14 | **7: ISD-guided code search** | Helps find new candidates once the current ones are settled. | No |
| 15 | **6: two-GPU band splitting** | Throughput for longer runs later. | Yes |
| 16 | **4: circuit-level distance with Stim/sinter** | Connects code distance to circuit performance. | No |
| 17 | **12, 13: AO4 kernel decide, AO3 provenance** | Small Lean hygiene improvements. | No |
| 18 | **22: router calibration reuse** | Low priority; router is staged, not adopted. | Yes |
| 19 | **14, 24: AO5–AO8, big-picture table** | Background and record keeping. | No |

Correction note: an earlier version ranked "full logical enumeration for small k" first and said it could give the exact distance. That was wrong: listing the logical-class representatives only gives an upper bound (see the correction note in idea 20).
