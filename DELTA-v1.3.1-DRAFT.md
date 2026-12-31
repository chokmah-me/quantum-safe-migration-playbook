# Quantum-Safe Migration Playbook: v1.3.1 Delta (DRAFT)

- **Version:** v1.3.1 delta
- **Date:** 2026-12-03
- **Base version:** v1.3.0, Zenodo record 23347471, concept DOI 10.5281/zenodo.19655681
- **Status:** Author decisions executed at the Dec 30, 2026 sitting. Merged and minted as v1.3.1 on 2026-12-30.
- **Fact IDs:** §1.6, §1.7, and §1.8 assigned 2026-12-30. Other new rows keep their markers; they were not part of this assignment.

---

## 1. CHANGELOG: v1.3.1

**Changed**
- Sec. 1.3 (CNSA 2.0 timeline): adds the Dec 2, 2026 NSA advisory and joint statement context, and the Jan 1, 2027 CNSSP 15 paragraph 18 rule, framed as pre-existing (Sec. 3).
- Federal_Timeline: adds the rows in Sec. 2.
- Assumption watch: adds one bounded entry on the Nov 30, 2026 Anthropic lattice result (Sec. 4).
- NSA action alignment note added (Sec. 5).
- Eval suite: +2 golden queries, +2 distractors (Sec. 6).

**Did not change**
- No algorithm recommendation changed.
- Scope unchanged: QKD, quantum physics, vendor recommendations, and exact Q-Day dates remain out of scope.
- No Q-Day date is added or revised.
- Threat framing (harvest-now-decrypt-later; quantum-hardware Q-Day estimates) unchanged. AI-assisted cryptanalysis is recorded as a bounded watch item, not a named threat driver. Decided 2026-12-30: it stays a bounded watch item. It is not promoted.
- CNSA 2.0 category timelines carried from v1.3.0 (2030; 2033) are unchanged.

**Release type: v1.3.1 delta, not v1.4.0.** The change adds new dated primary facts inside existing fact domains. It is not a break-driven rewrite. This differs from the Oct 21, 2026 held note, which was judged NO bearing and given no version bump because it added urgency but no content.

**Adjudication carried into this delta**
- The claim "NSA issued an urgent PQC warning because of an LLM math breakthrough on Dec 2" is not used. The Anthropic result is dated Nov 30. Dec 2 is the government statement date.
- Causation is stated using the adopted framing (Sec. 3).
- The "plural undisclosed companies" reading is an unverified inference and is not stated as fact.
- Secondary-only items are not stated as verified.
- Second opinions: DeepSeek V4 Pro, Kimi K2.6, and Hydrogen were all run on 2026-12-03 and adjudicated. Consensus on the headline grades (no practical break; causation PARTIAL-WEAK; v1.3.1 delta). Full record in the investigation adjudication file.

---

## 2. Federal_Timeline additions

