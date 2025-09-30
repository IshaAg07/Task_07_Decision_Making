# Task 07 — Ethical Implications of Decision Making

Author: Isha Nitin Agrawal
Course: Research Practicum
Date: September 2025

---

## Purpose

This repository contains all materials for Research Task 7, which transforms descriptive statistics, LLM narratives, and deep fake outputs (Tasks 4–6) into a stakeholder-facing decision support report for Syracuse Women’s Lacrosse. The emphasis is on:

* Ethical implications of AI-assisted decision making
* Reliability, reproducibility, and auditability
* Actionable recommendations tiered by risk

---

## Repository Structure

Task_07_Decision_Making/
├─ README.md
├─ report/
│  └─ Stakeholder_Report.md
├─ data/
│  ├─ WOMENS_2025_TEAM.csv
│  └─ provenance.md
├─ code/
│  ├─ pure_python_*.py
│  ├─ pandas_*.py
│  ├─ polars_*.py
│  ├─ 01_validate_descriptives.ipynb
│  ├─ 02_uncertainty_bootstrap.ipynb
│  └─ 03_bias_robustness_checks.ipynb
├─ prompts/
│  ├─ task5_prompts.pdf
│  └─ annotated_edits.md
├─ llm_logs/
│  ├─ task5_raw_outputs.md
│  └─ task6_raw_outputs.md
├─ deepfake/
│  ├─ Script.docx
│  └─ interview_audio.mp3 (optional)
├─ appendix/
│  ├─ validation_table.csv
│  └─ ethics_notes.md
└─ environment/
├─ requirements.txt
└─ seeds.md

---

## How to Reproduce

1. Install dependencies
   Run: pip install -r environment/requirements.txt

2. Re-run descriptive stats (Task 4 scripts)
   Execute pure_python_*.py, pandas_*.py, or polars_*.py in /code.

3. Validate uncertainty
   Open 02_uncertainty_bootstrap.ipynb and run bootstrap & CI checks.

4. Audit LLM outputs
   Compare /llm_logs/task5_raw_outputs.md with /appendix/validation_table.csv.
   See /prompts/annotated_edits.md for corrections.

5. Review deep fake narrative
   Script in /deepfake/Script.docx
   Audio/video (interview_audio.mp3) optional.

6. Read final stakeholder report
   /report/Stakeholder_Report.md

---

## Ethical & Legal Notes

* LLM outputs are not authoritative — all results are validated.
* Only public roster-level data used; no PII.
* Personnel decisions flagged as high-risk requiring NCAA/HR compliance.
