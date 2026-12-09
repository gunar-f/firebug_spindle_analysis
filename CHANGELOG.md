# Changelog

## v1.1.0 (2026-12-09), revised analysis for resubmission
### Added
- Holm correction for all pairwise comparisons (C-C speed, anaphase A, cell area).
- TOST equivalence test for C-C speed, meiosis I vs II (margin ±0.2 µm/min).
- Area × division interaction models for both P-P and C-C scaling.
- Permutation test (`pair_sensitivity`) for the outcome-dependent area-to-track pairing.
- Common-time-window check of the anaphase A/B split (`common_window_ab`).
- Table 2 and Table S1 "Duration of movement" generated in code.
- Software versions cell; `requirements.txt` now includes statsmodels.
### Changed
- Figure numbering and file names follow the revised manuscript (Figs 2, 4, 5).
- Significance stars in Figs 5A, 5C and 5D use Holm-adjusted p-values.
  Mitosis vs meiosis I chromosome speed is now "ns" (adjusted p = 0.052).
- Section 5 text no longer states that dimensions are "set by division identity".
- Methods wording: final distances are read at the last imaged frame.
### Unchanged
- Tracking data, fitting procedure, Tables 1 and 2 values and Table S2 pairings.

## v1.0.1
Initial release accompanying the first submission.