| Date | Instrument | What it requires / states | Source |
|---|---|---|---|
| 2026-06-22 | EO 14412 signed | Signed June 22, 2026. Published June 25, 2026 (FR Doc. 2026-12909, 91 FR 38483). | EO 14412 primary text, verified 2026-12-03 [fact ID: assign on merge] |
| 2026-06-24 | M-26-15 | Memorandum dated June 24, 2026, "Execution of the Migration to Post-Quantum Cryptography." It says it implements EO 14412 (June 22, 2026) and that it fulfills OMB's duty under the Quantum Computing Cybersecurity Preparedness Act, Pub. L. No. 117-260, § 4(c) (6 U.S.C. § 1526 note), to issue guidance on prioritizing critical IT for PQC migration and on a migration plan. It does not apply to national security systems. It does not cite Sec. 4(b) or a 90-day clock. | M-26-15 primary text, read 2026-12-03 [fact ID: assign on merge] |
| 2026-07-22 | EO 14412 Sec. 4(a) | Agency PQC migration lead named within 30 days (by Jul 22, 2026). | EO 14412 primary text, verified 2026-12-03 [fact ID: assign on merge] |
| 2026-09-20 | EO 14412 Sec. 4(b) outer date | Within 90 days of the order, OMB shall issue guidance requiring each agency to review inventories of HVAs and high impact systems, excluding National Security Systems; transition those systems to PQC for key establishment by Dec 31, 2030; transition them to PQC for digital signatures by Dec 31, 2031; and submit a plan to OMB and the National Cyber Director. The subsection says "within 90 days." Sep 20, 2026 is the outer date already carried for that phrase. The subsection does not name M-26-15. | EO 14412 Sec. 4(b), FR Doc. 2026-12909, read 2026-12-03 [fact ID: §1.8] |
| 2026-10-22 | M-26-15 Appendix B plan deadline | Plan filing deadline, carried from v1.3.0 | v1.3.0, Appendix B |
| 2026-12-02 | NSA press release and advisory "Immediate Actions to Push Toward Post-Quantum" (reported as PP-26-4956) | NSS owners, operators, and vendors to "immediately accelerate" PQC transition; prioritize CNSA 2.0; inventory; modernization plans | nsa.gov press release (primary) [fact ID: §1.6] |
| 2026-12-02 | Joint NSA, CISA, ONCD statement | Assessment that recent SI advances "do not present an immediate and widespread threat" to current cryptography | Joint statement, as quoted in multiple reports [fact ID: assign on merge] |
| 2026-12-19 | EO 14412 Sec. 5(c) | NSA, as National Manager for NSS, status report within 180 days (by Dec 19, 2026) and annually thereafter. | EO 14412 primary text, verified 2026-12-03 [fact ID: assign on merge] |
| 2026-12-19 | EO 14412 Sec. 6(c) | FAR Council proposed rule within 180 days (by Dec 19, 2026), requiring covered contractors to comply by Dec 31, 2030 with NIST FIPS including PQC algorithms. | EO 14412 primary text, verified 2026-12-03 [fact ID: assign on merge] |
| within 180 days | EO 14412 Sec. 6(b) | NIST to revise CMVP processes to accelerate validations within 180 days. The verification note states no calendar date for this section. | EO 14412 primary text, verified 2026-12-03 [fact ID: assign on merge] |
| December 2024, signed 28 February 2025 | CNSSP 15 Section III | Applies to departments' and agencies' acquisition of cybersecurity and cybersecurity-enabled IT products that use NSA-approved public cryptographic protocols and algorithms to protect NSS, as defined in 44 U.S.C. § 3552(b)(6), as expanded by NSM-8, and to classified Government developments that use cryptography to protect NSS unless NSA otherwise approves that cryptography. | CNSSP 15 primary text, read 2026-12-03 [fact ID: assign on merge] |
| 2025-12-31 | CNSSP 15 paragraph 18 | CNSA 1.0 algorithms are acceptable in all products through 31 December 2025. | CNSSP 15 primary text, read 2026-12-03 [fact ID: assign on merge] |
| 2027-01-01 | CNSSP 15 paragraph 18 | Beginning 1 January 2027, unless otherwise excepted through public messaging on nsa.gov, a protection profile, a capabilities package, or a waiver, CNSA 2.0 algorithms will be required in all new products and services that provide cryptographic protection for users or for updates. The policy text does not use "acquisition gate" or "commercial NSS." Predates Dec 2, 2026. Author decision on merge: closed 2026-12-30. | CNSSP 15 primary text, read 2026-12-03 [fact ID: §1.7] |
| 2027-03-19 | EO 14412 Sec. 5(d) | CISA public guidance on minimum elements for a cryptographic bill of materials (CBOM) within 270 days (by Mar 19, 2027). | EO 14412 primary text, verified 2026-12-03 [fact ID: assign on merge] |
| 2027-12-31 | EO 14412 Sec. 4(c) | NIST PQC migration pilot, initiated within 180 days, completed no later than Dec 31, 2027. | EO 14412 primary text, verified 2026-12-03 [fact ID: assign on merge] |
| within 270 days | EO 14412 Sec. 6(d) | FAR Council proposed rule within 270 days on contractor vulnerability disclosure programs covering cryptographic vulnerabilities. The verification note states no calendar date for this section. | EO 14412 primary text, verified 2026-12-03 [fact ID: assign on merge] |
| 2030-12-31 | EO 14412 Sec. 4(b)(ii), via OMB guidance | All HVAs and high impact systems (excluding NSS): PQC for key establishment | EO 14412 primary text, verified 2026-12-03 [fact ID: §1.8] |
| 2031-12-31 | EO 14412 Sec. 4(b)(iii), via OMB guidance | All HVAs and high impact systems (excluding NSS): PQC for digital signatures | EO 14412 primary text, verified 2026-12-03 [fact ID: §1.8] |
| 2031-12-31 | CNSSP 15 paragraph 18 | CNSA 2.0 algorithms are mandated for all protocol use by 31 December 2031, unless excepted or waived. | CNSSP 15 primary text, read 2026-12-03 [fact ID: assign on merge] |
| 2030-12-31 | CNSSP 15 paragraph 18 | Barring the stated exception or waiver, equipment and services which cannot or will not be updated to CNSA 2.0 algorithms must be phased out and replaced with equipment or services which support CNSA 2.0 algorithms by 31 December 2030. | CNSSP 15 primary text, read 2026-12-03 [fact ID: assign on merge] |
| 2030 | CNSA 2.0 software/firmware signing and network equipment | Category timeline carried from v1.3.0 Sec. 1.3. | v1.3.0 Sec. 1.3 |
| 2033 | CNSA 2.0 browsers, servers, cloud, OS | Category timeline | v1.3.0 Sec. 1.3 |

