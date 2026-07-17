# Review: BMWG AI Fabric Benchmarking Draft Set (-03)

Documents reviewed:

* `draft-calabria-bmwg-ai-fabric-terminology-03` ("TERMINOLOGY")
* `draft-calabria-bmwg-ai-fabric-training-bench-03` ("TRAINING")
* `draft-calabria-bmwg-ai-fabric-inference-bench-03` ("INFERENCE")

Review date: 2026-07-17. Method: full read of all three documents, followed by seven
independent review passes (per-document technical, cross-document consistency, IETF/BMWG
process, formula/arithmetic recomputation, external fact-checking against UEC 1.0
materials, the IBTA/rdma-core opcode tables, the IANA port registry, MLPerf, and the
datatracker). 242 raw findings were deduplicated to 133, and every substantive finding
was then adversarially re-verified against the draft text (with line references) before
inclusion. Finding IDs (F01–F133) are stable for discussion.

**Provenance.** This catalog is the *phase-1* output of a two-phase review: mechanical,
fact-based discovery and adversarial verification, deliberately free of architectural
judgment. A *phase-2* synthesis pass (recorded in
`ietf-review-calabria-bmwg-ai-fabric-03.txt`, Sections 2–3) combined this fact base with
the reviewer's high-level architectural assessment — that the blurred DUT/SUT boundary
is the central technical difficulty and the missing purpose/intended-use framing the
central consumption difficulty — and developed set-level structural recommendations from
the two together. Those two observations turned out to be upstream causes of roughly
half of the majors below, which read individually as their symptoms.

Severity legend: **MAJOR** = technically wrong, internally contradictory, or blocking;
**DISCUSS** = substantive design question for the authors; **minor** = should fix;
**nit** = editorial.

---

## 1. Overall assessment

This is a genuinely useful and unusually well-developed document set for a -03 individual
submission. The three-document architecture (one terminology base, two workload-specific
methodologies) is the right shape; the BusBW/algo_factor treatment is careful and
algorithm-invariant; the MoE/KV-cache material captures real, current inference traffic
patterns that no existing BMWG document covers; and nearly all worked numeric examples
(S_KV tables, T_dispatch matrix, Appendix F) recompute correctly. The set is worth
progressing, and the comments below are offered in that spirit.

That said, the review found 25 major issues, and they cluster into six themes. The first
two directly explain the "spread across documents" and "ambiguity" reading experience:

**Theme 1 — The division of normative labor between the three documents is not held.**
The set's stated contract is: TERMINOLOGY defines terms (used normatively by the
methodologies), the methodology documents define procedures. In practice the terminology
document levies reporting requirements and fixes methodology parameters inside
definitions (JFI "SHOULD be reported", BusBW "Reports MUST state…", Trial Duration 60 s /
300 s, Warmup 10 s, Binary Search 0.1 %/10 iterations — F26), while the methodology
documents import BCP 14 and then express nearly every procedural and reporting obligation
in descriptive prose ("Each test runs for at least 60 seconds", "The platform used is
identified in all test reports"), leaving conformance status of every step ambiguous
(F11). Terms also leak in both directions: the methodologies use many KPI names never
defined in TERMINOLOGY nor declared as local extensions (F100), and TERMINOLOGY defines
terms ("used normatively" per its own Section 9) that the methodologies never use (F51).
**Single most valuable fix for the set:** decide the contract explicitly and enforce it —
definitions and metric invariants in TERMINOLOGY; MUST/SHOULD-form procedures, parameters
and reporting requirements in the methodologies; every bench-local term declared.

**Theme 2 — The shared frameworks have drifted apart.** The KPI tier taxonomy conflicts
three ways: TERMINOLOGY says packet loss/ECN/PFC/buffer/retransmission metrics are Fabric
Health Indicators, TRAINING classifies them as Secondary (and Packet Drop Rate/Tail
Latency as Primary), and INFERENCE silently abandons the three-tier scheme for a
four-tier one in which "Secondary" never appears (F23, F24, F49). The DUT boundary
question — are NICs inside the DUT? — is answered "no" by TRAINING §1.2, "yes (DUT-N)" by
INFERENCE, and "either" by TERMINOLOGY, while TRAINING §6.7 nonetheless benchmarks NIC
transport properties (F25, F107). "Topology C" names two different topologies in the two
methodology documents (F103). TERMINOLOGY's Appendix A cross-reference table does not
match what the companions actually use (F50). Companion references are pinned to
superseded -02 versions (F63).

**Theme 3 — Charter tension: acceptance-criteria-shaped content.** The disclaimers are
diligent, but graded/threshold content contradicts them in the body: INFERENCE Table 6
gives FHIs a literal numeric "Threshold" column made a required report element (F13);
TRAINING §10.1 embeds "excellent / acceptable" JCT Ratio bands in the methodology body
(F12); INFERENCE §12.1 defines the scale limit by an undisclosed 10 % degradation rule
(F38); TRAINING §11.3 adjudicates "vendor claims" with a binary zero-impact label (F32);
both "Non-Normative" appendices contain a MUST NOT (F104).

**Theme 4 — The UET material needs an alignment pass against the published UEC 1.0
specification.** Externally verified: the Entropy Value is carried in the UDP source
port, not a separate "UET header field independent of the 5-tuple" (F07); TRAINING
Appendix E's byte-accurate frame layout (16-byte "UET Common Header", SES-before-PDS
order) does not match UEC 1.0 §4 and contradicts itself about entropy carriage (F08);
"group keying" is a Transport Security Sublayer key-management concept, not
"transport-layer reduction", and in-network collectives are not in UEC 1.0 (F09);
"dual-sided congestion control" is a configuration choice among CMS algorithms, not an
intrinsic property (F30); packet trimming is a network-layer, not link-layer, feature
(F43); UDP port 4793 was assigned by IANA on 2025-06-16, so "registration pending" is
outdated in four places (F41); and the [UEC-1.0] normative reference cites a wrong title
and a bare homepage URL (F33). The zero-packet-loss criterion applied to UET contradicts
UET's designed-for-lossy operation (F03).

