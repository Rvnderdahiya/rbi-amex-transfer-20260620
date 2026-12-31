# Tranche 2: Finance Historical Work Handover

## Assignment

You are the independent Finance historical worker. Complete Gazette Ministry of Finance collection and preliminary review for **1999-2024**, covering the **9,318 assigned pending source contexts** in this kit. Deliver accurate seven-column Excel inventories and unchanged publisher-original files, with a separate reconciliation that allows the coordinating agent to verify every source, file and duplicate decision.

The coordinator retains **IRDAI, Home Affairs, other-source exceptions, the current global duplicate-candidate work and final consolidation**. Do not collect Finance 2025-2026 or change existing canonical deliveries. Work on your own branch and return your results for checking before they are merged.

**9,318 is not a confirmed count of missing PDFs or distinct regulations.** It is the number of pending source records. They can result in reused originals, new instruments, new Office exclusions or documented holds.

## Download The Complete Kit

[Download the handover ZIP](./Finance_Handover_20261231.zip)

- Size: **2,640,556 bytes**, approximately 2.64 MB.
- SHA-256: `c7f86df7db0cfdb74ba5a0d57f9b6b9e806fe1fa52768716f1f7d2266e5cd4be`
- Extract into a short, fresh folder and read **START_HERE.md first**.
- Keep the kit unchanged. Put your outputs in a separate sibling folder.
- Run `python verify_handover.py` in the extracted kit. No third-party Python packages are required for this check.

Do not download the entire repository. The kit contains immutable links to specific existing packages when you need to reuse an original.

## Included

- **9,318 assigned pending source records**, with the saved public listing metadata.
- **3,352 previous Office exclusions**, for reference only.
- A **26-year plan**, reconciling 12,670 listing records to the two groups above.
- An **8,120-entry existing-delivery index** and immutable links to **424 public archives**, for cross-batch candidate and reuse checks.
- The exact seven-column inventory specification, approved Finance scope rules and practical examples.
- Source, instrument, original-file, exclusion, hold, update and package return schemas.
- An offline integrity and consistency checker.

The kit contains no copied browser login, session state, raw request headers, private controls or machine-specific paths. Four legacy public fields containing an old local path or session-bound URL are omitted from the portable index and explicitly flagged. Original published workbooks remain accessible through their archive links.

Before bulk collection, confirm normal Gazette access, persistent file storage, approved PDF parsing/rendering and OCR capability, and an approved way to create and reopen XLSX files. Python 3 is needed for the supplied offline checker. Native Excel is useful for the final normal-open test; if unavailable, report that fact rather than claiming the test ran. Reserve space for originals, transfer ZIPs and extraction checks, and monitor it as actual file sizes become known. Do not install unapproved software or work around organizational controls.

## Critical Rules

1. Use the official portal at https://egazette.gov.in/ and its actual returned ministry/date-wise search controls. Search by **Date of Issue of Notification**, one year at a time, 1999-2024. Do not use old session URLs or fabricate original-PDF links from row numbers.
2. Finance exclusions are **Office field/Office heading only**, including the approved historical CBEC name. A subject or body reference alone is not an Office exclusion. Retain CSL/unknown Office under the literal rule with its limitation documented when no excluded Office heading is established.
3. Do not transfer IRDAI, RBI or Home Affairs keyword rules to Finance.
4. Follow through any detail/viewer page to the actual publisher-original file. Do not rename HTML as PDF, print a substitute or repair an original.
5. Use the notice's own date, preserve all original components and languages, and explain specific discrepancies. Missing pages and unreadable operative content remain held.
6. Use only the seven requested visible inventory columns. Keep uncertainty, source URLs and component locators in appropriate Notes. AEBC relevance is preliminary; do not certify final legal applicability or current force.
7. De-duplicate using original hashes and instrument identity/content, not title similarity alone. Reuse verified existing originals and preserve different-byte language/version evidence. Do not overwrite existing entries.
8. Return every assigned seed ID exactly once in the source reconciliation. A held or not-refound record is not a delivered PDF. Keep counts of source occurrences, instruments, originals and updates separate.

## Working And Handback

Start with a 20-record pilot and send the coordinator the inventory, originals and reconciliation. Continue safe collection while it is checked; do not stop after every subsequent batch.

Use your own branch, for example `tranche2-finance-agent-b-20261231`, based on this handover branch. Do not push to `india-lrr-tranche2-20261106`. Publishing requires your own authorized repository access. Without it, continue working and return verified packages to the coordinator rather than copying credentials or publishing elsewhere.

Team ZIPs contain **only Inventory.xlsx and the unchanged originals**. Validation/reconciliation files are separate. Target convenient small ZIPs without splitting or rewriting an individual PDF. Verify each public download and every archive member before calling a package delivered or deleting redundant staging copies.

Return the branch/commit and package links, all requested reconciliation files, year-by-year totals and specific unresolved items. The coordinator will reconcile against the original assignment, verify the files and workbooks, review critical scope/identity examples and check later publications before final consolidation.

## Starting Snapshot And Limits

- Existing delivery snapshot: `f5ad52ec7a6c56fb50cc98b8c78a498c0e3b93d3`.
- [Existing delivery branch](https://github.com/Rvnderdahiya/rbi-amex-transfer-20260620/tree/india-lrr-tranche2-20261106).
- **No live Gazette availability guarantee:** the handover's independent web-tool visit could not reach the portal. Check normal browser access and one real original before scaling. Respect certificate/access warnings and rate limits; record failures instead of inventing completion.
- The kit was tested offline after fresh extraction using another Python runtime, with negative corruption/count/path tests. One existing original was also retrieved and verified using only its kit index and public GitHub archive.
- These tests do not certify the contents of undownloaded documents, whole-tranche completion, global de-duplication, or final AEBC applicability.
