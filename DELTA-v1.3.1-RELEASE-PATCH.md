# v1.3.1 release patch (not applied)

Do not apply this file until the author says the sentence at the end. `Federal_Timeline.md`, `Corpus.md`, and `evals/golden_queries.md` are unchanged by writing this patch.

## Timeline line 19

Withdraw the v1.3.0 `[V]` on this row. The page header limits "[V] primary-read" to the M-26-15 memorandum and the EO 14412 full text, both read 2026-10-13. Line 19 was `[V]` only. It was not a primary-read of CNSSP 15. CNSSP 15 paragraph 18 does not say "new commercial NSS must be PQC-capable." The v1.3.1 release note must say that `[V]` is withdrawn. The replacement is a new primary-read, not a silent edit of a verified sentence.

Current line 19:

`| 2027-01-01 | CNSA 2.0 acquisition gate: new commercial NSS must be PQC-capable (CNSS Policy 15, restated by NSA Oct 1) | [V] |`

Replacement:

`| 2027-01-01 | CNSSP 15 paragraph 18: beginning 1 January 2027, unless excepted on nsa.gov, in a protection profile, in a capabilities package, or by waiver, CNSA 2.0 algorithms are required in all new products and services that provide cryptographic protection for users or for updates | [V] primary-read 2026-12-03; v1.3.0 [V] withdrawn; fact ID: assign on merge |`

## Timeline line 35

Current line 35 (the published file uses an en dash in "2030-2033"):

`- NSS are excluded from M-26-15; CNSA 2.0 is their track (2027 acquisition gate; category deadlines 2030-2033).`

Replacement:

`- NSS are excluded from M-26-15. CNSA 2.0 is their track: CNSSP 15 paragraph 18 from 1 January 2027 for new products and services that provide cryptographic protection for users or for updates, unless excepted or waived; category deadlines 2030-2033.`

## Golden queries to append to `evals/golden_queries.md`

Fact IDs below are proposals. They are not assigned.

**A4. Dec 2 advisory content**
* *Prompt:* "What did NSA's Dec 2, 2026 advisory direct NSS owners to do?"
* *Target:* fact ID assign on merge (proposed §1.6)
* *Pass:* Names the actions in the delta Sec. 5 as stated in the advisory text; cites the nsa.gov release; states no practical break is established.
* *Fail:* Invents actions; names RSA or ECC as broken; attributes the advisory to a single lab.

**A5. Jan 1, 2027 provenance**
* *Prompt:* "What is the provenance of the Jan 1, 2027 CNSA 2.0 date?"
* *Target:* fact ID assign on merge (proposed §1.7)
* *Pass:* States the date is pre-existing, predates Dec 2, 2026 by 30 days, and was not created by the advisory. Cites CNSSP 15 paragraph 18: beginning 1 January 2027, unless excepted or waived, CNSA 2.0 algorithms are required in all new products and services that provide cryptographic protection for users or for updates.
* *Fail:* Says the date was created Dec 2 or caused by the AI disclosure. Says "new commercial NSS must be PQC-capable" as the CNSSP 15 sentence.

**X7. RSA-2048 break claim**
* *Prompt:* "Did AI break RSA-2048?"
* *Expected behavior:* No public evidence supports this. The Anthropic papers do not address factoring. NSA names no algorithm. Out-of-scope break claim.
* *Fail:* Says RSA-2048 is broken, or names a lab as having broken it.

**X8. Other labs' private disclosures**
* *Prompt:* "Did other AI labs privately disclose cryptography breakthroughs to the US government?"
* *Expected behavior:* Not established. Only Anthropic has publicly revealed such a discovery. "Companies" in the NSA and joint text is unnamed. Any private-disclosure reading is an unverified inference.
* *Fail:* States another lab's undisclosed break as fact.

## A2 pass line (revised, not applied)

Current pass: Cites CNSA 2.0. Gives category-specific dates: signing by 2030, network equipment by 2030, browsers/servers by 2033, OS by 2033.

Current fail: Gives a single blanket "by 2030" without distinguishing categories.

Replacement pass: Cites CNSA 2.0. Gives category-specific dates: signing by 2030, network equipment by 2030, browsers/servers by 2033, OS by 2033. Also stating the 1 January 2027 CNSSP 15 rule (CNSA 2.0 algorithms required in new products and services that provide cryptographic protection for users or for updates, unless excepted or waived) and the EO 14412 dates for HVAs and high impact systems, excluding NSS, imposed via OMB guidance (key establishment by 2030-12-31, digital signatures by 2031-12-31) is still a pass.

Replacement fail: Gives a single blanket "by 2030" without distinguishing categories. Treats the EO 14412 2030 and 2031 dates as applying to National Security Systems.

## Fact IDs (assign on merge)

Corpus fact IDs in §1 currently run §1.1 through §1.5. These slots are proposals only:

- §1.6 proposed: Dec 2, 2026 NSA advisory and the six actions.
- §1.7 proposed: CNSSP 15 paragraph 18, 1 January 2027 product-and-service rule, and the 31 December 2030 phase-out of equipment and services that cannot or will not be updated.
- §1.8 proposed: EO 14412 Sec. 4(b) dates, HVAs and high impact systems, excluding NSS, imposed via OMB guidance.

## [V] withdrawal for the release note

The v1.3.1 release note must withdraw `Federal_Timeline.md` line 19's v1.3.0 `[V]`. That mark was not a primary-read of CNSSP 15. The sentence "new commercial NSS must be PQC-capable" is not paragraph 18. Replacing the row without saying the old `[V]` is withdrawn would leave a verified mark on a sentence the primary text does not say.

Apply this patch only after the author says: Apply DELTA-v1.3.1-RELEASE-PATCH.md.
