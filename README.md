<div align="center">

<pre>
██╗     ███████╗ █████╗ ███╗   ██╗    ██████╗ ██╗   ██╗
██║     ██╔════╝██╔══██╗████╗  ██║    ██╔══██╗╚██╗ ██╔╝
██║     █████╗  ███████║██╔██╗ ██║    ██████╔╝ ╚████╔╝ 
██║     ██╔══╝  ██╔══██║██║╚██╗██║    ██╔══██╗  ╚██╔╝  
███████╗███████╗██║  ██║██║ ╚████║    ██║  ██║   ██║   
╚══════╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝    ╚═╝  ╚═╝   ╚═╝   
</pre>

**Revuz–Yor in Lean 4**

<br/>

[![Lean](https://img.shields.io/badge/Lean-4-5B2C83?style=flat-square&logo=lean&logoColor=white)](https://lean-lang.org)
[![Mathlib](https://img.shields.io/badge/Mathlib-dependency-2E86C1?style=flat-square)](https://github.com/leanprover-community/mathlib4)
[![Status](https://img.shields.io/badge/Status-Chapter%200%20in%20progress-E67E22?style=flat-square)](PROGRESS.md)
[![License](https://img.shields.io/badge/License-MIT-8B949E?style=flat-square)](LICENSE)

<br/>

*Every proof in* Continuous Martingales and Brownian Motion, *formalised in Lean 4 and logged as it lands.*

</div>

<br/>

---

## Installation

<details>
<summary><strong>🧮 Build from Source</strong></summary>
<br/>

Requires [elan](https://github.com/leanprover/elan) (Lean version manager).

```bash
git clone https://github.com/pranava-ba/revuz-yor-lean.git
cd revuz-yor-lean
lake update
lake exe cache get
lake build
```

</details>

---

## Quick Start

| Step | Action |
|------|--------|
| 1 | Pick a result from the chapter list in [`PROGRESS.md`](PROGRESS.md) |
| 2 | State it in `RevuzYor/ChN.lean`, tagged with its book number |
| 3 | Prove it (no `sorry`), reusing Mathlib wherever possible |
| 4 | Add an entry to [`docs/LOG.md`](docs/LOG.md) and update the table |

---

## Features

<details>
<summary><strong>📚 Coverage</strong></summary>
<br/>

- One Lean module per chapter, Ch. 0 (Preliminaries) through Ch. XIII (Limit Theorems in Distribution)
- Results tagged with the book's own numbering for easy cross-reference
- Goal: all theorems, propositions, lemmas and corollaries with proofs

</details>

<details>
<summary><strong>📝 Proof log</strong></summary>
<br/>

- [`docs/LOG.md`](docs/LOG.md): append-only record per result (status, Lean declaration, Mathlib used, deviations from the book, notes)
- [`PROGRESS.md`](PROGRESS.md): per-chapter status table

</details>

---

## Current Status

Work proceeds in book order, page by page, with small commits on each day of work.

| Chapter | Book pages | State |
|---------|-----------|-------|
| 0. Preliminaries | 1–14 | 🟨 in progress: results inventoried in [`docs/CH0_INVENTORY.md`](docs/CH0_INVENTORY.md); Lean proofs not started |
| I – XIII | 15 onward | ⬜ not started |

Several results in Chapter 0 are stated in the book without proof (e.g. the monotone class theorems (2.1)–(2.4), Prokhorov's criterion (5.4)). The log marks these separately and records whether Mathlib already provides them.

---

## Notes

> The repository contains no text from the book, only Lean statements and proofs plus original commentary. You need your own copy of Revuz & Yor (3rd ed.) to follow along. Chapter modules other than Chapter 0 are still empty stubs.

---

<div align="center">

**pranava-ba** · © 2026

</div>