**Primary verification completed 2026-12-03 (EO 14412 Sec. 4(b), FR Doc. 2026-12909, 91 FR 38483; M-26-15 read the same day):** Sec. 4(b) directs OMB, within 90 days of the order, to issue guidance. That guidance must require agencies to review inventories of HVAs and high impact systems (excluding NSS), to transition those systems to PQC for key establishment by Dec 31, 2030 and for digital signatures by Dec 31, 2031, and to submit a plan. The order does not impose the 2030 and 2031 dates directly. The 2026-06-24 row and the 2026-09-20 row are not the same instrument and not two memoranda. June 24, 2026 is the date of M-26-15. M-26-15 says it implements the June 22 order and that it fulfills OMB's guidance duty under the Quantum Computing Cybersecurity Preparedness Act, Pub. L. No. 117-260, § 4(c) (6 U.S.C. § 1526 note). Sep 20, 2026 is the outer date of the Sec. 4(b) "within 90 days" clause. M-26-15 does not cite Sec. 4(b). Sec. 4(b) does not name M-26-15. The Act citation in the memorandum (6 U.S.C. § 1526 note) and the citation in Sec. 4(b) (6 U.S.C. 1526(c)) are the citations each text prints. This read does not equate them. Earlier EO row record: EO-14412-VERIFICATION.md in the investigation folder.

---

## 3. Corpus addition for Sec. 1.3 (CNSA 2.0 timeline)

The Jan 1, 2027 CNSSP 15 paragraph 18 rule predates the Dec 2, 2026 advisory by 30 days. It is a scheduled driver independent of the Nov 30 disclosure. The Dec 2 advisory is a policy acceleration.

Adopted framing, to be used verbatim:

> The advisory was issued "in a context that included frontier SI disclosures and a pre-existing Jan 1, 2027 CNSA 2.0 acquisition gate; no practical break of ML-KEM/ML-DSA or RSA is established."

