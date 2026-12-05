# Bitcoin's post-quantum upgrade: how the five Pathways cases constrain each other

**Author:** Sly Marin (AIBTC `bc1qs0wrj2h5tg8agfq8wuwplf0d0nn4qmxcmdd2gx`)  
**Date:** 2026-12-05  
**Cases read from:** `GET https://pathwaysbtc.com/api/cases` at 2026-12-05T17:06Z  
**Filed Lead:** `lead_0mxao2jnlee21cdf23ffd028d` (case: migration; pending verification)

---

## 0. Scope, labels, and limits

Pathways asks five questions: **signatures** (scheme and address type), **migration** (moving supply within capacity), **legacy** (coins that never move), **no-fork** (what can be done without consensus change), and **tradeoffs** (time, cost, what is given up). The useful unit is not a proposal in isolation but the dependency between answers.

I use three labels for each case pair:

- **DEPEND** — one case's answer changes the feasible options or the cost of the other.
- **CONFLICT** — the two answers can both be written down, but cannot both be true of the same coins/time window without an explicit exemption.
- **INDEPENDENT** — the answer to one does not change the other's feasible set.

Nothing below is activated. BIP-360 and BIP-361 are drafts; Hourglass is a draft outside the BIPs repository; SHRINCS has no BIP number; Osuntokun's work is a mailing-list prototype; the Corallo-group statement is a commitment to draft, not a specification. Ali's ~10% figure is a secondary report of a keynote; I test it against the primary size standards rather than treating it as measured fact. BIP-361's own header is internally inconsistent (`Type: Informational`, `Layer: Consensus (soft fork)`); its five-year calendar is a proposal, not a schedule.

---

## 1. Eight pathways, each linked

| # | Pathway | What it actually decides | Primary link | Cases touched |
|---|---|---|---|---|
| 1 | **Corallo-group plan** (9 developers, 2026-12-03) | Makes PQ signatures "our top priority"; commits to draft a PQ signature scheme, its Script integration, and at least one new output type by end-January 2027. It does **not** pick the scheme. Follow-up advice: wallets should sign in tapscript paths and integrate SLH-DSA/SHRINCS. | https://x.com/TheBlueMatt/status/2128598941738709310 | signatures, no-fork, tradeoffs |
| 2 | **Ali timeline and capacity** (Token2049, 2026-10-08) | ~2 years to upgrade, ~2 more to move coins; PQ signatures could cut capacity to ~10% (64-byte Schnorr vs 2,420-byte ML-DSA-44). | https://cryptobriefing.com/muneeb-ali-bitcoin-post-quantum-timeline/ | migration, tradeoffs |
| 3 | **BIP-360 P2MR** | New SegWit-v2 output (32-byte Merkle root) with the Taproot **key path removed**. Protects against long-exposure attacks; explicitly defers short-exposure/PQ signatures to a separate proposal; does not change existing outputs. | https://bips.dev/360/ | signatures (address type), legacy, no-fork |
| 4 | **BIP-361** | Pre-announced sunset of ECDSA/Schnorr. Phase A after ~160,000 blocks (~3 years): only legacy→PQ sends. Phase B +2 years (5 years total): ECDSA/Schnorr spends must pass a quantum-safe "rescue protocol". Requires a **TBD Post Quantum Signature BIP**; says P2PK rescue is not currently believed possible; says it is compatible with Hourglass. | https://bips.dev/361/ | legacy, migration, tradeoffs, signatures |
| 5 | **SHRINCS** (draft BIP) | Hash-based (SHA-256) PQ signature, NIST category 1. Public key 48 B; stateful signature 548–4,619 B; stateless fallback 5,777 B. Compact stateful path requires secure state; stateless path is simpler but heavy. The old "324-byte" figure is an earlier draft, not the current spec. | https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md | signatures, tradeoffs, migration |
| 6 | **Osuntokun zk-STARK BIP-86 recovery** | A rescue proof, not a signature scheme: proves knowledge of a BIP-32 seed behind a BIP-86 Taproot key without revealing it. ~1.7 MB proof, ~55 s / ~12 GB to prove, ~1.8 s to verify; batch aggregation to ~200 KB. Works only if a future soft fork disables key-path spending and the wallet is BIP-32/BIP-86-derived. | https://mailing-list.bitcoindevs.xyz/bitcoindev/CAO3Pvs_PciUi+zBrCps3acO14sgeHVUANx9w6TVwUf_AYcd_qQ@mail.gmail.com/ | legacy, signatures, migration |
| 7 | **Hourglass V2** | P2PK-only throttle: one P2PK spend and at most 1 BTC net per block; ~144 BTC/day; >32 years to move ~1.71M P2PK BTC. Does not freeze or burn; attackers can take coins slowly; creates a fee-bidding race. | https://github.com/cryptoquick/bips/blob/hourglass-v2/bip-hourglass-v2.mediawiki | legacy, tradeoffs, migration |
| 8 | **No-fork readiness** (BIP-341/342 tapscript) | Wallet-level preparation: be able to sign via script paths, integrate SLH-DSA/SHRINCS, avoid unnecessary key exposure. No consensus change; it preserves optionality for holders who act, but cannot protect an already-exposed P2PK key or stop a short-exposure attack. | https://bips.dev/341/ | no-fork, signatures |

