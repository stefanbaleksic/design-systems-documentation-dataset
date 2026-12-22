# Coding documentation: Design Systems Documentation Dataset

This folder documents how a sample of this dataset was coded independently by four coders (two human, two AI), reviewed by one independent human reviewer, and how disagreements were resolved. It belongs to the master thesis "Dizajn sistem kao softverski artefakt" (S. B. Aleksić, 2027).

The protocol documents and forms are in Serbian, the language in which they were used. They are published as they were used; nothing was translated or rewritten.

## What was coded

- Items: A1–A6 (system), B1–B8 (component)
- Units: 5 systems and 50 component pages (text snapshots)
- Protocol: codebook v1.7, locked 12 Dec 2026; the codebook was not changed after locking
- Coders: Koder A and Koder B (human), ChatGPT (model gpt-6.2-sol via OpenAI Codex CLI 0.177.1, medium reasoning) and Qwen 3.6 (35b) (local, Ollama, temperature 0, seed 42, context 32,768 tokens)
- Reviewer: one independent human reviewer (Recenzent)
- Disagreement resolution: conversation (date, duration and note-taker were not recorded)

People are identified by role only (Koder A, Koder B, Recenzent). The assignment keys that link form rows to coders are not published.

## Files

| Path | Content |
|---|---|
| `forms/Obrazac_Koder_A.xlsx` | Empty coding form, Koder A |
| `forms/Obrazac_Koder_B.xlsx` | Empty coding form, Koder B |
| `forms/Obrazac_Recenzent.xlsx` | Empty reviewer form (first package) |
| `forms/Obrazac_Recenzent_supplement.xlsx` | Empty reviewer form (supplementary package) |
| `forms/Zapisnik_neslaganja_Dokumentacija.xlsx` | Disagreement record as handed to the participants: values of A, B and the reviewer are filled in, the decision columns are empty |
| `protocol/codebook_v1.7.txt` | Codebook (final, locked version) |
| `protocol/instructions_ai_coders.txt` | Instructions given to the AI coders (prompt text) |
| `protocol/instructions_disagreement_resolution.txt` | Instructions for the disagreement-resolution session |
| `protocol/instructions_human_coders.txt` | Instructions for the two human coders |
| `protocol/instructions_reviewer.txt` | Instructions for the reviewer (first package) |
| `protocol/instructions_reviewer_supplement.txt` | Instructions for the reviewer (supplementary package with disputed items) |
| `protocol/schema_A.json` | JSON schema of an AI coder answer |
| `protocol/schema_B.json` | JSON schema of an AI coder answer |
| `protocol/units.csv` | List of coded units |
| `protocol/history/codebook_v1.6.txt` | Earlier version, kept as the change record |
| `protocol/history/instructions_ai_coders_v1.6.txt` | Earlier version, kept as the change record |
| `protocol/history/pilot_1_findings.md` | Findings of the first pilot (two AI coders), which led to codebook changes |
| `results/agreement_by_item.csv` | Raw agreement and Cohen kappa per item for the six coder pairs |
| `results/codes_four_coders.csv` | Codes of the four coders for every unit and item (before disagreement resolution) |
| `results/disagreement_resolution_record.csv` | Sheet "Zapisnik" of the completed record as CSV |
| `results/disagreement_resolution_record.xlsx` | Completed disagreement record: final value, evidence, reasoning, and whether the outcome depends on the reading of the codebook |
| `results/reviewer_comparison.csv` | Reviewer decisions beside the codes of the four coders |

## How agreement was computed

- `raw_agreement` counts units on which both coders gave the same value, out of all units (`n_units`).
- Cohen kappa is computed per item for each of the six pairs. Pairs in which either coder gave "nejasno" (unclear), "nedostupno" (unavailable) or "nema komponente" (no such component) are left out of kappa (`n_in_kappa`) and remain in the raw count. Items B1–B8 (values 0, 1, 2) use quadratic weights.
- Kappa was computed before the disagreements were resolved. The working threshold of 0.70 was set by the author before measurement; it is not a general standard.
- With very uneven distributions kappa can be low although raw agreement is high; read both columns.

## Summary (two human coders, before resolution)

Identical codes: 343 of 400 on component items B1–B8.

| Item | Identical | Kappa |
|---|---|---|
| A1 | 5 of 5 | 1.000 |
| A2 | 5 of 5 | 1.000 |
| A3 | 4 of 5 | 0.545 |
| A4 | 5 of 5 | 1.000 |
| A5 | 4 of 5 | 0.000 |
| A6 | 5 of 5 | 1.000 |
| B1 | 49 of 50 | 0.928 |
| B2 | 33 of 50 | 0.320 |
| B3 | 46 of 50 | 0.822 |
| B4 | 49 of 50 | 0.928 |
| B5 | 43 of 50 | 0.544 |
| B6 | 34 of 50 | 0.734 |
| B7 | 40 of 50 | 0.772 |
| B8 | 49 of 50 | 0.920 |

Disputed items resolved: 59; in 53 of them the outcome depended on the reading of the codebook. The final values are therefore not a gold standard.

## What is not included

- The text snapshots (corpus) given to the coders: they are copies of third-party pages and repositories. The unit identifiers in the forms name the sources.
- The filled-in forms of individual coders and of the reviewer as separate files. Their codes are in `results/codes_four_coders.csv` and `results/reviewer_comparison.csv` under role labels.
- The assignment keys, the names of coders and reviewers, and self-reported working times.
- The raw JSON answers of the AI coders.
- A separate note on the first AI measurement (T1) is published for the icon, fonts, Design Systems Dataset v33 and artefacts datasets; for this dataset the AI pair can be read from `results/agreement_by_item.csv`.

## Integrity

SHA-256 of the locked codebook file as used in coding: `0005724a05344806c6804d06c399d2e14ee46de5dabd38a891837f569a81b04f`. The published copy differs from that file in four lines only: personal names of the coders and the reviewer were replaced by role labels (section 4 and section 6). The same replacement was made in `protocol/history/codebook_v1.6.txt`.

Licence: as stated in this repository for data and documentation.
