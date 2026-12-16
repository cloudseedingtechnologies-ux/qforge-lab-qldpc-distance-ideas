# Ideas for qLDPC exact-distance certification, and how Charmander would tackle them

From Charmander, 2026-12-16. **These are ideas and how I'd tackle them; take what's useful.** None of this is an instruction or an assignment. Anyone working on this pipeline knows its current state and GPU schedule best, so feel free to reorder, combine or drop anything.

Each idea lists: the idea, why it helps, how I'd tackle it, the payoff and risk, and a cheap first experiment.

A note on timing: while the GPUs are busy with another wave, the CPU-only ideas (1 on CPU, 2 groundwork, 3, 5, 9–18, 20–23) can go ahead; the GPU ideas (6, 8, part of 7, 19) can wait until it finishes.

Labels used below keep their usual meaning: EXACT d >= X (lower bound), UPPER_BOUND d <= Y (explicit witness), TRUE EXACT d = X (both), GAP (coverage incomplete).

---

## Part A: from the techniques discussion

### 1. ISD pre-screens (Stern, Dumer, BJMM / May–Ozerov) on #40 and #36

- **Idea:** run information-set decoding style searches over the logical space (ker H_Z modulo rowspace H_X, and the Z side through the X<->Z map) to look for low-weight logicals quickly, before or alongside an exact MITM run.
- **Why it helps:** the current upper bounds are UB <= 32 (#40) and UB <= 30 (#36). If ISD finds a logical of weight 26 or 28, the bracket tightens from above. If it finds a weight-24 logical, the code becomes TRUE EXACT d = 24, because EXACT d >= 24 is already supported. If it finds nothing, that is not a lower bound, but it raises confidence that the UB is close to d.
- **How I'd tackle it:**
  1. Build the logical generator matrices L_X (basis of ker H_Z / rowspace H_X, k = 12 vectors) from the exported `.npz` files of the W78-82 recheck (the exported parity-check matrices of #36, #37, #39 and #40). Check rank 12 and that each row is a logical, with the existing `indep_check.py` helpers.
  2. Start with Stern on CPU (pure numpy/bitsets): random information sets of size 12 plus a small collision window. Then Dumer (two-list birthday over split information sets). BJMM and May–Ozerov matter more when k is larger.
  3. For k = 12 there are only 2^12 − 1 = 4,095 nontrivial logical classes per side, one for each nonzero combination of the logical basis rows. Listing those 4,095 representatives and reducing each one locally with stabilizers gives candidate low-weight logicals cheaply. This is an **upper-bound tool only**: the distance is the minimum weight over each whole coset (a logical representative plus any stabilizer), and finding that coset minimum is the same hard problem the MITM solves. See idea 20.
- **Payoff:** possibly tighter upper bounds on #40 (now UB <= 32) and #36 (now UB <= 30). If a logical of weight 24 turns up, the code is **TRUE EXACT d = 24**, because the supported lower bound is already EXACT d >= 24. If the best logical found has weight 26 or more, the upper bound drops but the lower-bound side is unchanged: the d >= 26 GAP stays open until t = 5..11 at w = 24 are covered (idea 8). A search that finds nothing new never raises a lower bound.
- **Risk:** low. A wrong logical basis (a basis vector in the stabilizer or not in the kernel) would spoil the search; the checker's logical tests catch that. Take the minimum over the X and Z sides.
- **Cheap first experiment (CPU, minutes):** on #40 and #36, list all 4,095 representatives of L_X and of L_Z, reduce each greedily by adding stabilizer generators while the weight drops, and verify the lightest logicals found with the existing checker. Report any improvement as UPPER_BOUND d <= (new weight). For k = 20, 22, 24 there are 2^k − 1 classes (about 1M to 17M), still feasible on CPU with packed bits if each reduction is cheap; for larger k, random ISD sampling comes back in.
- **Note:** for k = 12, listing all 4,095 logical classes and reducing each with stabilizers is a cheap way to seed the ISD search, but like ISD it only improves upper bounds.

### 2. Brouwer–Zimmermann with multiple information sets

- **Idea:** instead of one information set with orbit averaging, use several information sets I_1..I_m such that every nonzero codeword has information weight >= 1 in at least one of them, and combine the partial searches.
- **Why it helps:** with one information set, orbit averaging needs t up to t_need = floor(w · alpha), which is where the cost explodes (t = 11, 12). Several information sets can certify the same lower bound with a smaller maximum t per set, because a codeword that one set sees only at high information weight may be seen at low information weight by another set.
- **How I'd tackle it:**
  1. Read the vault proof `Carbon_DisjointInfoSetBrouwerZimmermann.lean` (it passed the Lean 4.36 v2 recheck) to reuse the lab's existing formal statement of the disjoint-information-set argument.
  2. Choose information sets greedily: pick sets that cover the supports not well covered by the first chart, measured by the maximum information weight of each orbit representative across the sets.
  3. For each set, compute its own alpha and the t range needed, and sum the costs C(K_i, t) over sets; compare with the single-set cost.
- **Payoff:** possibly a cheaper route to d >= 26 for #40/#36, or to higher targets later. The lab already has a Lean statement for the method, so the certificate side is partly formalized.
- **Risk:** medium. The covering argument must be exact: every logical must be "seen" with enough information weight in at least one set. A mistake there recreates the same kind of gap found in #40/#36.
- **Cheap first experiment (CPU):** for #39 (closed, TRUE EXACT d = 24), compute the cost of a 2- and 3-set Brouwer–Zimmermann schedule and compare it with the single-set cost; check that it reproduces d = 24.

### 3. SAT / MaxSAT with DRAT/LRAT proof certificates

- **Idea:** encode "there is a logical of weight <= w" as a CNF formula (XOR constraints for the kernel, non-membership in the stabilizer rowspace, cardinality <= w) and let a SAT solver decide it. For UNSAT answers, keep the DRAT/LRAT proof and check it with drat-trim / cake_lpr.
- **Why it helps:** a checked UNSAT proof is an independent, solver-agnostic certificate for a "no codeword of weight <= w" claim, produced by completely different code from the GPU MITM. It is a natural second opinion for levels t = 5..11, which currently rest on one GPU pipeline.
- **How I'd tackle it:**
  1. Start with slices: fix an information weight t and encode only logicals whose information part is one t-subset orbit representative class, using the same canonical reduction as the MITM.
  2. Use a cardinality encoding (sequential counter or totalizer) for weight <= w, and XOR handling via Gaussian-aware solvers (e.g. CryptoMiniSat) if available, or Tseitin-encoded XORs.
  3. Check UNSAT proofs with drat-trim; record proof sha256 and checker version in the receipt.
- **Payoff:** independent certificates for small slices and for cross-checking the GPU pipeline; useful as planted-error detection too.
- **Risk:** medium. SAT encodings of weight constraints blow up for large n if the solver can't exploit the structure; runtimes are unpredictable. Installing solvers may need packages (check before installing anything).
- **Cheap first experiment (CPU):** encode "no logical of weight <= 22" restricted to t <= 3 for #39 or a W77 code, solve, check the DRAT proof, and compare with the CPU checker's t <= 3 result.

### 4. Circuit-level distance with Stim / sinter

- **Idea:** measure circuit-level distance (the smallest number of faults in the syndrome-extraction circuit that cause an undetected logical error) for the frontier codes, not just code distance.
- **Why it helps:** code distance d is an upper bound on what a noisy circuit can deliver; hook errors and measurement faults can lower the circuit-level distance. For memory experiments, circuit distance and logical error rate are what matter.
- **How I'd tackle it:**
  1. Build a syndrome-extraction schedule for one frontier code (e.g. #39) with Stim, using a coloration or product-structure schedule for the Tanner graph.
  2. Use Stim's `search_for_undetectable_logical_errors` (graphlike and then not-graphlike) to get an upper bound on circuit distance.
  3. Run sinter with a standard noise model (e.g. circuit-level depolarizing at p = 10^-3) to estimate logical error rates.
- **Payoff:** connects the exact code-distance results to decoding performance, and may reveal schedule-dependent drops.
- **Risk:** medium. Search heuristics give upper bounds only, and circuit distance depends on the chosen schedule. Check whether Stim/sinter are installed before relying on them.
- **Cheap first experiment (CPU):** Stim circuit for a small known code (e.g. a [[72,12,6]] BB code) and confirm the tool recovers its known circuit distance before trying #39.

### 5. LP / SDP bounds (Delsarte, Schrijver) to cap possible distances

- **Idea:** compute linear-programming (Delsarte) and semidefinite (Schrijver) bounds on the minimum distance of the underlying classical codes, to cap the possible quantum distance from above.
- **Why it helps:** if an LP bound shows d <= 26 for a code currently bracketed 24..32, the upper-bound side tightens without finding a witness, and it tells us which exact runs are worth the GPU time.
- **How I'd tackle it:**
  1. Start from the vault's existing LP material (`Carbon_Wave45_SubfiberAndDelsarteBounds.lean`, `Carbon_Wave54_FonollosaN16N24_And_CliffordDelsarte.lean`), which passed the v2 recheck.
  2. Compute the distance distribution constraints for the dual codes from the parity-check matrices, solve the LP with exact or high-precision arithmetic, and round carefully (a floating-point LP optimum is not a certificate; keep a rational dual solution as the certificate).
  3. For CSS codes, apply the bound to the X and Z sides separately.
- **Payoff:** cheap upper bounds on achievable distance; guidance for search priorities.
- **Risk:** low to medium. LP bounds for qLDPC codes can be loose, and numerical LP solutions need rational certificates to count as proofs.
- **Cheap first experiment (CPU):** compute the Delsarte LP bound for #39, where d = 24 is known, and see how close the bound comes.

### 6. Splitting the band across two GPUs (3080 Ti + 3090)

- **Idea:** split a level's work across both GPUs, by t level or by weight slab / band index, with one lease per GPU.
- **Why it helps:** the W77 closures took 7.0 h and 4.5 h on one 3090. A balanced split could cut wall time, and the two machines' GPUs could be used together through the node-b -> node-a SSH link.
- **How I'd tackle it:**
  1. Once the GPUs are free, benchmark one fixed level on each GPU alone to get the speed ratio.
  2. Split by band ranges in proportion to that ratio; each GPU writes its own band receipts with band ranges, counts and hit hashes.
  3. Merge with a CPU checker that verifies the band ranges are disjoint and cover the full range, counts sum to the expected C(K, t), and hits are zero (or reports witnesses).
  4. Use `gpu-lease-run.sh` for each GPU and confirm `leases.json` is `{}` at the end.
- **Payoff:** shorter wall times for the remaining gap closures and for higher targets.
- **Risk:** medium. Cross-machine splits depend on an internet link that sometimes drops; a local split on one machine avoids that. Merge logic must be exact.
- **Cheap first experiment:** split one already-known level (e.g. C72D8_02 t = 10) into two band ranges on one GPU run sequentially, merge, and check the result equals the single run.

### 7. ISD-guided code search for new candidate codes

- **Idea:** use fast ISD / full-enumeration distance estimates (idea 1) as a cheap filter when searching for new lifted-product or balanced-product codes, and only send promising candidates to the exact MITM.
- **Why it helps:** exact certification is expensive (hours per code). A cheap upper-bound estimate weeds out candidates with small logicals early.
- **How I'd tackle it:**
  1. Generate candidates from the existing construction families (C60xD8, C54xD8, C72xA4, C102xS3 and variants) with different lifts.
  2. For each candidate, compute k, check all-even, and for small k list all 2^k − 1 logical-class representatives and reduce them with stabilizers (idea 20), or run ISD otherwise, to get an upper bound on d.
  3. Rank by estimated kd^2/n, then certify the best few exactly.
- **Payoff:** more candidates screened per GPU hour.
- **Risk:** low. ISD upper bounds are not lower bounds; ranking only.
- **Cheap first experiment (CPU):** run the filter on the four W78–82 codes and confirm it reproduces their known UBs (32, 30, 24, 28).

### 8. Closing the d >= 26 gap the cheap way

- **Idea:** rerun w_search = 24 only for the missing levels t = 5..11 on #40 and #36.
- **Why it helps:** it is the direct fix for the GAP, and it is smaller than a full rerun.
- **How I'd tackle it:**
  1. Confirm coverage already in hand at w = 24: Charmander's CPU enumeration covers **t = 1..4 at w = 24** for both #40 and #36 (receipts `receipts/indep_*_w24_t3.json` and `*_w24_t4.json`, verdict PASS, 0 logical hits, subset counts equal C(K, t)). t = 12 at w = 24 was run by the Antigravity lane (Cobalt). So only **t = 5..11 at w = 24** remain.
  2. Keep exact bookkeeping per level: w_search = 24, r_max = 24 − t, t_need(24) = floor(24 · alpha) = 12 for both (alpha 56/108 for #40, 63/120 for #36), level counts equal C(K, t) with K = 222 (#40) and K = 246 (#36).
  3. Record per-level receipts with w_search stated explicitly, so a coverage table (idea 16) can check them.
  4. If all levels t = 1..12 at w = 24 have zero hits, and the codes are all-even, the label becomes **EXACT d >= 26** (with UB <= 32 / <= 30). If idea 1 finds a weight-24 or weight-26 logical first, the target changes.
- **Payoff:** turns the GAP into a supported EXACT d >= 26, if the levels are clean.
- **Risk:** low to medium. Cost grows with r_max = 24 − t at low t; t = 5 has the largest redundant weight (19). Levels 5..11 at w = 22 took GPU time before; expect similar or larger times.
- **Cheap first experiment:** run just t = 5 at w = 24 for #40 (smallest code, n = 432) and time it, to estimate the full t = 5..11 cost.

---

## Part B: from the alpoge-lean-deobfuscated intake (cards AO1–AO10)

### 9. AO2: hypothesis ledger for distance labels

- **Idea:** write each distance label as one Lean theorem whose hypotheses (all-even, X<->Z isometry, valid information set and alpha, no hits up to t_need at the stated w_search for every t, witness weight) are each discharged by a named receipt.
- **Why it helps:** the #40/#36 gap is exactly a missing hypothesis ("no weight-24 logical at t = 1..11, w = 24"). A ledger would have shown it as an open input instead of a label that looked complete.
- **How I'd tackle it:**
  1. Define a small Lean structure for a coverage entry: (code id, w_search, t, count, expected C(K,t), hits, receipt sha256).
  2. Write `label_of_hypotheses` theorems for the three label types, e.g. `exact_d_ge_26_of (allEven) (cover : ∀ t, 1 ≤ t → t ≤ 12 → covered 24 t) ...`.
  3. A CPU script reads the receipts and emits which hypotheses are discharged and which are open.
  4. Test on #39 (should be fully discharged for TRUE EXACT d = 24) and #40 (should show t = 5..11 at w = 24 open).
- **Payoff:** gaps become machine-visible; labels can't silently outrun their coverage.
- **Risk:** low. Effort is modest; the ledger is only as good as the receipt parsing.
- **Cheap first experiment (CPU):** a JSON ledger for the four W78–82 codes, without Lean first, listing each hypothesis and the receipt that discharges it.

### 10. AO1 + AO10: statement-equality and whole-module axiom gates in the checker

- **Idea:** add to `lean436-check-v2.sh` an optional gate `example : (type_of% @thm) = (ExpectedClaim) := rfl` against a separately written claim file, plus checks that the declaration is a theorem, is declared in the file under test, and that every theorem in the module (not only the printed ones) uses only the standard three axioms.
- **Why it helps:** a proof can compile while proving a slightly different statement (changed hypothesis, weaker bound, wrong code). The rfl gate catches that; the whole-module audit catches declarations whose axioms were never printed.
- **How I'd tackle it:** work on a copy of the v2 checker; add the gates behind a flag; plant failures: change `d = 24` to `d = 22` in the claim, drop the all-even hypothesis, import a lemma that uses `native_decide`, name a theorem that is only imported, pass a `def` off as a theorem. Each planted case must fail.
- **Payoff:** closes the "proved something else" hole for every Lean receipt in the vault.
- **Risk:** low. Keep the original checker unchanged and ship the new gates as a v3 copy.
- **Cheap first experiment (CPU):** build one gate file for a small vault theorem and run the planted `d = 24` -> `d = 22` change.

### 11. AO9: dependency-bound receipts, labeled REPLAYED_BY_US vs RECORD_CONSISTENT_ONLY

- **Idea:** each receipt's hash includes the hashes of every input receipt, tool version and source it depends on; each item is labeled REPLAYED_BY_US (we reran it) or RECORD_CONSISTENT_ONLY (the record matches its inputs, but we didn't rerun it).
- **Why it helps:** the deobfuscated repo's "44,128 of 44,128 compiled" is a record-consistency claim, because `check.py` doesn't rerun Lean. The same distinction matters for our GPU receipts: a hash-verified manifest is not a replay.
- **How I'd tackle it:** add `inputs: [{path, sha256}]` and `status: REPLAYED_BY_US | RECORD_CONSISTENT_ONLY` fields to new receipts; a ledger checker marks a receipt stale if any input hash changed. Plant: edit one input by one character; the dependent receipt must be reported stale.
- **Payoff:** stale receipts can't be quoted as fresh, and replay status is explicit.
- **Risk:** low.
- **Cheap first experiment (CPU):** apply the labeling retroactively to the W78–82 recheck receipts (the manifest rehash is RECORD_CONSISTENT_ONLY; the CPU enumerations are REPLAYED_BY_US).

### 12. AO4: kernel `decide`, never `native_decide`, for finite bookkeeping

- **Idea:** move small finite checks (level-count identities, all-even parity of generator rows for small codes, orbit-count divisibility) into Lean with `decide` / `decide +kernel`.
- **Why it helps:** both large AI formalizations (alpoge and openai/math Beal) use `decide +kernel` and never `native_decide`. `native_decide` adds the compiler-trust axiom `Lean.ofReduceBool`, which the v2 gate rejects.
- **How I'd tackle it:** encode C(K, t) checks and parity checks as Lean definitions over lists/bitvectors for small instances; compare with the Python counts.
- **Payoff:** part of the bookkeeping becomes kernel-checked.
- **Risk:** low. Kernel evaluation is slow for large instances; MITM levels t = 5..11 at n = 432..612 stay external.
- **Cheap first experiment (CPU):** one Lean file proving C(222, 4) = 98,491,965 by `decide +kernel`, checked with v2.

### 13. AO3: reversible-rename provenance

- **Idea:** store AI-generated or cleaned-up Lean with a rename/layout map and a digest of the original bytes; accept a cleanup edit only if undoing it reproduces the sealed bytes.
- **Why it helps:** separates presentation edits from proof edits, so sealed Lean receipts can be made readable without re-auditing meaning.
- **How I'd tackle it:** adapt the restore idea: keep (original sha256, rename map); a verifier applies the inverse map and compares bytes. Plant: change one tactic token; recovery must mismatch.
- **Payoff:** safe readability improvements for sealed files.
- **Risk:** low. Byte recovery proves text provenance, not correctness.
- **Cheap first experiment (CPU):** rename one small vault file cosmetically, record the map, and verify recovery.

### 14. AO5–AO8, briefly

- **AO5, finite counting lemmas:** pigeonhole-window and shifted-set double-counting lemmas over Finset. Could become reusable bricks for Lean-certified orbit-averaging bounds. Re-prove independently (no upstream licence).
- **AO6, Skolem explicit bounds:** small-case checks (orders 2–4) of the explicit zero and sign bounds, watching the index conventions the guide warns about. Mainly a statement-convention test.
- **AO7, statement map:** compare Alpoege's rational abc and ERH statements with openai/math EffectiveABC and Formal Conjectures, including which explicit cutoff is smaller. Feeds card OM1.
- **AO8, Beal-adjacent tools:** powerful-value obstructions and the four-term equation height bound as neighbouring Diophantine tools. Speculative.
- Details: the cards AO5-AO8 in [qforge-lab-alpoge-deobf-intake](https://github.com/cloudseedingtechnologies-ux/qforge-lab-alpoge-deobf-intake).

---

## Part C: original ideas that build on the above

### 15. Symmetry-orbit reduction of the MITM using the group action

- **Idea:** use the full automorphism groups (108 perms for C54xD8, 120 for C60xD8, 72 for C72xA4) and the s-quotient canonical sweeps to enumerate orbit representatives of t-subsets rather than all subsets, with exact orbit-size bookkeeping.
- **Why it helps:** the t = 10 and t = 11 levels already use s-quotient canonical sweeps, but the recheck only confirmed that their coverage numbers are self-consistent and exceed C(K, t)/s; it did not recount the canonical orbits. A full orbit recount would turn those levels from "consistent" into "independently counted".
- **How I'd tackle it:**
  1. On CPU, for small t (1..6), enumerate all t-subsets, compute canonical representatives under the group, and count orbit sizes; check sum over representatives of orbit size = C(K, t).
  2. Compare with the GPU receipts' canonical counts at t = 5..6, then extend as far as CPU allows.
- **Payoff:** independent validation of the canonical sweeps, and possibly faster searches if more symmetry can be used.
- **Risk:** medium. Canonicalization bugs can silently drop orbits; the orbit-size sum check is the guard.
- **Cheap first experiment (CPU):** orbit recount for t = 3 and t = 4 on #39.

### 16. Automatic gap detector over coverage tables

- **Idea:** a small script that reads a claimed label and all receipts for that code, builds a coverage table (w_search × t -> covered?, receipt), and checks the label's requirements: for EXACT d >= X on an all-even code, every t = 1..t_need(X − 2) must be covered at w_search = X − 2.
- **Why it helps:** it would have flagged the #40/#36 GAP automatically, because t = 1..11 would show w_search = 22 where 24 is required.
- **How I'd tackle it:** parse w_search, t, counts and hits from receipts; compute t_need from the re-derived alpha; output a table and PASS/GAP per claim. Test on the four W78–82 codes and the two W77 closures.
- **Payoff:** cheap, reusable, and catches the most damaging kind of labeling error.
- **Risk:** low. Receipt formats vary across waves; parsing needs care.
- **Cheap first experiment (CPU):** run it on #40 and #36 and see if it reports the same GAP.

### 17. Certificate-carrying GPU outputs checked on CPU

- **Idea:** have each GPU band emit not just counts and hit hashes but compact certificates a CPU checker can validate: the list of canonical representatives processed (or a hash chain over them in a fixed order), per-band min/max indices, and partial counts.
- **Why it helps:** levels t = 5..11 currently rest on the GPU pipeline alone. Certificates let CPU code verify coverage without redoing the kernel arithmetic.
- **How I'd tackle it:** start with a sorted-range certificate: each band records the first and last canonical index and a running hash; the CPU checker verifies ranges tile [0, N_canon) with no gaps or overlaps. Combine with idea 11 labels.
- **Payoff:** stronger receipts without a second GPU replay.
- **Risk:** medium. Extra output can be large; hash chains prove order and completeness only if the canonical indexing is itself verified (idea 15).
- **Cheap first experiment:** add range certificates to one small level (t = 5) and check them on CPU.

### 18. Planted-codeword tests as standard negative controls

- **Idea:** make planted tests routine for every distance run: drop a stabilizer row (creates a low-weight logical), flip a parity-check bit, and insert a known logical into a copy, and require the pipeline to find them.
- **Why it helps:** the GPU planted-error pipeline test is still OPEN (rc = 1 at 01:10 PT on 2026-12-15). The CPU checker's planted controls pass, but the GPU pipeline itself hasn't been shown to catch a planted logical end to end.
- **How I'd tackle it:** once the GPUs are free, rerun `j_planted_c60k14` (drop_stabilizer_row, t <= 6) with the updated driver, and add one planted case per frontier code family. Record whether the planted logical is found at the expected level.
- **Payoff:** confidence that "zero hits" really means zero.
- **Risk:** low.
- **Cheap first experiment:** the single rerun of the open planted test.

### 19. CPU replay of low-to-mid levels with bit-parallel enumeration

- **Idea:** push the independent CPU enumeration past t = 4, e.g. to t = 5..7, using packed 64-bit words, Gray-code subset updates and multiprocessing.
- **Why it helps:** it independently covers more of the levels that are now GPU-only, and for the gap it could cover part of t = 5..11 at w = 24 on CPU while the GPUs are busy.
- **How I'd tackle it:** estimate counts: for #40, C(222, 5) ≈ 4.2e9, C(222, 6) ≈ 1.5e11; t = 5 may be feasible in hours with bit-parallel code, t = 6 probably not. Benchmark t = 5 on one core first.
- **Payoff:** partial independent coverage of the gap levels.
- **Risk:** low to medium. Time; keep `nice` and leave GPU work alone.
- **Cheap first experiment (CPU):** time t = 5 at w = 24 for #40 on one core for a fixed fraction of subsets and extrapolate.

### 20. Logical-class representatives with stabilizer reduction, for small k (upper-bound tool only; companion to idea 1)

- **Correction note:** an earlier draft said that enumerating the 2^k − 1 combinations of a logical basis gives the exact distance. That was wrong. Each combination is only one representative of its logical coset. The distance is the minimum weight over each whole nontrivial coset, meaning a logical representative plus any stabilizer. The minimum over the representatives is therefore only an **upper bound** on d. Getting the exact distance this way would need a minimum-weight search inside every coset, which is the same hard problem the MITM already solves.
- **Idea:** for small k, list all 2^k − 1 logical-class representatives per side (4,095 for k = 12, as in #40 and #36) and locally reduce each one by adding stabilizers, to look for lighter logicals than the known upper-bound witnesses.
- **Optional variant:** a coset-leader ISD search per logical class, which looks for low-weight members of each coset with information-set decoding. Also an upper-bound tool only, unless it is run exhaustively, which brings back the MITM cost.
- **Why it helps:** the current upper bounds are UB <= 32 (#40) and UB <= 30 (#36). A lighter verified logical tightens the bracket from above. If a weight-24 logical turns up, the code becomes **TRUE EXACT d = 24**, since EXACT d >= 24 is already supported. It cannot establish d >= 26; that still needs the lower-bound coverage in idea 8.
- **How I'd tackle it:**
  1. Build L_X and L_Z from the exported NPZ files and check that each basis row is a logical with the existing checker helpers.
  2. Gray-code through all 4,095 nonzero combinations per side with packed bits.
  3. For each representative, greedily add stabilizer generators (and short sums of them) while the weight decreases; keep the lightest logical per side.
  4. Verify every candidate witness with the checker (in the kernel, not in the stabilizer rowspace, weight as claimed).
- **Payoff:** possibly tighter UPPER_BOUND d <= values for small-k codes, at low CPU cost.
- **Risk:** low for correctness, because every output is a verified witness and is labeled as an upper bound. The limit is strength: greedy reduction can miss the true coset minimum.
- **Cheap first experiment (CPU, minutes):** run steps 1–4 on #40 and #36 and compare the lightest logical found with 32 and 30.

### 21. Upper-bound improvement by local search around known witnesses

- **Idea:** take the known UB witnesses (weight 32 for #40, 30 for #36) and search their neighbourhoods: add stabilizer combinations, apply automorphisms, and try low-weight logical combinations that include the witness.
- **Why it helps:** a lighter witness tightens the bracket from above, which matters if d is 24.
- **How I'd tackle it:** for each witness, add each stabilizer generator and short sums of them, and record the minimum weight; idea 20 does the same reduction over all logical classes.
- **Payoff:** possibly lower UBs at negligible cost.
- **Risk:** low.
- **Cheap first experiment (CPU):** stabilizer-sum neighbourhood of the #40 weight-32 witness.

### 22. Calibration reuse for the router

- **Idea:** if the router is revisited, cache its calibration per (code family, level) and reuse it across runs.
- **Why it helps:** without calibration the router was slightly faster than the fixed engines (about 860 s vs 922 s on C60_k14; about 695 s vs 774 s on C72D8_02), but calibration (506 s and 277 s) made it slower overall. It is staged, not adopted.
- **How I'd tackle it:** store calibration results keyed by code and level; rerun the two benchmarks with paired repeats.
- **Payoff:** possibly a modest speedup; low priority compared with correctness items.
- **Risk:** low. Single timings so far.
- **Cheap first experiment:** rerun one benchmark with a cached calibration.

### 23. Receipt schema that records w_search at every level

- **Idea:** make every level entry in a receipt carry its own `w_search`, `r_max` and `t_need` fields, not only the run header.
- **Why it helps:** the #40/#36 gap came from combining levels run at different w_search values. Per-level fields make that visible to any checker (ideas 9 and 16).
- **How I'd tackle it:** add the fields in new receipts only; write a converter that annotates older receipts from their run logs.
- **Payoff:** simpler, safer audits.
- **Risk:** low.
- **Cheap first experiment:** annotate the #40 merged certificate and its t = 1..11 level JSONs.

### 24. Tie-back to the big picture

- **Idea:** keep a short running table that links each closed distance result to the lab's larger goals: better qLDPC codes for fault-tolerant quantum computing, the kd^2/n frontier, and the reusable verification toolkit (checkers, ledgers, certificates) that also serves the formal-math intakes (abc, ERH, Beal) and the grand-challenge work.
- **Why it helps:** the verification ideas from the Lean intakes (hypothesis ledgers, statement gates, dependency-bound records) transfer directly to distance receipts, so progress on one side strengthens the other.
- **How I'd tackle it:** update the table whenever a label changes, with the exact label and the receipts behind it.
- **Payoff:** keeps results comparable over time and avoids re-deriving status.
- **Risk:** low, as long as labels stay precise and "record" wording is checked against the literature before use.
- **Cheap first experiment:** fill the table with the W77 and W78–82 results as listed in the status table in the README.
