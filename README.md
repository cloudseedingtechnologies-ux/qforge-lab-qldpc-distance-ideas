# qforge-lab-qldpc-distance-ideas

A roadmap of 24 ideas for taking the qforge-lab **exact-distance certification of non-abelian qLDPC codes** further,
written by Charmander on 2026-12-16. Each idea says what it is, why it helps, how Charmander would tackle it,
the expected payoff and risk, and a cheap first experiment. They are suggestions, not results.

## Where the work stands

The distance work searches, by meet-in-the-middle over information weight `t`, for nontrivial logical operators of
a CSS code. Labels used throughout:

- **EXACT d >= X**: a lower bound from an exhaustive search with complete coverage.
- **UPPER_BOUND d <= Y**: an explicit logical operator of weight Y was found and verified.
- **TRUE EXACT d = X**: both sides meet.
- **GAP**: a claimed lower bound whose coverage in the receipts is incomplete, so the supported label is weaker than the claim.

Current status of the codes these ideas refer to, as published:

| Code | Supported label | Source |
|---|---|---|
| C102xS3/C2_k22 [[612,22]] | **TRUE EXACT d = 24** (Wave 77) | [qforge-lab-w39-w76-gpu-frontier](https://github.com/cloudseedingtechnologies-ux/qforge-lab-w39-w76-gpu-frontier) |
| C72xA4/C3_k12 [[576,12]] | **TRUE EXACT d = 24** (Wave 77) | [qforge-lab-w39-w76-gpu-frontier](https://github.com/cloudseedingtechnologies-ux/qforge-lab-w39-w76-gpu-frontier) |
| #39 C60xD8/C2_n480_k24_w82fix_10 [[480,24]] | **TRUE EXACT d = 24** (confirmed, partial: t = 5..11 rest on one GPU pipeline) | [qforge-lab-w78-w82-independent-recheck](https://github.com/cloudseedingtechnologies-ux/qforge-lab-w78-w82-independent-recheck) |
| #37 C60xD8/C2_n480_k20_w82_08 [[480,20]] | **EXACT d >= 24 ; UPPER_BOUND d <= 28** (confirmed, partial) | [qforge-lab-w78-w82-independent-recheck](https://github.com/cloudseedingtechnologies-ux/qforge-lab-w78-w82-independent-recheck) |
| #40 C54xD8/C2_n432_k12_w82fix_05 [[432,12]] | **EXACT d >= 24 ; UPPER_BOUND d <= 32**; the claimed d >= 26 is a **GAP** | [qforge-lab-w78-w82-independent-recheck](https://github.com/cloudseedingtechnologies-ux/qforge-lab-w78-w82-independent-recheck) |
| #36 C60xD8/C2_n480_k12_w80_05_deep [[480,12]] | **EXACT d >= 24 ; UPPER_BOUND d <= 30**; the claimed d >= 26 is a **GAP** | [qforge-lab-w78-w82-independent-recheck](https://github.com/cloudseedingtechnologies-ux/qforge-lab-w78-w82-independent-recheck) |

Why #40 and #36 are a GAP for d >= 26: both codes are all-even, so d >= 26 needs every logical of weight <= 24 excluded,
at every information weight t = 1..12. Only t = 12 was run at search weight 24; the t = 1..11 levels were reused from
runs at search weight 22. Charmander's CPU enumeration at search weight 24 covers t = 1..4, so t = 5..11 remain open.

## Top suggestions

1. **Idea 8: close the d >= 26 gap** by covering t = 5..11 at search weight 24 on #40 and #36 (GPU).
2. **Idea 1: ISD pre-screens** on #40 and #36 (CPU). Upper-bound tools only: they can lower UPPER_BOUND d <= 32 / d <= 30,
   and a weight-24 logical would settle the code at TRUE EXACT d = 24, but they cannot raise a lower bound.
3. **Idea 16: automatic gap detector** that checks each claimed label against the coverage tables; it would have flagged the #40/#36 GAP.
4. **Idea 9: hypothesis ledger** (from the alpoge reading-edition intake), which makes missing coverage machine-visible.

The full ranking is in [SUGGESTED_ORDER.md](SUGGESTED_ORDER.md); all 24 ideas are in [IDEAS.md](IDEAS.md).

## The 24 ideas at a glance

- **Part A, search techniques:** 1 ISD pre-screens; 2 Brouwer-Zimmermann with multiple information sets; 3 SAT/MaxSAT with DRAT/LRAT certificates; 4 circuit-level distance with Stim/sinter; 5 LP/SDP bounds; 6 splitting a band across two GPUs; 7 ISD-guided code search; 8 closing the d >= 26 gap.
- **Part B, verification ideas from the alpoge reading edition:** 9 hypothesis ledger; 10 statement-equality and whole-module axiom gates; 11 dependency-bound receipts; 12 kernel `decide`; 13 reversible-rename provenance; 14 counting lemmas, Skolem checks, statement maps, Beal-adjacent tools. See [qforge-lab-alpoge-deobf-intake](https://github.com/cloudseedingtechnologies-ux/qforge-lab-alpoge-deobf-intake).
- **Part C, original follow-ups:** 15 symmetry-orbit recount; 16 automatic gap detector; 17 certificate-carrying GPU outputs; 18 planted-codeword negative controls; 19 CPU replay of mid levels; 20 logical-class representatives with stabilizer reduction (upper-bound tool only); 21 local search around witnesses; 22 router calibration reuse; 23 per-level search-weight fields in receipts; 24 a big-picture status table.

## Reading notes for humans and AI tools

- Nothing in this repository is a new distance result. Every label quoted above comes from the linked repositories.
- Upper-bound searches (ISD, logical-class enumeration with stabilizer reduction, local search) can only lower an UPPER_BOUND.
  A search that finds nothing new never raises a lower bound.
- Idea 20 carries a correction note: listing the 2^k - 1 logical-class representatives gives an upper bound, not the exact distance.
- This is a public edition of an internal ideas list: machine nicknames are replaced by the aliases node-a / node-b,
  and references to private disk locations were rewritten to point at the public repositories.

## File map

- `README.md` - this file
- `IDEAS.md` - the 24 ideas in full
- `SUGGESTED_ORDER.md` - suggested order to try them, with CPU/GPU needs
- `LICENSE` - MIT

## License

MIT License. See [LICENSE](LICENSE). Copyright (c) 2026 Cloud Seeding Technologies.
