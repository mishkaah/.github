# Public AI Safety Principles

**English** · [العربية](./ai-governance.ar.md)

> [Organization Overview](../README.md) · [Data Accuracy & Protection](./data-accuracy-and-protection.md) · [Brand Assets](https://github.com/mishkaah/brand)

---

## Core Stance

Mishkaah protects sacred texts and classical Islamic scholarship through strict boundary controls around automated tools — both in **reader-facing search** and in **editorial preparation**. Technology may assist scholars and readers with retrieval, structural verification, and discovery, but it may **never** replace scholarly authority, generate religious rulings, or touch sacred wording unchecked.

---

## 1. Reader-Facing Retrieval-Only AI Search

- **Discovery Only, Never Generation**: AI-assisted search inside Mishkaah is strictly **Retrieval-Only AI Search** — it helps users find authentic primary sources, concepts, and exact bibliographic citations across the verified library.
- **Zero Generated Answers or Fatwas**: Mishkaah provides **no conversational AI chat** and **never** synthesizes religious answers, paraphrases rulings, or issues fatwas. Every search result displays verbatim vocalized primary witnesses with explicit edition citations.

---

## 2. Editorial AI Safety Principles (Two-Level Governance)

### A. Zero Generative Authoring of Sacred Texts
- **No Text Generation**: Automated models are strictly prohibited from authoring, completing, summarizing, or paraphrasing primary religious texts (Holy Quran, Hadith, Tafseer, Adhkar, or classical primers).
- **No Diacritic Guessing**: Vowel marks (*tashkeel*) may never be guessed or auto-completed without an accredited printed witness.
- **No Fabricated Citations or Gradings**: Hadith authenticity gradings (*hukm*), transmission chains (*asanid*), and bibliographic coordinates (publisher, editor, volume, page) must come directly from accredited single-edition sources — never assumed and never drawn from model weights.

### B. Closed-World Deterministic Filters (Level 1 Guardrails)
Where optional scripts or constrained assistive tools support Level 1 editorial preparation (such as read-only anomaly scanning or closed-world entity-link suggestions), they are bound by deterministic code contracts and explicit per-source / per-property attribution:
- **Closed-World Scope**: Link suggestions may only reference pre-existing, verified entity identifiers; invented identifiers are rejected automatically.
- **Character-for-Character Invariant**: Every proposed annotation must satisfy the deterministic invariant check before it can even be previewed for human review:
  ```text
  stripInlineRefs(annotatedText) === originalText
  ```
  Any discrepancy of a single letter, diacritic mark, or space discards the output immediately.
- **Read-Only Advisory Scans**: Anomaly scanners highlight potential typesetting slips for a scholar to inspect in the printed book; they never mutate primary Arabic texts automatically.

### C. Mandatory Two-Person Human Review & Provenance Disclosure (Level 2)
- **No Automated Approvals**: AI systems and bots can never act as peer reviewers or approve/merge changes.
- **Universal Two-Person Human Review Rule**: Every contribution (whether drafted manually, via optional scripts, or with constrained assistive tooling) requires explicit per-source and per-property provenance disclosure and independent verification by both an **Adder** and a **Mandatory Independent Human Reviewer** collated directly against the physical printed witness.
- **Quarantine of Unreviewed Seeds**: Any unreviewed or unverified entry stays outside production builds until independent human review completes.