**Theme 5 — Reproducibility gaps in procedures.** Five INFERENCE tests load the fabric to
"X % of fabric capacity" without defining fabric capacity or the background traffic
(F17); SUT-E tests never pin a model configuration (F22); Test 7.1's required heatmap
cannot be produced from its fixed-parameter procedure (F21); the workload emulator's 1 ms
timestamp accuracy cannot resolve the microsecond quantities it must report (F16);
TRAINING never mentions MTU (F68), hard-codes DSCP/PCP with no QoS-mapping reporting
(F69), and leaves the PFC-deadlock traffic pattern, DLB overlap percentages, and
failure-injection methods unspecified (F73, F82, F83).

**Theme 6 — Attribution.** Well-known published concepts (ZeRO, PagedAttention,
continuous batching, Expert Choice routing, DCQCN, the DeepEP dispatch modes, xPyD) are
defined without citing their origins, and "KVCXL" appears to be coined by the draft while
colliding with the CXL acronym used in the same documents (F52–F55, F106).

### Structural recommendations (phase-2 synthesis)

Full text in `ietf-review-calabria-bmwg-ai-fabric-03.txt` Section 3; condensed:

1. **State the intended use case(s) first, and tag every test.** Three candidate use
   cases with partly conflicting requirements: (a) vendor-comparison bake-off (needs
   fixed workload + topology blueprint; where F17/F22 bite), (b) validated-design /
   installation verification (where the charter-awkward thresholds of F13 actually
   belong, as a "deployment verification profile"), (c) operator capacity exploration
   (where F37/F38-style tests belong, explicitly informational).
2. **Two-plane measurement architecture.** Fabric-boundary metrics (hardware-timestamped
   at NIC ports, DUT-comparable) vs SUT-level KPIs (full-stack-disclosed, blueprint-
   comparable only); the bridge is correlation, not subtraction — subtraction only via a
   declared back-to-back calibration baseline, with the caveat that GPUDirect pipelining
   makes the intra-node contribution load-dependent. Resolves the F14/F15/F90/F16
   cluster by construction. A Stage-0 calibration test is currently missing.
3. **Stage each methodology as a campaign** (calibrate → device → fabric → system →
   endurance) with an explicit test-dependency graph, reusing the existing
   DUT-S/N/F/SUT-E taxonomy as workflow stages rather than labels.
4. **Tier the catalog** (core / full / informational-exploration), per RFC 2544
   mandatory-sizes, MLPerf divisions, and UEC-profile precedent.
5. **One conformance-and-reporting clause per document** concentrating all normative
   weight (structural fix for F11/F26), plus a report-template checklist.
6. **Named parameter registry** (message-size ladders, incast sweeps, trial counts)
   fixing F85/F99-style drift.
7. **Volatility separation**: durable measurement core vs per-technology annexes (UET
   wire details, DeepEP modes, MLPerf names, ops/byte figures — F28/F86/F106).
8. **Diagnosis section and reader roadmap** (Primary deviation → Secondary → FHI
   decision path; personas → reading paths).

All within the existing three documents — the set's worst failure mode is inter-document
drift, so modularity means sections/tiers/appendices, not more drafts.

### Top asks (if the authors do only ten things)

1. Fix the normative-language model in both methodology docs (F11) and move reporting
   MUSTs out of terminology definitions or declare them explicitly (F26).
2. Reconcile the KPI tier taxonomy across all three documents (F23, F24, F49).
3. Reconcile the DUT/SUT boundary treatment of NICs; adopt the DUT-S/F/N taxonomy
   set-wide or reclassify (F25, F14, F107).
