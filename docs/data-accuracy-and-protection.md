# Data Accuracy, Source Trust & Text Protection

**English** · [العربية](./data-accuracy-and-protection.ar.md)

> [Organization Overview](../README.md) · [AI Safety Principles](./ai-governance.md) · [Brand Assets](https://github.com/mishkaah/brand)

---

## 1. Mission & Clean Baseline

Mishkaah is an **offline-first unified Islamic library** built to preserve and present foundational Islamic texts with rigorous scholarly fidelity. We do not author, synthesize, or paraphrase religious content, and no automated model is permitted to alter or invent sacred wording, chains of transmission (*asanid*), or scholarly rulings.

Our current verified baseline enforces four non-negotiable guarantees:
- **40 Verified Single-Edition Public-Domain & Open Sources**: Every active source maps `1:1` to a single critical printed edition or public archival witness — never a hybrid or blended edition.
- **Zero Copyrighted Modern Editions**: Commercial or copyright-encumbered modern dictionaries and translations are strictly excluded.
- **Zero Assumed Hadith Gradings**: Synthetic or unattributed authenticity grades (*hukm*) are rejected; any scholar grading requires explicit per-property source provenance.
- **Separated GPL-3.0 Quran Morphology**: Morphological and syntactic word annotations licensed under GPL-3.0 reside strictly in isolated companion files so sacred Quranic text remains pure *Waqf*.

---

## 2. Strict 5-Point Trusted Source Criteria

Every primary text, commentary, lexicon, or biographical entry must trace to a source that satisfies all five qualification criteria:

1. **Tangible & Publicly Accessible Medium**: The work must exist as a circulated printed book or critical scholarly edition (*Tahqiq*), or in a recognized public institutional digital archive open to independent inspection. Oral attributions and private claims are inadmissible.
2. **Complete Bibliographic Coordinates**: Every entry records the canonical title, author, critical editor (*Muhaqqiq*), publisher, publication year, and exact volume/page or stable archive reference.
3. **Immutability & Permanence**: Sources must be physically fixed or permanently archived. Mutable blogs, social media posts, and unarchived web pages that can be silently edited or deleted are strictly rejected.
4. **Scholarly Consensus & Accreditation**: New editions and contemporary works are admitted only after deliberate scholarly evaluation and consensus; flawed or misprinted editions are deprecated and replaced.
5. **Traceable Provenance & Clear Standing**: Licensing or public-domain status and direct witness provenance are documented before any text unit enters verified production builds.

---

## 3. Two-Level Governance (Drafting + Two-Person Human Review)

Quality and authenticity are governed across two distinct levels:

- **Level 1 — Drafting & Explicit Attribution (Flexible Preparation, Strict Provenance)**:
  Work may be drafted using **optional deterministic ingestion scripts**, **constrained AI-assisted tooling**, or **manual scholarly entry**. Regardless of method, every submission must declare explicit **per-source** attribution (`1` source identifier = `1` physical edition) and **per-property** provenance (`field_provenance` / `field_sources`) linking each dataset field (e.g. Arabic *matn*, *tashkeel*, *sanad*, commentary, or scholar grading) to its exact witness.
- **Level 2 — Mandatory Two-Person Human Review (`Adder != Independent Human Reviewer`)**:
  Automated checks verify structure, invariants, and cryptographic seals, while scholarly accuracy is enforced by human accountability. Every source qualification, text addition, or correction requires two distinct human participants — the **Adder** who prepares the change and a **Mandatory Independent Human Reviewer** who collates it against the accredited printed witness. No contributor may approve their own submission, and no bot or AI system may act as a reviewer.

---

## 4. The 11 Scholarly Contribution & Review Processes

All scholarly additions, audits, and revisions follow 11 structured, scope-locked processes:

1. **Verified Discrepancy Reporting**: Readers and scholars submit errata backed by exact printed-edition or archive coordinates; unsubstantiated reports are closed immediately.
2. **Source Qualification & Revocation**: Proposing accredited critical editions or deprecating/replacing flawed editions against the 5-point source criteria.
3. **Dual-Human Source Audits**: Verifying bibliographic coordinates, edition purity, open-license standing, and live public witness links (`reviewed_by != approved_by`) before a source's texts can ship to production.
4. **Primary Text Ingestion**: Adding complete verified classical works (Hadith, Tafseer, Asbab al-Nuzul, Scientific Mutun, Shuruh, Adhkar, and Lexicons) with full vocalization and per-property provenance.
5. **Scoped Batch Collation & Complete Revision**: Focused collation of existing chapters or collections word-for-word and diacritic-for-diacritic against physical printed witnesses.
6. **Targeted Text & Tashkeel Remediation**: Correcting individual orthographic or diacritic slips while preserving exact Arabic character invariants.
7. **Entity & Knowledge-Graph Linking**: Registering canonical historical identities, places, groups, events, terms, and objects and adding non-destructive inline links.
8. **Stand-Off Translation Overlays**: Adding or reviewing decoupled language translations linked strictly by immutable canonical identifiers without touching base Arabic files.
9. **Sacred Quran Seals, Multi-Qira'at & Companion Mushaf Layouts**: Protecting 8 Mutawatir Riwayat with per-Surah/per-Ayah SHA-256 digests (`0` PUA characters), verifying mathematical word-bijection Mushaf layouts (`11` layouts) and cross-Riwayah alignment maps (`7` maps), and keeping GPL-3.0 Quran morphology isolated.
10. **Scholarly Deliberation & Reviewer Onboarding**: Reaching academic consensus on edition variants or narrator disambiguation and completing paired onboarding collation drills.
11. **Governance, Verification Rules & Documentation Reviews**: Independent human review of public standards, schema rules, deterministic verifiers, and contributor guides.

---

## 5. 5-Layer External Trust & Digital Sanad Architecture

To make textual authenticity verifiable by any scholar or reader outside Mishkaah, trust is structured across five transparent layers:

### Layer 1: Direct Printed Page Witness + Archive Link
Every record binds directly to its accredited printed edition (publisher, editor, volume, and page) and, where available, a stable public digital archive link so anyone can open the physical or archived page and compare word for word.

### Layer 2: Honest 4-Tier Maturity Badges
Every text and source carries an honest verification tier rather than masking unreviewed material as finished:

| Tier | Meaning | Production Build Inclusion |
| :--- | :--- | :--- |
| **Tier 1 — Cryptographically Sealed** | Sacred Quranic text across 8 Mutawatir Riwayat locked by immutable SHA-256 digests | **Included** |
| **Tier 2 — Dual-Verified Edition** | Source and text collated and approved under Two-Level Governance (`Adder != Reviewer`) | **Included** |
| **Tier 3 — Under Scholarly Review** | Seeded or undergoing active collation; awaiting independent human sign-off | **Excluded** |
| **Tier 4 — Quarantined / Untrusted** | Unverified, copyrighted, assumed, or flagged for source replacement | **Strictly Excluded** |

Quarantined, unverified, and untrusted data is **never** shipped in production builds.

### Layer 3: Immutable Two-Person Audit Trail
Every accepted change preserves permanent attribution for both the Adder and the Independent Human Reviewer in version history, ensuring clear chain-of-custody (*Sanad*) accountability from printed edition to published release.

### Layer 4: Cryptographic SHA-256 Ratchet Seals & Open Verifier
- **Holy Quran Protection**: Anchored by the King Fahd Complex Uthmani Hafs recension (`114` Surahs, `6,236` Ayahs, `77,429` Words) alongside `7` additional sealed Mutawatir Riwayat (`912` total Surah files, `49,774` Ayahs, `619,476` Words, `0` PUA characters). Each Surah is sealed with dual SHA-256 checksums (fully vocalized Uthmani text and unvocalized text). Altering a single letter or diacritic (*harakah*) fails verification immediately.
- **Non-Destructive Cross-Linking**: Inline entity links never alter underlying Arabic letters or diacritics:
  ```text
  stripInlineRefs(annotatedText) === originalText
  ```
- **Monotonic Ratchet Seals & Open Verifier**: Verified records are sealed with cryptographic SHA-256 ratchet digests audited by an open, reproducible verifier that includes built-in tamper-detection checks.

### Layer 5: Public Printed-Proof Errata Process
Any scholar or reader who spots a discrepancy may submit an erratum backed by direct printed-edition proof (title, editor, publisher, volume, and page, or permanent institutional archive witness). Claims lacking verifiable printed proof are closed without modifying the text, and valid errata proceed through Level 2 Two-Person Human Review.
