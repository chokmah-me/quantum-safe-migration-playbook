# Quantum-Safe Migration Playbook: v1.3.2 Delta

- **Version:** v1.3.2 delta
- **Date:** 2026-12-30 (fact assigned); minted 2026-12-31
- **Base version:** v1.3.1, Zenodo record 25819071, concept DOI 10.5281/zenodo.19655681
- **Status:** Author decisions executed. Merged and minted as v1.3.2 on 2026-12-31.
- **Fact IDs:** §1.9 assigned 2026-12-30.

---

## 1. CHANGELOG: v1.3.2

**Changed**
- Corpus §1: adds §1.9, the Dec 30, 2026 USG Follow-Up Joint Statement on Post Quantum Cryptography (ODNI, ONCD, NSA, CISA, NIST), carried as a government-view fact. Its named algorithm triage (DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography most vulnerable, to be mitigated immediately; prime-field elliptic curves other than P-384 or P-521 to be transitioned quickly) is recorded as the statement's position, not adopted as the playbook's own guidance. The §5 and §6 grading review is a v1.4 item.
- Federal_Timeline: adds the 2026-12-30 row; ship line updated to v1.3.2.
- Eval suite: +1 golden query (A6, unscored). Pass bar unchanged.
- CITATION.cff: fact-ID count corrected to 46 (was 42, stale since v1.3.0); author given-names corrected to Daniyel Yaacov.
- Ship lines updated: Federal_Timeline.md, AI_USE_STATEMENT.md, AGENTS.md. Filer_Checklist.md and Plan_Template.md ship lines left at v1.3.0 by decision: they are the provenance of the v1.3.0 filing-layer documents.
- ZENODO.md: related-identifiers table now carries the four cites relations (FIPS 203, 204, 205, RFC 9846) that the live record holds.
- New snapshot zenodo-v1.3.2-metadata.json, built from the published v1.3.1 record, not from any pre-mint draft.

**Did not change**
- No algorithm recommendation changed.
- Scope unchanged. AI-assisted cryptanalysis stays a bounded watch item, not a named threat driver (decided 2026-12-30, unchanged).
- Causation grade PARTIAL-WEAK and the adopted sentence are unchanged; the DELTA-v1.3.1 files are untouched.
- LICENSE stays CC-BY-SA-4.0 in the tree; the Zenodo record stays CC BY 4.0.

**Release type: v1.3.2 fast-follow, not v1.4.0.** One dated primary fact inside an existing fact domain, plus release hygiene the v1.3.1 cycle exposed. The four Dec 2 advisory gaps and the §5/§6 triage grading review remain v1.4 material.
