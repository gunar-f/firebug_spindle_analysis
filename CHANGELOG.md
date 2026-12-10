# Changelog

## v1.2.0 (2026-12-10)
### Changed
- Cell-area records are now joined to tracked cells through an explicit
  label-to-track-ID mapping (`TRACK_MAP`) using the track label in Table S2.
  The earlier rule (largest area assigned to largest final C-C distance within
  an AL number) assigned several cells in meiosis II and mitosis to the wrong
  track. Scaling results were recomputed and Fig. 5E/F regenerated:
  - P-P vs area, within-division R² (meiosis I / II / mitosis):
    0.20 / 0.15 / 0.12 (previously 0.20 / 0.27 / 0.16); pooled R² = 0.79.
  - C-C vs area, within-division R²: 0.04 / 0.14 / 0.09
    (previously 0.04 / 0.22 / 0.17); pooled R² = 0.61.
  - Area × division interaction p-values: P-P 0.75 and 0.72; C-C 0.16 and 0.36.
- Cell area, diameter, strain and track label are read from the
  *Live-Cell Imaging* sheet of `TableS2_dataset_properties.xlsx`, replacing
  `Cell size overall.xlsx`.
- Notebook text and comments updated; output folder is `pipeline_output/`.
### Added
- Strain (laboratory strain / natural isolate) per cell and strain counts.
- `scaling_pairs.csv`: paired area and final distances behind Fig. 5E/F.
- Assertions that every area record finds a C-C track and that no track is
  used twice.
### Removed
- The outcome-dependent pairing rule and the permutation test
  (`pair_sensitivity`).
- The generated scaling-match table (Table S2 of earlier versions); Table S2
  is now the dataset-properties table and an input to the notebook.
### Unchanged
- Tracking data, fitting procedure, Tables 1, 2 and S1, speed and anaphase A/B
  statistics, TOST, cell-area comparisons and requirements.

## v1.1.0 (2026-12-09)
### Added
- Holm correction for all pairwise comparisons (C-C speed, anaphase A, cell area).
- TOST equivalence test for C-C speed, meiosis I vs II (margin ±0.2 µm/min).
- Area × division interaction models for both P-P and C-C scaling.
- Permutation test (`pair_sensitivity`) for the area-to-track pairing.
- Common-time-window check of the anaphase A/B split (`common_window_ab`).
- Table 2 and Table S1 "Duration of movement" generated in code.
- Software versions cell; `requirements.txt` now includes statsmodels.
### Changed
- Figure numbering and file names follow the manuscript (Figs 2, 4, 5).
- Significance symbols in Figs 5A, 5C and 5D use Holm-adjusted p-values.
  Mitosis vs meiosis I chromosome speed is "ns" (adjusted p = 0.052).
- Methods wording: final distances are read at the last imaged frame.

## v1.0.1
Initial release.