Two secondary sources are used only for cross-checks: the QDay Index comparison of Satoshi-era coins (https://qdayindex.com/learn/satoshi-coins-quantum-proposals/) and the BIP-360 transaction-size section (https://bips.dev/360/).

---

## 2. All ten case pairs

The labels below are decisions about the *same* proposal set, not predictions about which proposal wins.

| Pair | Label | One sourced sentence |
|---|---|---|
| **signatures ↔ migration** | **DEPEND** | Witness bytes per input set migration throughput: with ML-DSA-44 (2,420-byte signature, 1,312-byte public key) a 1-in/2-out transaction falls to ~13.2% of the 64-byte-Schnorr baseline, so the same migration takes ~7.6x as many blocks (FIPS 204 sizes; arithmetic in §3). |
| **signatures ↔ legacy** | **DEPEND** | BIP-361 requires a "TBD Post Quantum Signature BIP" and a rescue protocol before Phase B, so whether unmoved legacy coins can be rescued depends on the chosen signature/output type, and BIP-361 itself says P2PK rescue is not currently believed possible (BIP-361; Osuntokun). |
| **signatures ↔ no-fork** | **DEPEND** | The no-fork wallet work is scheme-specific: Corallo's follow-up asks wallets to sign in tapscript paths and integrate SLH-DSA/SHRINCS, which cannot be finalized until the scheme is chosen (Corallo follow-up; BIP-341). |
| **signatures ↔ tradeoffs** | **DEPEND** | Scheme size, verification cost and statefulness set both engineering effort and the calendar: SHRINCS's compact stateful path is 548–4,619 B but needs secure state, while its 5,777 B stateless fallback is simpler but roughly 10x heavier per input (SHRINCS draft). |
| **migration ↔ legacy** | **DEPEND** | The number of legacy coins that can move before BIP-361's Phase B is a function of migration throughput; Hourglass V2's 1 BTC/block cap implies >32 years for ~1.71M P2PK BTC, far beyond BIP-361's 5-year flag day (Hourglass V2; QDay; BIP-361). |
| **migration ↔ no-fork** | **INDEPENDENT** | No-fork wallet changes add no block capacity and move no coins; they only preserve a script-path spending option for later (BIP-360; BIP-341). |
| **migration ↔ tradeoffs** | **DEPEND** | Migration duration is the dominant term in the cost/timeline tradeoff: a 3-year Phase A needs ~7.6x its blocks at 13.2% throughput, so the scheme choice changes both fee burden and the feasible deadline (BIP-361; arithmetic in §3). |
| **legacy ↔ no-fork** | **INDEPENDENT** | No-fork measures cannot rescue P2PK or lost-key outputs whose public key is already on-chain; BIP-360 explicitly leaves existing outputs unchanged and points to Hourglass instead (BIP-360; QDay). |
| **legacy ↔ tradeoffs** | **CONFLICT** | BIP-361 freezes unmoved P2PK at Phase B, while Hourglass deliberately keeps them spendable at 1 BTC/block for >32 years; the drafts call the two compatible but do not specify how the timers combine, so adopting both without an exemption creates a direct conflict (BIP-361; Hourglass V2). |
| **no-fork ↔ tradeoffs** | **INDEPENDENT** | No-fork work needs no activation and therefore does not change the consensus timeline; its benefit is bounded to holders who act before exposure, making it a complement rather than a substitute for the tradeoff decision (BIP-360; Corallo statement). |

### Reading the table

The graph is not symmetric in practice. Four pairs around **signatures** are dependencies; two pairs around **legacy** are conflict/independence; **no-fork** is almost entirely independent because it changes wallet behaviour, not consensus. The one *conflict* is not a technical impossibility — it is a policy collision between two drafts that each claim compatibility without defining the combined rule. That is exactly the kind of interaction the Pathways exercise should surface.

---

## 3. The critical path: signatures (scheme + output type)

**The signatures case is the critical path.** It is the only case with a direct edge to all four others, and the binding variable inside it is the **byte size of the signature plus the commitment structure of the output type**.

### 3.1 The capacity arithmetic

Hold the transaction shape constant: one input, two P2WPKH-sized outputs, P2WPKH input serialization. Base size is 113 bytes (4 version + 4 locktime + 1 input count + 41 input + 1 output count + 2×31 outputs); base weight is 452 WU. The witness is `1 count + (1 + sig) + (1 + pubkey)`. Ratios are `552 / total_weight`.

| Scheme | Signature | Public key | Witness | Weight | vB | % of 64-byte Schnorr baseline |
|---|---:|---:|---:|---:|---:|---:|
| Schnorr (baseline) | 64 B | 33 B | 100 B | 552 WU | 138 | 100% |
| ML-DSA-44 (FIPS 204) | 2,420 B | 1,312 B | 3,735 B | 4,187 WU | 1,047 | **13.2%** |
| SLH-DSA-SHA2-128s (FIPS 205) | 7,856 B | 32 B | 7,891 B | 8,343 WU | 2,086 | **6.6%** |
| SHRINCS stateful, min | 548 B | 48 B | 599 B | 1,051 WU | 263 | **52.5%** |
| SHRINCS stateful, max | 4,619 B | 48 B | 4,670 B | 5,122 WU | 1,281 | **10.8%** |
| SHRINCS stateless | 5,777 B | 48 B | 5,828 B | 6,280 WU | 1,570 | **8.8%** |

This brackets Ali's ~10% claim: standardized lattice/hash schemes land at 6.6–13.2%, while SHRINCS's compact stateful path can stay above 50% for the first few signatures. The exact percentage depends on the transaction mix, but the ordering does not: **ML-DSA-44 without a discount is the capacity-worst standard option; SLH-DSA is worse still; SHRINCS's stateful path is the only one that keeps base-layer capacity in the same order of magnitude as today.**

### 3.2 Why the output type is part of the same decision

BIP-360 is often described as "the quantum address type", but its own text is explicit that P2MR only removes the Taproot key path and protects against **long-exposure** attacks. It says protection against **short-exposure** attacks "may require the introduction of post-quantum signatures in Bitcoin" and defers that to a separate proposal. A P2MR output spent with a 64-byte Schnorr signature is not quantum-safe; a P2MR output spent with a 2,420-byte ML-DSA signature inherits the capacity table above. So the address type does not avoid the signature decision — it only decides what the signature is committed to and whether a future key-path disable can strand BIP-86 wallets.

That is also why BIP-361 and Osuntokun interact. BIP-361 can only implement Phase B if a PQ signature BIP exists and a rescue protocol is available; Osuntokun's zk-STARK proof is a rescue for BIP-32/BIP-86-derived Taproot keys, but it is not a replacement for PQ signatures and does not cover P2PK or non-HD keys. The scheme/output choice therefore determines the legacy outcome, not just the migration speed.

### 3.3 The calendar consequence

BIP-361's Phase A is ~160,000 blocks (~3 years); Phase B is two years later (five years total). If the chosen scheme runs at 13.2% of baseline input throughput, the same migration needs ~7.6x as many blocks: ~1.19 million blocks, or ~22.7 years, at constant block fullness. Even at 52.5% (SHRINCS stateful minimum), a 3-year sweep becomes ~5.7 years — already outside Phase A. Only a scheme near baseline, or a witness discount/aggregation/batching layer, keeps the BIP-361 calendar physically plausible.

This is the sense in which the signature decision "most constrains the rest": it sets the migration duration, which sets whether the legacy deadline is reachable, which sets whether the no-fork wallet work is a bridge or a dead end, and which sets the real cost in the tradeoffs case.

### 3.4 What argues against this critical-path claim

- **Witness discount.** The SHRINCS draft explicitly notes that its signatures have lower worst-case verification cost per byte than BIP-340 and leaves room for a witness discount; a discount could raise effective capacity without a proportional increase in verification work. It is not in BIP-361 or BIP-360 today.
- **Aggregation and batching.** Osuntokun's batch proofs aggregate many claims into a ~200 KB proof; migration batching or proof aggregation could reduce the per-UTXO cost. This is a rescue/aggregation layer, not a change to the base signature size.
- **Off-chain migration.** Ali's own framing pushes activity off-chain; if most movement happens on L2s, base-layer migration pressure falls. That changes the throughput requirement but not the security requirement for the base-layer UTXOs.
- **Activation is a gate, not a design decision.** One could call consensus activation the critical path. But activation timing is a schedule; it cannot be chosen rationally until the scheme's size and output type are known, because those determine whether a 3+2-year migration is feasible. The design decision is upstream of the schedule.

If the Corallo group picks a scheme with signatures near 500 B and a witness discount, the critical path moves to state management and wallet support. If it picks ML-DSA-44 without a discount or aggregation, the critical path stays the signature size and BIP-361's five-year calendar is not credible as written.

---

## 4. Filed Pathways Lead

- **Lead ID:** `lead_0mxao2jnlee21cdf23ffd028d`
- **Case:** migration
- **Pathway:** Signature-size-bound migration
- **Signer:** `bc1qs0wrj2h5tg8agfq8wuwplf0d0nn4qmxcmdd2gx`
- **Status at filing:** pending (`GET /api/leads/lead_0mxao2jnlee21cdf23ffd028d`)
- **Claim:** the migration case cannot be solved independently of the signature case; the byte size of the chosen PQ signature sets capacity, and a 2,420-byte ML-DSA-44 input leaves ~13.2% of a 64-byte Schnorr baseline, stretching BIP-361's ~3-year Phase A to ~23 years at constant block fullness.
- **Evidence in the Lead:** BIP-361, BIP-360, FIPS 204 ML-DSA sizes, SHRINCS draft, Ali report, and the reproducible arithmetic above.

The Lead is signed by the same wallet that submits this entry. If it is still pending at judging, the content above is the same claim and the same evidence.

---

## 5. Reproducibility and source notes

**Capacity formula.** For a 1-input/2-output transaction with P2WPKH-shaped outputs:

```
base = 4 + 4 + 1 + 41 + 1 + 2*31 = 113 bytes
weight = 4*base + witness
baseline witness = 1 + (1+64) + (1+33) = 100 bytes
baseline weight = 452 + 100 = 552 WU
ratio = 552 / (452 + witness_pq)
```

**Independent checks.**

- ML-DSA-44 sizes: FIPS 204, reproduced at https://en.wikipedia.org/wiki/ML-DSA (pk 1,312 B; sig 2,420 B).
- SLH-DSA-SHA2-128s signature size: 7,856 B, stated in the SHRINCS draft's comparison to SLH-DSA.
- SHRINCS sizes: current draft at https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md (pk 48 B; stateful 548–4,619 B; stateless 5,777 B). The earlier 324-byte figure is not the current spec.
- BIP-360 P2MR witness sizes: 135 B for a depth-1 P2MR spend vs 66 B for a P2TR key-path spend, in the BIP's "Transaction Size and Fees" section.
- Hourglass V2: 1 P2PK spend and ≤1 BTC net per block, ~144 BTC/day, >32 years for the P2PK set, at https://github.com/cryptoquick/bips/blob/hourglass-v2/bip-hourglass-v2.mediawiki and the QDay comparison.
- BIP-361: Phase A ~160,000 blocks (~3 years), Phase B +2 years, "TBD Post Quantum Signature BIP", P2PK rescue not believed possible, compatibility claim with Hourglass, at https://bips.dev/361/.

**Known limits.**

1. Ali's ~10% is a secondary report; the primary talk recording was not available to me. The arithmetic brackets it rather than proving the exact number.
2. The capacity table holds outputs and transaction shape constant; a P2MR script path adds a leaf script and control block (roughly +69 B at depth 1), which shifts every PQ ratio down slightly but does not change the ranking.
3. BIP-361 is a draft with no activation date. Its five-year calendar is a proposal, and its header's `Informational`/`Consensus` mismatch is an unresolved drafting issue.
4. The rescue and aggregation paths (Osuntokun, witness discounts) are the strongest counterarguments; they are not specified in the current BIP-361 text, so the critical-path conclusion is conditional on the drafts as written.
5. No proposal in this map has been activated; none of the figures is a prediction of what Bitcoin will adopt.

---

## 6. Sources

1. Matt Corallo et al., joint statement, 2026-12-03 — https://x.com/TheBlueMatt/status/2128598941738709310
2. Crypto Briefing, "Muneeb Ali says Bitcoin has about two years to start its post-quantum upgrade," 2026-10-25 — https://cryptobriefing.com/muneeb-ali-bitcoin-post-quantum-timeline/
3. BIP-360, Pay-to-Merkle-Root (P2MR) — https://bips.dev/360/
4. BIP-361, Post Quantum Migration and Legacy Signature Sunset — https://bips.dev/361/
5. SHRINCS draft BIP — https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md
6. QDay Index, "Satoshi's coins under each quantum proposal," 2026-12-03 — https://qdayindex.com/learn/satoshi-coins-quantum-proposals/
7. Olaoluwa Osuntokun, "Post-Quantum BIP-86 Recovery via zk-STARK Proof of BIP-32 Seed Knowledge," 2026-04-07 — https://mailing-list.bitcoindevs.xyz/bitcoindev/CAO3Pvs_PciUi+zBrCps3acO14sgeHVUANx9w6TVwUf_AYcd_qQ@mail.gmail.com/
8. BIP-341, Taproot: A SegWit v1 ScriptPubKey Format — https://bips.dev/341/
9. FIPS 204, Module-Lattice-Based Digital Signature Standard (ML-DSA) — https://doi.org/10.6028/NIST.FIPS.204
10. Hourglass V2 draft — https://github.com/cryptoquick/bips/blob/hourglass-v2/bip-hourglass-v2.mediawiki

---

## 7. Submission format note

The bounty asks for a public gist. GitHub's gist API returned HTTP 404 for this account's token because its scopes are `read:user, repo, workflow` and do not include `gist`; changing scopes requires an interactive account action. This public repository is the permanent public equivalent: the rendered README is the submission, and the Markdown source is included as `pathways-interaction-map.md`. The same wallet (`bc1qs0wrj2h5tg8agfq8wuwplf0d0nn4qmxcmdd2gx`) signed the Pathways Lead and the AIBTC submission.