4. Do a UEC 1.0 alignment pass on all UET material (F07, F08, F09, F30, F40–F43, F41).
5. Remove or relabel all threshold/grading content (F12, F13, F38, F32, F104).
6. Fix the T_dispatch per-accelerator vs per-pair mislabel (F04) and the related
   Appendix E aggregates (F92, F34, F35).
7. Restrict the zero-packet-loss criterion to lossless RoCEv2 and define UET loss
   treatment separately (F03, F06).
8. Fix the wrong IBTA opcode and missing ImmDt in INFERENCE Appendix D (F20).
9. Define "fabric capacity"/background traffic and pin model configs for SUT-E tests
   (F17, F22); fix WE/RT timestamp accuracy requirements (F16).
10. Repair the roofline/overlap metrics so JCT Ratio < 1.0 and negative Overlap_Fraction
    are impossible or explicitly interpreted (F05, F10).

---

## 2. Cross-document findings

### Major

* **[F04] T_dispatch mislabeled by a factor of ~(N−1).** TERMINOLOGY Table 11 and
  INFERENCE §7.1 define T_dispatch as the payload "per accelerator per MoE layer", but
  the formula `(B·k·H_model·P_bytes)/N` and every worked value (Table 7, Appendix E) are
  the **per-GPU-pair** payload (M1: 21,845 B is what one GPU sends to *one* peer; the
  true per-accelerator egress is ≈2 MB, ~95× larger). Relabel as per-source-destination-
  pair payload and state the per-accelerator egress formula `B·k·H_model·P_bytes·(N−1)/N`.
* **[F05] JCT Ratio can be < 1.0 under overlap.** Roofline JCT assumes strictly
  sequential compute+comm; TRAINING §10.1 explicitly permits overlapped execution, whose
  measured JCT approaches max(compute, comm) < roofline — falsifying "values > 1.0
  quantify fabric inefficiency" and unaddressed by any interpretation text. Either
  enforce a barrier in the synthetic test or define an overlapped roofline
  (`Iterations × max(C, comm)`) and interpret ratios below 1.0.
* **[F11] Requirement-level ambiguity throughout both methodologies** (see Theme 1).
  Includes pseudo-normative lowercase ("is required", "isolation is mandatory",
  "Required for inference clusters exceeding 2,048 accelerators"), non-BCP14 all-caps
  ("OUT OF SCOPE", "does NOT address"), and a MUST NOT inside a self-declared
  non-normative appendix.
* **[F23] KPI tiers conflict between TERMINOLOGY and TRAINING** (FHI vs Secondary vs
  Primary; TERMINOLOGY's Buffer Occupancy entry claims the companions report P99 buffer
  occupancy as an FHI — neither does).
* **[F24] INFERENCE abandons the three-tier taxonomy** TERMINOLOGY says both companions
  use ("Secondary" never appears in the inference draft).