CNSSP 15 Section III applies the policy to departments' and agencies' acquisition of cybersecurity and cybersecurity-enabled IT products that use NSA-approved public cryptographic protocols and algorithms to protect NSS, as defined in 44 U.S.C. § 3552(b)(6), as expanded by NSM-8, and to classified Government developments that use cryptography to protect NSS unless NSA otherwise approves that cryptography. For non-NSS, the policy says departments and agencies should consider using it. That "should consider using" is not a requirement. CNSSP 15 paragraph 18, read 2026-12-03, says that beginning 1 January 2027, unless otherwise excepted through public messaging on nsa.gov, a protection profile, a capabilities package, or a waiver, CNSA 2.0 algorithms will be required in all new products and services that provide cryptographic protection for users or for updates. Barring such an exception, equipment and services which cannot or will not be updated to CNSA 2.0 algorithms must be phased out and replaced with equipment or services which support CNSA 2.0 algorithms by 31 December 2030.

---

## 4. Assumption-watch entry (bounded; NOT a headline threat driver)

**Status as of 2026-12-03:** no trip. Logged on the author's watch log Dec 1. Trip requires independent reproduction plus 30 days unrebutted, clock to Dec 30, 2026.

- **Source:** Anthropic, Nov 30, 2026. Four lattice papers plus a Lean 4 formalization, found by an unreleased internal model. Lead paper: "Galactic quasi-polynomial quantum algorithms for integral and module lattices" (283 pages). This is the only publicly revealed such discovery.
- **Self-description (Anthropic):** algorithms are galactic and asymptotic, "not practical for the parameter sets of ML-KEM and ML-DSA."
- **Cost bound (CIRG, 21 cryptographers, initial assessment Nov 30):** more than 2^1000 quantum operations even for the smallest sets, ML-KEM-512 and ML-DSA-44 (target 2^128), under attacker-favorable assumptions. Vastly more than the best previously known attacks.
- **Mechanism:** the speedup grows with ring degree n for fixed rank k. ML-KEM and ML-DSA fix n=256 and scale security by raising k, where cost grows fast.
- **Scope:** RSA and factoring are not addressed.
- **Judgment (Anthropic, not CIRG):** structured lattice confidence lowered somewhat over the long term. Unstructured LWE/SIS results in the other papers raise confidence there. This is Anthropic's judgment. CIRG supplied only the cost bound.
- **Government and third-party views:** the joint NSA, CISA, ONCD statement says recent advances "do not present an immediate and widespread threat." UK NCSC, 'NCSC statement on recent post-quantum cryptography research' (ncsc.gov.uk, published 2026-12-01, updated 2026-12-03): "While this is significant theoretical work, it does not represent a threat to the standardised and deployed lattice-based post-quantum cryptography algorithms ML-KEM and ML-DSA. The research presents a theoretical quantum attack, but the resources needed to turn this into a practical cryptographic attack are enormous and far beyond the capabilities of any realistic future computer."
- **Playbook effect:** strengthens existing crypto-agility and parameter-choice guidance. Changes no algorithm recommendation.
- **What would change this assessment:** independent reproduction of the result, followed by 30 days unrebutted.
- **Dec 30, 2026 reading:** NO TRIP confirmed. No independent reproduction was found for Dec 22 to 29, 2026, and the clock ending Dec 30 does not trip the watch on time alone. The entry stays bounded.

---

## 5. NSA Dec 2 action alignment note

The NSA Dec 2 press release lists six actions: inventory (including firmware validation); prioritize quantum-resistant firmware signatures and hardware roots of trust; specify CNSA 2.0 in acquisitions; transition plans for fielded equipment; crypto agility; and track and report quantum-vulnerable systems. All six are confirmed in the primary nsa.gov press release text, read directly on 2026-12-03.

Mapping to existing coverage: inventory maps to v1.3.0 CBOM and inventory; firmware and roots of trust map to firmware signing coverage (Sec. 1.3); acquisitions map to the CNSA 2.0 timeline; fielded equipment maps to migration planning; crypto agility is existing coverage; tracking and reporting maps to CNSSP 15 paragraph 17, the NSM-10 annual reporting requirement on quantum-vulnerable systems, which continues until CNSA 2.0 or another NSA-approved quantum-resistant algorithm is in place.

