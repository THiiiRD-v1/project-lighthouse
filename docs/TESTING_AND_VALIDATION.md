# Testing, Validation & Known Discrepancies

This document separates verified facts, founder-conducted evaluations, known unresolved protocol issues, and testing that has **not** yet been performed on **Project Lighthouse**.

> *Publishing principle: We are not claiming that Project Lighthouse is universally reliable, that its behavioral boundaries are technically enforced by any host platform, or that founder testing establishes general model behavior.*

---

## 1. Founder-Conducted Fresh-Recovery Tests & Audits

The project founder (**Joe / THiiiRD**) has personally conducted fresh-conversation recovery tests and protocol audits against the current nine-artifact Universal release (`artifacts/core/` + `artifacts/governance/`).

* **Scope:** High-level disclosure only in this initial release. Full checkpoint records and session logs are planned for future publication once audited for provenance and privacy.
* **Classification:** Founder-conducted evaluation — **not** an independent external audit.

---

## 2. Founder-Conducted Cross-Model Evaluations (Five Model Families)

Project Lighthouse has been tested by the founder across five mainstream AI model families:

* **GPT**
* **DeepSeek**
* **Claude**
* **Gemini**
* **Copilot**

These tests highlighted practical interface differences across host platforms — notably that some environments (e.g., ChatGPT, Gemini) can inspect uploaded `.zip` archives directly, while others (e.g., DeepSeek, Copilot) require sequential one-file-at-a-time uploads. Both upload prompt pathways are included in `prompts/` to account for this difference, followed by the shared `Recovery & Continuation Prompt v2.txt`.

* **Classification:** Founder-conducted cross-model evaluation — **not** an independent external audit, and no universal cross-model pass rate is claimed.

---

## 3. Earlier Same-Model Baseline Record (October 11)

An earlier documented founder test record exists from **October 11** on **GPT-6**, conducted using the **Magnificent 7** core artifacts, **Prompt Set v3**, and **LICR v2.0 / v2.1**:

* **Recorded Outcome:** Both recovery runs were classified **`LIMITED`**.
* **Classification:** Same-model founder test on an earlier artifact/LICR configuration — **not** an independent audit and not a test of the current `v3.3` governance artifacts.

---

## 4. Known Unresolved Discrepancy (`03-UNIVERSAL BOOTSTRAP v3.3k.txt`)

The canonical artifacts are published verbatim without silent edits. The following discrepancy in `artifacts/core/03-UNIVERSAL BOOTSTRAP v3.3k.txt` remains **open and unresolved**:

In `03-UNIVERSAL BOOTSTRAP v3.3k.txt`, the top-level declaration specifies:

```text
target_status=READY|LIMITED|RESTORED_WITH_CONFLICTS;
```

However, the `status_criteria` block later defines five statuses:

```text
status_criteria{
READY=foundation_established+required_artifacts_valid+zero_unresolved_conflicts+verification_output_complete+all_required_checks_status_PASS;
ACTIVE=collaboration_underway+current_human_sufficiently_understood+goals_emerging_or_established+useful_work_occurring+relationship_forming;
LIMITED=minor_gaps_detected+safe_provisional_operation;
RESTORED_WITH_CONFLICTS=snapshot_collision_or_version_discrepancy_detected;
FAILED=any_FAILED_condition_applies;
};
```

**Discrepancy:** `ACTIVE` and `FAILED` appear in `status_criteria` but are absent from the declared `target_status` list.

Bootstrap v3.3k explicitly defers this reconciliation to a cross-artifact audit. It remains unresolved and must not be silently harmonized or treated as corrected.

---

## 5. Independent External Evaluations

* **Status:** **None performed to date.**
* External testers, researchers, and skeptics are invited to run fresh-conversation recoveries on any model family and report full results (passes, `LIMITED` outcomes, conflicts, or failures) in **GitHub Discussions** or **Issues**.

---

## 6. Testing & Audits Not Yet Performed

The following remain outstanding:

1. **Independent third-party fresh-recovery evaluations** across diverse models, interfaces, and operators who were not involved in authoring the framework.
2. **Formal cross-artifact reconciliation audit** addressing the `target_status` vs. `status_criteria` mismatch in `03-UNIVERSAL BOOTSTRAP v3.3k.txt`.
3. **Controlled comparative evaluations** testing whether the guided startup prompts (`prompts/`) reduce onboarding friction without weakening canonical governance or verification rigor.
4. **Adversarial boundary stress-testing** evaluating how well human-agency, authority, and version-drift controls hold under conflicting instructions or long-context drift.
5. **Public release of full checkpoint test logs** (planned for subsequent updates).