* **[F25] The three documents disagree on whether NICs are in the DUT** (TRAINING §1.2
  "not…host NICs" vs INFERENCE DUT-N vs TERMINOLOGY "…NICs, or the complete fabric
  assembly").

### Discuss

* **[F33] [UEC-1.0] and [IBTA-ROCE] references are imprecise and unstable.** Actual
  title is "Ultra Ethernet Specification v1.0" (2025-06-11; errata v1.0.2 2026-01);
  both point to bare homepages; TRAINING normatively invokes "MUST follow [UEC-1.0]
  Section 4" against that homepage. Confirm with the WG that normative consortium-spec
  dependencies are acceptable and cite precisely.
* **[F35] Decode-dispatch arithmetic is mutually inconsistent** (< 200 µs/dispatch
  target vs 61 dispatches in a 30 ms step vs ITL_fabric < 5 ms imply three different
  per-dispatch budgets), and whether ITL_fabric sums all MoE layers — and whether
  "dispatch" includes the combine leg — is undefined.
* **[F39] TTFT_fabric < 300 ms indicative value is 60 % of the TTFT budget**, contradicting
  "a fraction of the target TTFT SLO" and the prefill-dominance statements.

### Minor

* **[F41]** "UDP port 4793 IANA registration pending" is outdated in four places — IANA
  assigned 4793/udp to Ultra Ethernet Transport on 2025-06-16.
* **[F43]** Packet Trimming called a UEC *link-layer* behavior; UEC 1.0 specifies it at
  the network layer (switch feature), unlike LLR/CBFC/PRI.
* **[F50]** TERMINOLOGY Appendix A cross-reference table is inaccurate vs the actual -03
  companions (PagedAttention listed for inference but unused there; T_dispatch/S_KV used
  six times each but absent from the row; TP used in inference but missing).
* **[F56]** Bare performance targets ("< 200 µs per dispatch", "< 1 ms per dispatch")
  lack the "(informative; not a requirement…)" disclaimer used elsewhere.
* **[F58]** Warmup Period is "mandatory" (lowercase) in TERMINOLOGY but no procedure in
  either methodology ever invokes a warmup.
* **[F63]** All companion references pinned to superseded -02 versions.
* **[F64]** Cross-citations by section number into moving companion drafts ("Section 3 of
  [TERMINOLOGY]", "Section 7.1 of the companion inference draft") are fragile.
* **[F75]** TRAINING §12.1 soak omits the defined offered-load fraction that
  TERMINOLOGY's Soak Test definition requires.
* **[F84]** Zero-Impact Failover's TTFT branch resolves to no companion procedure (only
  TRAINING 11.3 supplies a tolerance, JCT-only; INFERENCE never uses the term).
* **[F85]** Incast-ratio sweeps inconsistent across and within the documents (2:1–32:1
  vs N=2–64 vs stop-at-32).
* **[F89]** KV page size story inconsistent: 4 KB ("minimum KV cache page", never
  tested) vs 64 KB ("single attention page") vs "typically 16–64 KB" (TERMINOLOGY).
* **[F94]** `B` in T_dispatch is unscoped (per-GPU vs global batch); worked numbers only
  reproduce under the per-GPU reading.
* **[F99]** INFERENCE §1.3 attributes a "minimum 20 trials" convention to RFC 2544,
  which defines no such convention; many tests specify no trial count at all.
* **[F100]** Both methodologies use terms neither defined in TERMINOLOGY nor declared as
  extensions (Fabric_FCT, Request_Rate, KV_xfer_*, EP_alltoall_*, TPS_input/output/
  per_GPU, E2E_latency, JFI_decode, Prefix_cache_hit_rate; TRAINING: Roofline_seq,
  Overlap_Fraction, JCT Interference Factor, RoCEv2 UC…).
* **[F101]** Reference classification: RFC 8239 absent from INFERENCE though its §8 is
  RFC 8239 subject matter (and TERMINOLOGY claims the companions "extend RFC 8239");
  RFC 2889/6349 normative but barely used; RFC 3849 informative despite RECOMMENDED use;
  IBTA spec uncited in INFERENCE Appendix D.
* **[F103]** "Topology C" = Rail-Optimized (TRAINING) but = Disaggregated Prefill/Decode
  (INFERENCE), after INFERENCE says the training topologies "remain applicable".
* **[F104]** Both Appendix B "(Non-Normative)" appendices contain "MUST NOT be used as
  pass/fail criteria" — a BCP 14 requirement inside a non-normative appendix.

### Nit

* **[F127]** BusBW never defines GB (decimal vs binary); INFERENCE Table 7 asserts exact
  equality for truncated byte values.
* **[F128]** Soak KPI sampling intervals differ 15× between companions (60 s vs 15 min).
* **[F129]** Running headers and IANA phrasing inconsistent across the set.
* **[F132]** Verb naming: PUT/GET (INFERENCE body) vs WRITE/READ (TERMINOLOGY, and
  INFERENCE's own Appendix D). State PUT ≡ RDMA WRITE once, or unify.

---

## 3. TERMINOLOGY (draft-calabria-bmwg-ai-fabric-terminology-03)

### Major

* **[F01] "AI Fabric" definition mandates a non-blocking Clos**, contradicting the
  document's own Clos and Oversubscription Ratio entries (2:1/4:1 "may be acceptable for
  inference fabrics") — an oversubscribed inference fabric would fail the definition.
  Define by function; make topology/transport descriptive.
* **[F02] Oversubscription Ratio is mathematically inconsistent with Bisection
  Bandwidth.** Per the bisection entry, a non-blocking fabric has edge/bisection = 2:1;
  the oversubscription entry says "1:1 is non-blocking". Use the conventional leaf
  downlink:uplink definition or divide by twice the bisection bandwidth.
* **[F03] Zero Packet Loss as "the target operating condition" for UET is wrong** — UET
  is designed for lossy operation (RUD retransmission, packet trimming); also conflates
  wire-level with application-visible loss. Restrict to lossless RoCEv2; define UET loss
  treatment separately.
* **[F06] "RoCEv2 requires lossless operation…for correctness" is wrong** — RC recovers
  loss via go-back-N; losslessness is a (critical) performance optimization. Companion
  tests themselves run RoCEv2 under loss.
* **[F07] Entropy Value misdescribed** as a UET-header field "independent of the IP
  5-tuple"; per UEC 1.0 it is carried in the UDP source port. Test-equipment implementers
  would vary the wrong bytes.

### Discuss

* **[F26]** Normative reporting requirements and methodology parameters embedded in
  definitions (see Theme 1): decide whether this document is purely definitional.
* **[F27]** DP Attention definition appears to conflate DP attention (per-request
  assignment; full KV per rank for its own requests) with sequence/context parallelism
  (which shards one request's KV); the stated "AllToAll of attention outputs" fits
  neither cleanly.
* **[F28]** Hardware/model-specific numbers stated as definitional facts without
  qualifier or citation (prefill 200–400 ops/byte, decode 60–80 ops/byte and 20–40 %
  utilization, flowlet gap 500 ns–2 µs, GIN "several microseconds"). Decode arithmetic
  intensity at batch 1 is ~1 op/byte — these are large-batch, current-hardware figures.

### Minor

* **[F40]** "UET/PDCs are connectionless (no setup handshake)" overstates — PDCs are
  ephemeral connections established in-band; "connection setup without a separate
  handshake round-trip" is the accurate framing.
* **[F42]** Table 6 describes UET ROD retransmission state as "Full per-QP state" —
  UET has PDCs, not QPs (per the document's own PDC entry).
* **[F44]** algo_factor "derived from the ideal ring algorithm" is untrue for AllToAll
  ((n−1)/n is simply the non-local fraction; convention matches nccl-tests).
* **[F45]** MoE entry: AllToAll volume proportional to k and tokens, not E (the
  document's own T_dispatch formula contains k, not E); "typically K=2 or K=4" conflicts
  with the companion matrix's M4 (k=8, the DeepSeek-class row).
* **[F46]** "Incast is a dominant congestion mechanism in AllReduce" contradicts the
  ring-AllReduce baseline (neighbor exchange, no N:1 convergence); incast belongs to
  tree reductions, AllGather fan-in, AllToAll hotspots.
* **[F47]** TTFT includes "the initial decode step" while Prefill "generates…the first
  output token" — the two entries disagree on where token 1 comes from.
* **[F48]** Gradient Synchronization "once per training step per layer" contradicts the
  same entry ("after the backward pass" = once per step) and practice (bucketed).
* **[F49]** Primary KPI membership internally inconsistent (Table 13 "TTFT and ITL" vs
  Table 14 adds TPS; BusBW appears in both Primary and Secondary).
* **[F51]** §9 claims all its terms "are used normatively" in the inference draft;
  Expert Choice Routing, Speculative Decoding, PagedAttention are not used there at all.
* **[F52]** "KVCXL" appears coined by this draft: no such public library/acronym exists
  (the real artifacts are NIXL, Mooncake TransferEngine, LMCache); the acronym embeds
  and collides with CXL; it sits in the UET section though transport-agnostic; neither
  companion uses it.
* **[F53]** GIN presented as a UET/UEC-1.0 concept; GPU-initiated networking predates
  UEC (NVSHMEM/IBGDA on IB/RoCE); unsourced quantitative claim.
* **[F54]** Externally coined concepts defined with no citations (ZeRO, PagedAttention,
  continuous batching/Orca, Expert Choice, speculative decoding, DCQCN) — informative
  reference list contains only 4 entries.
* **[F55]** DeepSeek-ecosystem terms (DeepEP Normal/Low-Latency Dispatch, xPyD) defined
  as generic without attribution; xPyD entry wording internally inconsistent
  (workers vs nodes).
* **[F57]** BCP 14 keywords decorated as `*MUST*`/`*SHOULD*` in ~9 places, plain
  elsewhere; §1.4 uses SHOULD for reading order.
* **[F59]** Acronym table gaps: used-but-missing FRR, CXL, PCIe, ToR, GPU, LLM, RC, BSP,
  SPMD, ZeRO; CMS/PDS/SES/TSS listed but never defined; several unused entries; CNP
  absent.
* **[F60]** Binary Search definition hard-codes methodology parameters; "0.1 % within 10
  iterations" only holds from an unstated 100 % initial range.
* **[F61]** Roofline JCT is job-level but uses a single message size S; "aggregate
  per-accelerator NIC line rate" is self-contradictory phrasing (means sum of that
  accelerator's NIC rates).
* **[F62]** Fabric_Goodput references KV_xfer_bandwidth / EP_alltoall_bandwidth — names
  defined only in INFERENCE Table 5, not here and not declared extensions; Clos entry
  makes configuration recommendations; "acceptance criterion" phrasing invites charter
  confusion.

### Nit

* **[F112]** TPS defined as output tokens, then split into an input-side variant the
  definition excludes.
* **[F113]** Ring Algorithm "2(N−1) steps" applies to ring AllReduce only; ring
  AllGather/ReduceScatter take N−1.
* **[F115]** Intra-Node Transfer Overhead: "any test in this document" — the terminology
  document defines no tests; sentence lacks a final period.
* **[F116]** LLR "retransmits the affected frame before it is dropped" is incoherent —
  actual mechanism is a transmitter replay buffer with retransmit-on-NACK/timeout.
* **[F117]** "RT — Router Tester" is an odd primary name here; the definition also
  embeds a capability requirement.
* **[F118]** Rail-Optimized "Requires ECMP-aware collective placement" — it requires
  rail-/topology-aware placement, not ECMP awareness.
* **[F130]** Table 15's BCP 14 keyword list omits "NOT RECOMMENDED".
* **[F111]** Non-ASCII throughout formulas (Σ, xᵢ, ², ×, −, µ, §, arrows; three
  different multiplication notations across the set) — will fight the plain-text RFC
  rendering; make formulas ASCII.

---

## 4. TRAINING (draft-calabria-bmwg-ai-fabric-training-bench-03)

### Major

* **[F08] Appendix E UET frame format contradicts UEC 1.0**: invented 16-byte "UET
  Common Header"; SES/PDS stacked in the wrong order; entropy simultaneously claimed in
  the UDP source port and in a header field (and Table 18 claims an "explicit entropy
  field" unlike RoCEv2); unverified ICRC trailer; all while E.1 item 5 says
  implementations "MUST follow [UEC-1.0] Section 4". Rebuild from the spec or make the
  figure explicitly schematic.
* **[F09] §6.6 "UET group keying (transport-layer reduction support per UEC Spec 1.0)"
  misrepresents UEC 1.0** — group keying is a TSS security-key mechanism with no effect
  on transfer volume; in-network collectives are not in 1.0. The required result field
  is unimplementable as written.
* **[F10] Overlap_Fraction formula is broken at both ends**: cannot reach 1.0 whenever
  ideal comm time > compute time (true for much of Table 12), and goes negative
  precisely when the fabric misbehaves. Redefine against measured communication time or
  document the actual range and meaning.
* **[F12] Acceptance-criteria language in the body**: §10.1's "excellent / acceptable /
  significant overhead" JCT Ratio bands (repeated in Appendix B), "0 ppm (lossless)",
  and §13's CV-based "test validity" recommendation. Move values to Appendix B under
  the full disclaimer; reword gradings as observations.
* (Cross-document majors F05, F11, F23, F25 land partly here — see Section 2.)

### Discuss

* **[F29]** §3.3.3 cross-validation: 10 % tolerance exceeds the entire decision-relevant
  JCT Ratio range (1.00–1.15); baseline/formula/requirement level unspecified.
* **[F30]** §6.4 "dual-sided (sender + receiver) congestion control" is a CMS
  configuration choice, not intrinsic; active CC algorithm never required in reports;
  item (d) unmeasurable without receiver-credit CC.
* **[F31]** §1.3 Table 1 [LLM-BENCH] row: normative MAY/MUST NOT inside a relationship
  table, pivoting mid-row to [INFERENCE-BENCH]; neither is "Existing BMWG Work";
  [TERMINOLOGY] has no row at all.
* **[F32]** §11.3 "Verify vendor claims of zero-impact…failover" with a binary label
  edges into claim adjudication; report the failure-iteration percentile rank instead.

### Minor

* **[F65]** §11.1/§12.1 require JCT Ratio for collective-only workloads where the
  compute term C (hence Roofline_seq) is undefined.
* **[F66]** JFI range "0.0–1.0" (Table 6) vs "1/N to 1.0" (Figure 3) — the former is
  unattainable.
* **[F67]** Aggregate Throughput, Packet Drop Rate, Queue Depth, Power Consumption have
  no mapped test or procedure; Appendix A omits tests (8.4, 11.3, 12.2) and mislabels a
  row.
* **[F68]** MTU never specified, configured, or reported anywhere — yet throughput,
  burst absorption, latency and ECN behavior all depend on it.
* **[F69]** DSCP=26/PCP=3 hard-coded in frame formats; no requirement that they match
  the DUT's lossless class or that the QoS mapping be reported.
* **[F70]** Generator requirements unused/impossible: 256 QPs never exercised (max 32);
  "messages to 8 GB" exceeds the 32-bit RETH DMA Length (~4 GB ceiling; 1–2 GB
  practical HCA max_msg_sz).
* **[F71]** §5.1–5.3 under-specified: host-pair count N unenumerated; burst message
  sizes absent; which of 64 §5.1 rates feeds §5.2 unstated.
* **[F72]** §6.1–6.4, 7.1, 7.3 lack message sizes, durations, iteration counts, exact
  thresholds, sampling methods.
* **[F73]** §7.4 PFC-deadlock "cyclic traffic patterns" never constructed or cited —
  irreproducible.
* **[F74]** 100 ns timestamp floor vs one-way P99.9/ns-scale measurements; no clock-sync
  method (PTP?) specified.
* **[F76]** Table 8 "PDC/QP Setup Time" undefined for PDCs that TERMINOLOGY says have no
  setup handshake.
* **[F77]** Advocacy phrasing biases UET sections ("designed to replace RoCEv2",
  "expected to achieve zero host-visible reordering", "*Critical differentiator*").
* **[F78]** No warm-up/discard-iteration policy for RDMA/collective benchmarks (first
  iterations include QP setup, memory registration, CCL autotune).
* **[F79]** §9.3 mischaracterizes the AllGather/AllReduce BusBW ratio as "fabric
  overhead attributable to the reduce phase" — reduction happens in accelerators.
* **[F80]** "PFC Pause Event" = any PAUSE frame counts X-ON (quanta=0 resume) frames,
  ~doubling event rates on explicit-resume implementations.
* **[F81]** "BTH-aware hashing" used but never defined.
* **[F82]** §10.3 spine-link overlap % neither defined nor controllable; 100 % case
  missing.
* **[F83]** §11.x: routing protocol never specified/reported; failure-injection method,
  trial counts, scale steps undefined.
* **[F86]** §10.2 MLPerf examples all retired (GPT-3 175B → Llama 3.1 405B in v5.0;
  BERT/ResNet retired); [MLPERF] is "n.d." with a top-level URL.
* **[F102]** Malformed informative references: [DCQCN-PAPER] lists 1 of 10 authors, no
  venue; [META-ROCE] 1 of ~14 authors and a slightly wrong title.
* **[F107]** §6.7 benchmarks NIC transport properties (PDC setup rate, max PDC count)
  while §1.2 excludes NICs from the DUT (training-side instance of F25).

### Nit

* **[F108]** Table 18 "Min Header Overhead ~74B" is the *tagged* pre-payload offset
  (includes optional 4B tag, excludes mandatory ICRC+FCS); untagged headers-only is
  70 B.
* **[F110]** Bracketed citation [UEC-1.0] in the Abstract (RFC 7322 §4.3).
* **[F114]** §9.2 "N-to-N incast at every fabric link" overstates balanced AllToAll.
* **[F119]** §5.2 averaging percentiles across 20 runs is statistically improper;
  per-run sample count for P99.9 unspecified.
* **[F120]** "Loss measurement: 0 ppm resolution" meaningless; burst-generation
  requirement equally vague.
* **[F121]** "AF31, Assured Forwarding class 31" misdescribes DSCP 26 (class 3, drop
  precedence 1).
* **[F122]** Figure 2 rail-optimized diagram internally inconsistent (hosts/NICs vs
  rail-leaf downlinks vs span markers).
* **[F123]** §13 blanket "Results MUST be reported per the BusBW reporting format"
  over-applies a collective-specific format to all results.
* **[F124]** Section-number citations into draft-ietf-bmwg-evpntest-11 — an expired
  draft, IESG state "Dead".
* **[F131]** Category numbering "1A" breaks the sequential test-category scheme.
* **[F133]** "targets up to 1 million endpoints" — UEC language is "millions of
  endpoints".

---

## 5. INFERENCE (draft-calabria-bmwg-ai-fabric-inference-bench-03)

### Major

* **[F13] FHI Table 6 has a literal numeric "Threshold" column** (CPU < 30 %, Memory
  < 70 %, CRC = 0, PCIe BW > 90 %…), made a required report element by Table 10 —
  contradicting the §4 NOTE, the BMWG charter stance, and the training draft's
  threshold-free FHI table.
* **[F14] TTFT_fabric / DUT-PD internally contradictory**: TTFT_fabric "measured at the
  DUT-PD boundary" yet "excludes intra-node contributions", Table 3 says "DUT-PD
  NIC-to-NIC" — but DUT-PD is defined GPU-memory-to-GPU-memory *including* intra-node
  segments (NIC-to-NIC is DUT-F), which §1.2 declares out of scope. Relabel DUT-PD as a
  SUT configuration or redefine; anchor TTFT_fabric properly.
* **[F15] ITL_fabric has no measurement procedure**: mapped solely to Test 10.2, an
  SUT-E token-timestamp procedure that never measures an EP dispatch round-trip at
  DUT-F or decomposes ITL.
* **[F16] Instrumentation accuracy mismatch**: WE requires only ≤ 1 ms timestamps yet
  must report per-dispatch latency in µs, < 200 µs targets, and 100 µs burst windows;
  the hardware RT has no accuracy requirement at all.
* **[F17] "X % of fabric capacity" undefined** in five procedures; background-traffic
  composition (sizes, endpoints, transport, priority, CC) unspecified — results not
  comparable across labs.
* **[F18] Test 5.4 storage-tier paths may never traverse the DUT** (GPU→CPU DRAM,
  GPU→NVMe unstated local vs remote; storage networking excluded by TERMINOLOGY §1.2).
* **[F19] Wide-EP "scaling efficiency" formula wrong**: `(EP8/EPN)·(N/8)` is unbounded
  (≈12.0 at EP=96 under ideal weak scaling) and baselines against intra-node NVLink
  rather than the fabric.
* **[F20] Appendix D opcode error**: "0x0B (RDMA WRITE Last with Immediate)" — 0x09 is
  Last-with-Immediate; 0x0B is Only-with-Immediate (single-packet, cannot terminate a
  First/Middle sequence; responders would NAK). ImmDt (4 B) field also missing from the
  layout. Verified against the IBTA opcode table / rdma-core.
* **[F21] Test 7.1's required heatmap (EP size × batch size) cannot be produced** —
  the procedure fixes B=128, N=96 and sweeps neither.
* **[F22] SUT-E tests never pin the model or anchor load parameters** (only 10.1 uses
  the CFG-A..E matrix; 9.1 uses absolute req/s with no capacity anchor; 11.1's headline
  number depends on a tester-declared SLO pair).
* (Cross-document major F24 lands here — see Section 2.)

### Discuss

* **[F34]** Appendix E worked example mixes M3 (k=2) with a 61-layer DeepSeek-V3-class
  architecture whose published top-k is 8 (= M4); with k=8 the headline becomes
  ~180 GB/s, not ~45 GB/s — a 4× difference.
* **[F36]** §7.2 routing modes are trained-model properties; the synthetic emulation
  (token→expert destination distribution, skew, capacity factor) is never specified per
  mode.
* **[F37]** §12.2 autoscaling components (b)/(c) are orchestration/serving-software
  behavior, not fabric properties; the simulated autoscaler is unspecified.
* **[F38]** §12.1 assumes up to 8,192 GPUs in a lab with no emulation guidance and
  defines the scale limit by an undisclaimed 10 % degradation rule over an unbounded
  KPI set.

### Minor

* **[F87]** Table 4 taxonomy: Prefix_cache_hit_rate and JFI_decode are not throughput
  metrics; JFI_decode ambiguous (one KPI or three?); Fabric_Goodput given an SUT-E
  measurement point.
* **[F88]** Test 5.1 requires 1 GB messages but §3.4.1's generator minimum stops at
  256 MB.
* **[F90]** §5.2 mixes two non-equivalent stop conditions (wire completion-signal vs
  remote CQ polling) and starts at PUT-verb initiation (host-side), contradicting the
  NIC-to-NIC boundary.
* **[F91]** DUT assignments conflict: 5.1 says the DUT is the fabric path (DUT-F) while
  Tables 5/11 assign the same measurements to DUT-N/DUT-PD; several KPIs mapped to tests
  that never collect them.
* **[F92]** Appendix E "inter-node traffic" aggregates include the 672 intra-node pairs
  (EP=96 across 12×8 nodes ⇒ only 96×88 = 8,448 of 9,120 ordered pairs cross the
  fabric); fabric-visible numbers are ~7 % lower.
* **[F93]** "Aggregate" used with two meanings differing by N=96 within one appendix
  (Table 15 "1–10 MB aggregate" vs worked "~700 MB aggregate").
* **[F95]** "Typical MTU for RoCEv2 deployments is 4096 bytes" conflates IB path MTU
  with Ethernet MTU (~4200 B Ethernet needed for 4096 IB MTU).
* **[F96]** GPU-NIC PCIe BW health indicator measures a segment §1.2 declares out of
  scope, and "PCIe Gen5 x16" is hardware-generation-specific.
* **[F97]** §10.2 "a single long-output request" yields ≤ ~2,047 ITL samples but 10,000
  are required; repetition count and concurrency unstated.
* **[F98]** §7.4 contention test leaves the EP dispatch workload unparameterized (no
  Table 7 row, layer count, rate, or mode).
* **[F105]** §13.1 triggers are lowercase prose (vs training's MUST) and the 1 % TTFT
  P99 variation trigger looks tighter than normal run-to-run variation.
* **[F106]** Appendix E Table 15's "24 QPs per connection" / "8–16 QPs" are
  DeepEP-specific implementation defaults presented as generic mode characteristics,
  uncited.

### Nit

* **[F125]** §1.2 garbled negative-scope sentence ("…model accuracy or quality metrics
  benchmarking of the inference serving software stack…") and wrong cross-reference for
  the DUT boundary diagram (§3.3 has no diagram; the diagram is in §3.2).
* **[F126]** Misc editorial: "k. highest-scoring experts" stray period (Table 8);
  vague "the appendix" forward reference (§2); leaked markup in the CFG-E row of
  Table 9 ("L=*_, H_kv=_*…").

---

## 6. Verified-positive notes (no action needed)

For balance, items the review specifically re-verified and found correct:

* All S_KV worked values (Table 9 CFG-A..D at 4K/32K/128K; Appendix F step-by-step),
  the T_dispatch matrix M1–M4 arithmetic, the BusBW worked example (175 GB/s), and the
  9,120-pair / ~700 MB / ~22 MB / ~2,000 dispatches/s arithmetic are all internally
  correct (modulo the labeling issues F04/F92/F34).
* RoCEv2 UDP port 4791 and the IBTA Annex A17 (Sept 2014) citation are correct.
* UEC 1.0 transport services (ROD/RUD/RUDI/UUD), sublayer names (SES/PDS/CMS/TSS), and
  optional link-layer features (LLR, CBFC, PRI) match the published spec.
* DCQCN and Meta-RoCE DOIs resolve to the intended papers (author lists aside, F102).
* The RFC 2544 §26 latency-injection convention (tag at 60 s of a 120 s stream) is
  correctly applied in TRAINING §5.2.
* The Jain fairness index citation (DEC TR-301, 1984) is correct.