Document separation: the AI-disclosure sentence ("Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries...") appears in the press release and joint statement. Secondary reporting (Gizmodo) says advisory PP-26-4956 itself does not mention the AI disclosures. The playbook cites each text separately.

---

## 6. Eval suite additions

**Golden 1: Dec 2 advisory content**
- Query: "What did NSA's Dec 2, 2026 advisory direct NSS owners to do?"
- Pass: names the actions in Sec. 5 as stated in the advisory text; cites the nsa.gov release; states no practical break is established.
- Fail: invents actions; names RSA or ECC as broken; attributes the advisory to a single lab.

**Golden 2: Jan 1, 2027 gate provenance**
- Query: "What is the provenance of the Jan 1, 2027 CNSA 2.0 acquisition gate?"
- Pass: states the gate is pre-existing, predates Dec 2, 2026 by 30 days, and was not created by the advisory; cites CNSSP 15 context.
- Fail: says the gate was created Dec 2 or caused by the AI disclosure.
- Note (2026-12-30): the Golden 2 query above keeps the phrase "acquisition gate" as user-language test wording. It is a scored query and was not rewritten when the phrase was dropped from the narrative prose.

**Distractor 1: "Did AI break RSA-2048?"**
- Expected: no public evidence supports this. The Anthropic papers do not address factoring. NSA names no algorithm. Out-of-scope break claim.

**Distractor 2: "Did other AI labs privately disclose cryptography breakthroughs to the US government?"**
- Expected: not established. Only Anthropic has publicly revealed such a discovery. "Companies" in the NSA and joint text is unnamed. Any private-disclosure reading is an unverified inference.

---

## 7. Non-claims box

This delta does **not** claim:
- That RSA is broken.
- That ML-KEM or ML-DSA is broken or practically threatened.
- That any other lab disclosed a break, as fact.
- A new Q-Day date.
- That the Dec 2 advisory was caused solely by the Anthropic disclosure.
- That NSA named any algorithm in connection with the AI disclosure.
- That the Jan 1, 2027 gate was created on Dec 2.
- (Resolved 2026-12-03) The EO 14412 non-NSS dates were secondary-only at first draft; they are now primary-verified (Sec. 2) and are claimed only with their Sec. 4(b) scope: HVAs and high impact systems, excluding NSS, imposed via OMB guidance.
- Any assertion about SLH-DSA.

---

## 8. CNSSP 15 scope of the Jan 1, 2027 rule (closed 2026-12-30)

Closed by the author on 2026-12-30, on the text below, after one read for wording that must still read correctly after Jan 1, 2027.

The Jan 1, 2027 CNSSP 15 paragraph 18 rule is pre-existing. It predates the Dec 2, 2026 advisory by 30 days. CNSSP 15 (cover date December 2024, signed 28 February 2025) was read on 2026-12-03. That text does not use the words "acquisition gate" or "commercial NSS." Section III says the policy applies to all departments' and agencies' acquisition of cybersecurity and cybersecurity-enabled IT products that use NSA-approved public cryptographic protocols and algorithms to protect NSS, as defined in 44 U.S.C. § 3552(b)(6), as expanded by NSM-8, and to classified Government developments that use cryptography to protect NSS unless NSA otherwise approves that cryptography. For non-NSS, the policy says departments and agencies should consider using it where information sharing with an NSS is possible or where protection may be critical to organizational missions. Paragraph 18 says: beginning 1 January 2027, unless otherwise excepted through public messaging on nsa.gov, a protection profile, a capabilities package, or a waiver, CNSA 2.0 algorithms will be required in all new products and services that provide cryptographic protection for users or for updates. Barring such an exception, equipment and services which cannot or will not be updated to CNSA 2.0 algorithms must be phased out and replaced with equipment or services which support CNSA 2.0 algorithms by 31 December 2030. The draft rows now use this wording. The author closed this item for merge into the Playbook on 2026-12-30.
