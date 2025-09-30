# Syracuse Women’s Lacrosse 2025: Decision Support Report

Purpose: Provide actionable coaching recommendations for the upcoming season, with documented uncertainty, ethical safeguards, and reproducibility notes.

---

## Executive Summary

This report translates descriptive statistics, LLM-generated narratives, and a deep fake communication experiment into decision-ready insights for the Head Coach and Athletic Director.

* Recommendation 1 (Operational / Low Risk): Provide targeted ball security drills across midfielders and attackers. Rationale: Turnovers were the team’s most consistent weakness; bootstrap estimates confirm effect sizes are non-trivial. Confidence: High.
* Recommendation 2 (Investigatory / Medium Risk): Pilot structured passing efficiency sessions with smaller player groups. Rationale: Assists per game are under-optimized relative to goals scored; further controlled trial is warranted. Confidence: Moderate.
* Recommendation 3 (High Stakes): Review potential personnel changes only after longitudinal evidence (multi-season). Rationale: LLM misestimated assists per game (0.39 vs. actual ~5.4), showing reliability risks in using AI without human verification. Confidence: Low (requires human/HR review).

---

## Background & Decision Question

The coaching staff seeks guidance on whether to prioritize offensive or defensive training emphasis to improve outcomes next season. At stake: game outcomes, player development, and resource allocation. Risk level: medium, since incorrect prioritization could lead to suboptimal training investments but does not carry immediate legal or HR consequences.

---

## Data & Methods

* Data provenance: Player-level stats (2025 SU Women’s Lacrosse) from cuse.com. Downloaded August 2025, manually cleaned for missing entries. No personal identifiers beyond public roster data.
* Scripts: Pure Python, Pandas, and Polars analyses (Task 4).
* LLM queries: Eight structured prompts tested on the dataset (Task 5).
* Narrative & deep fake: Scripted “analyst interview” using stats + LLM augmentation (Task 6).
* Validation: Random seeds fixed; code, prompts, and raw outputs archived.

---

## Findings

* Basic Stats: Team averaged ~13.2 goals/game, ~5.4 assists/game.
* Top contributors: One player led in goals, another in shot accuracy; turnovers disproportionately concentrated in 2 players.
* Uncertainty: Bootstrapped CI for turnovers’ impact score excluded zero → consistent effect.
* LLM reliability check: LLM misestimated assists (0.39/game) by using wrong denominator → underscores human verification necessity.
* Bias/Fairness: No evidence of positional under-representation; however, LLM-generated “most improved” claims were unsupported by data (dataset lacks season-over-season measures).

---

## Recommendations (Tiered by Risk)

Operational (Low Risk)

* Action: Implement ball security drills team-wide.
* Rationale: High turnover rates, verified via bootstrap analysis.
* Confidence: High.

Investigatory (Medium Risk)

* Action: Structured pilot on passing/assist drills.
* Rationale: Assist rates lag behind goal rates, suggesting efficiency gaps.
* Confidence: Moderate.

High-Stakes (High Risk)

* Action: Personnel decisions only after multi-season review.
* Rationale: LLM outputs show unreliability in estimating complex metrics. Legal/HR implications of premature roster changes.
* Confidence: Low.

---

## Ethical / Legal Concerns

* AI Reliability: LLM outputs must not be sole decision drivers; miscalculated stats illustrate audit necessity.
* Transparency: All prompts, code, and outputs archived for reproducibility.
* Fairness: Ensure subgroup analysis prevents implicit bias against positions or class years.
* Legal: Player evaluations tied to personnel changes should involve compliance with NCAA, HR, and athlete welfare policies.

---

## Next Steps & Validation Plan

1. Re-run analyses with updated 2026 data once available.
2. Conduct controlled drill trials for passing efficiency; measure outcomes via new assist/turnover metrics.
3. Audit LLM outputs annually, comparing to ground truth stats.
4. Ethics Board Review: Before acting on high-stakes recommendations, consult compliance and HR.

---

## Appendices

* Appendix A: Raw LLM prompts & outputs (Task 5).
* Appendix B: Narrative script used in deep fake (Task 6).
* Appendix C: Python, Pandas, Polars scripts (Task 4).
* Appendix D: Data provenance & lineage.
* Appendix E: Annotated edits of LLM outputs (what was corrected, why).

LLM-generated text is clearly labeled in Appendix A & B. All analyses validated against original scripts and dataset.
