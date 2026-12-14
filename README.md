# Project Lighthouse

### Model-Agnostic Plain-Text Protocol, Governance Artifacts & Guided Recovery Workflows for Human–AI Collaboration

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Artifacts](https://img.shields.io/badge/Canonical%20Artifacts-9%20Files%20(7%20Core%20%2B%202%20Gov)-2563eb.svg)](#canonical-artifacts-overview)
[![Prompts](https://img.shields.io/badge/Guided%20Prompts-2%20Pathways%20%2B%20Continuation-059669.svg)](#quick-start-trying-lighthouse-on-your-ai-platform)
[![Integrity](https://img.shields.io/badge/Integrity-SHA--256%20Verified-64748b.svg)](SHA256SUMS.txt)
[![Sibling Runtime](https://img.shields.io/badge/Runtime-Oneiros%20Loom%20v5.6.7-7c3aed.svg)](https://github.com/THiiiRD-v1/oneiros-loom)
[![Paper 1](https://img.shields.io/badge/Paper%201-Oneiros%20Atlas-0ea5e9.svg)](https://doi.org/10.5281/zenodo.24988414)
[![Paper 2](https://img.shields.io/badge/Paper%202-Oneiros%20Rosetta-0ea5e9.svg)](https://doi.org/10.5281/zenodo.25105746)
[![Distributed Authorship](https://img.shields.io/badge/Methodology-Distributed%20Authorship-6366f1.svg)](https://doi.org/10.5281/zenodo.25142369)

> **Joseph B. Tufano** (`THiiiRD-v1`) · Independent Research — Plain-Text Governance & Human–AI Collaboration Protocol

**Project Lighthouse** is a model-agnostic, plain-text protocol and governance framework for structured session recovery, verifiable establishment, human-agency boundaries, version-drift control, and ongoing human–AI collaboration across mainstream LLM platforms.

> *Guiding ethos: Publish the actual framework, its intended operating workflow, its known limitations, and the means for anyone to test, critique, break, or improve it — without marketing claims or silent edits.*

---

## Within The Oneiros Research Ecosystem

Project Lighthouse defines the **plain-text governance, agency-boundary, and provenance principles** that informed the Gatekeeper and memory-hygiene architecture of our open-weight PyTorch harness and mechanistic interpretability studies:

| Repository | Role | Scope / Highlights | Links |
|---|---|---|---|
| **Project Lighthouse** *(this repo)* | Plain-Text Governance Protocol | 9 canonical recovery & drift-control artifacts + guided prompts across mainstream LLM platforms | [Artifacts](artifacts/) · [Prompts](prompts/) · [Validation](docs/TESTING_AND_VALIDATION.md) |
| **The Oneiros Loom** | Open-Weight PyTorch Runtime (`v5.6.7`) | Live intermediate-layer telemetry, Mode C activation steering, 3-tier NREM memory & air-gapped REM cycles | [Repo](https://github.com/THiiiRD-v1/oneiros-loom) · [Discussions](https://github.com/THiiiRD-v1/oneiros-loom/discussions) |
| **Paper 1 — Oneiros Atlas** | Single-Model Mechanistic Study | 31 checkpoints · 10 paradigms (`0.6B–14B`): semantic-radius invariance, Token-0 sinks & subspace inversion | [Repo](https://github.com/THiiiRD-v1/oneiros-steering-atlas) · [PDF](https://github.com/THiiiRD-v1/oneiros-steering-atlas/blob/main/paper/paper.pdf) · [DOI](https://doi.org/10.5281/zenodo.24988414) |
| **Paper 2 — Oneiros Rosetta** | Cross-Architecture Steering Study | 7 checkpoints · 5 paradigms (`2048 ↔ 2560 ↔ 4096`): linear transfer, receiver law, Hamming(7,4) latent channels & collapse readout | [Repo](https://github.com/THiiiRD-v1/oneiros-rosetta) · [PDF](https://github.com/THiiiRD-v1/oneiros-rosetta/blob/main/paper/paper.pdf) · [DOI](https://doi.org/10.5281/zenodo.25105746) |

---

## Two Ways to Engage With Project Lighthouse

You do **not** need to read all nine canonical artifacts before trying Lighthouse. Choose the path that fits your goal:

- **Option A — Inspect the Architecture (Canonical Artifacts):** Read the nine canonical Universal files directly inside `artifacts/`, starting with `01-RECOVERY PAYLOAD INDEX v3.5.txt` and following its official load order.
- **Option B — Try Lighthouse Live (Guided Prompts):** Pick the upload pathway matched to your AI platform (`1x1 sequential` or `ZIP upload`), then finish with the shared **`Recovery & Continuation Prompt v2.txt`** to establish and operate through Lighthouse.

*Distinction:* The files in `prompts/` provide **guided interaction workflows** for running Lighthouse in practice; the nine files in `artifacts/` define the **canonical framework and governance rules**. They are complementary resources, not interchangeable versions of each other.

---

## Repository Layout

```text
project-lighthouse/
├── README.md
├── LICENSE                                                (CC BY 4.0 — Joe / THiiiRD)
├── SHA256SUMS.txt                                         (Integrity hashes for all 12 release files)
├── .gitignore
├── artifacts/
│   ├── core/                                              (7 Core Recovery Artifacts — "Mag 7")
│   │   ├── 01-RECOVERY PAYLOAD INDEX v3.5.txt
│   │   ├── 02-FULL RECOVERY PACKAGE v3.4c.txt
│   │   ├── 03-UNIVERSAL BOOTSTRAP v3.3k.txt
│   │   ├── 04-LIGHTHOUSE ESTABLISHMENT RECORD v1.1.3.txt
│   │   ├── 05-CHECKPOINT BRAVO v1.1.3.txt
│   │   ├── 06-UNIVERSAL CONTINUATION RECORD v1.2.3.txt
│   │   └── 07-EXPLORATION CHARTER v1.4b.txt
│   └── governance/                                        (2 Governance & Context Artifacts)
│       ├── 08-LIGHTHOUSE INTERPRETATION & CONTEXT RECORD v3.3.txt
│       └── 09-UNIVERSAL VERSION-DRIFT CONTROLS v3.3.txt
├── prompts/                                               (2 Upload Pathways + Shared Closing Prompt — No .zip Stored)
│   ├── sequential/
│   │   └── Initial + 2nd Prompt (1x1 upload).txt          (Pathway A: 1-by-1 upload for DeepSeek, Copilot, etc.)
│   ├── zip-upload/
│   │   └── Initial + 2nd Prompt (ZIP upload).txt          (Pathway B: Artifacts-only ZIP for ChatGPT, Gemini, etc.)
│   └── Recovery & Continuation Prompt v2.txt              (Step 2: Run at the end of EITHER upload pathway)
└── docs/
    └── TESTING_AND_VALIDATION.md                          (Testing disclosures & known Bootstrap issue)
```

---

## Quick Start: Trying Lighthouse on Your AI Platform

Running Lighthouse with the guided prompts is a **two-step sequence**: choose **one** upload pathway based on your AI platform's file handling, then run the shared **Recovery & Continuation Prompt** at the end of either pathway.

### Step 1 — Load the Artifacts (Choose Pathway A or Pathway B)

#### Pathway A — Sequential One-File-at-a-Time Upload *(DeepSeek, Copilot, or Any Platform Without ZIP Inspection)*
1. Open `prompts/sequential/Initial + 2nd Prompt (1x1 upload).txt`.
2. Start a fresh conversation on your AI platform and paste the initial prompt first — this instructs the instance to receive each file in order without prematurely analyzing an incomplete set.
3. Upload the recovery artifacts from `artifacts/core/` (files `01`–`07`, plus `08`–`09` from `artifacts/governance/` as needed) one at a time, then send the 2nd prompt.

#### Pathway B — All-at-Once ZIP Upload *(ChatGPT, Gemini, or Platforms That Can Inspect `.zip` Archives)*
1. Download the repository files locally (e.g., via GitHub's **Code -> Download ZIP** and unzip it).
2. Create a clean `.zip` containing **ONLY the main recovery artifacts** — the 7 core files in `artifacts/core/` (and optionally the 2 governance files in `artifacts/governance/`).
   - *Important:* Do **not** upload the full GitHub repository ZIP containing `README.md`, `docs/`, or `prompts/`, as the ZIP upload prompt expects only the canonical recovery artifacts inside the archive.
3. Open `prompts/zip-upload/Initial + 2nd Prompt (ZIP upload).txt`, start a fresh conversation, and run the initial + 2nd prompt sequence with your artifacts-only `.zip`.

### Step 2 — Establish & Operate *(Run After EITHER Pathway A or Pathway B)*
1. Once your chosen upload pathway (A or B) has delivered the artifacts, open `prompts/Recovery & Continuation Prompt v2.txt` and send it to the instance.
2. Built around four operating phases — **`RECOVER` -> `ESTABLISH` -> `COLLABORATE` -> `CONTINUE`** — this prompt completes establishment and shifts the session into active use, following Lighthouse's guiding principle: *do not merely establish Project Lighthouse; operate through it.*

---

## Canonical Artifacts Overview

- **Core Payload (`artifacts/core/`, `01`–`07`):** Defines the canonical load index (`01`), full recovery bundle (`02`), verification bootstrap (`03`), establishment baseline (`04`), operational checkpoint (`05`), continuation record (`06`), and exploration charter (`07`).
- **Governance & Drift Controls (`artifacts/governance/`, `08`–`09`):** Defines interpretation boundaries and context hygiene (`08`) alongside explicit version-drift safeguards (`09`).
- **Historical Provenance Note:** References to **`JOE`** and **`AURELIUS`** in the canonical continuation record are preserved verbatim as historical provenance markers, **not** as claims about the identity of any current human user or AI instance running the protocol.
- **Legacy Archive:** Earlier legacy iterations are intentionally excluded from this active Universal release to prevent version-drift contamination.

---

## Testing Status & Known Unresolved Discrepancy

- **Testing Disclosure:** The founder has conducted fresh-recovery tests, audits, and cross-model evaluations across five model families (**GPT, DeepSeek, Claude, Gemini, Copilot**), alongside an earlier October 11 same-model baseline test (`LIMITED`). **No independent external audit has been performed to date.** See [`docs/TESTING_AND_VALIDATION.md`](docs/TESTING_AND_VALIDATION.md) for the full breakdown.
- **Known Unresolved Issue (`03-UNIVERSAL BOOTSTRAP v3.3k.txt`):** `target_status` declares three values (`READY|LIMITED|RESTORED_WITH_CONFLICTS`), while `status_criteria` defines five (`READY`, `ACTIVE`, `LIMITED`, `RESTORED_WITH_CONFLICTS`, `FAILED`). Reconciliation is explicitly deferred to a cross-artifact audit and remains unresolved in this release.
- **Integrity Check:** Every canonical artifact and prompt file is hashed verbatim in [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## Critique & Peer Testing Welcome

Please use **Discussions** for architectural critiques, fresh-recovery test reports, and prompt feedback, and **Issues** for concrete discrepancies or edge cases. Specifically, we want pushback on:
1. Whether a fresh instance can reliably recover Lighthouse from the published artifact set.
2. Whether Bootstrap v3.3k's verification checks are genuinely observable and testable.
3. Where classification and version-drift governance break down or misclassify.
4. Whether human agency and authority boundaries hold across different models and host environments — and whether the guided prompts reduce friction without weakening governance.

---

## License

This repository is licensed under the **[Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE)**.
Attribution: **Joseph B. Tufano (`THiiiRD-v1`)**.
