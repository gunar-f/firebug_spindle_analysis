# Quantitative analysis of spindle and chromosome dynamics in *Pyrrhocoris apterus*

**Current release: v1.2.1** (see [CHANGELOG.md](CHANGELOG.md))

This repository contains the analysis pipeline used in:

> Lindner A\*, Fabig G\*, Okafornta CW, Tulok S, Nobst A, Smýkal V, Doležel D,
> Paliulis LV, Müller-Reichert T (\*joint first authors).
> "Meiosis I and II share chromosome segregation dynamics distinct from
> mitosis in the firebug *Pyrrhocoris apterus*." Submitted to *Chromosome Research*.

The pipeline reproduces all quantitative results of the manuscript: distance
traces (P-P, C-C, P-C), segregation speeds, anaphase A/B components, the
cell-size scaling analysis, the statistics, and the main and supplementary
figures and tables (Figs. 2C, 2F, 4C, 5A–F, S1–S4; Tables 1, 2, S1).

## How it works

Each input CSV is one cell: column 1 = time in seconds (relative to anaphase
onset), column 2 = distance in µm. For every track, a four-parameter logistic
is fitted **only** to locate the end of directed movement (95 % of its total
change). The reported speed is the slope of a linear fit over that movement
window, applied identically to chromosome-to-chromosome (C-C), pole-to-pole
(P-P) and derived pole-to-chromosome (P-C = (P-P − C-C)/2) distances. Initial
and final distances are read from the fitted curve at anaphase onset, d(0),
and at the last imaged frame, d(t_max).

Anaphase A/B components are computed per cell from paired changes in distance
(B = 100 × ΔP-P/ΔC-C; A = 100 − B). As a robustness check, the split is
recomputed over a common time window per cell (`common_window_ab`).

**Statistics.**
- Pairwise comparisons between divisions (C-C speed, anaphase A component,
  cell area) use Welch's t-test, confirmed by the Mann–Whitney U test.
  The three contrasts per measure are Holm-adjusted.
- Equivalence of C-C speed between meiosis I and II is tested with TOST
  (margin ±0.2 µm/min).
- Area × division interaction models (ordinary least squares) are fitted for
  final P-P and final C-C distance (statsmodels).

**Scaling analysis.** Cell area, cell diameter, organism (strain) and a track
label for each imaged cell are read from the *Live-Cell Imaging* sheet of
`TableS2_dataset_properties.xlsx`. Each area record is joined to its fitted
tracks through an explicit label-to-track-ID mapping (`TRACK_MAP` in the
notebook; e.g. label `AL37a` → track `AL37_s2_l`), which is independent of the
measured distances. The code checks that every record finds a C-C track and
that no track is used twice. 47 cells are matched; two (`AL46_s2` in
meiosis I, `AL37_s2_u` in meiosis II) have a chromosome track but no pole
track and therefore lack a final P-P value (P-P scaling: 45 cells; C-C
scaling: 47 cells). The paired values behind Fig. 5E/F are written to
`scaling_pairs.csv`.

## Outputs

All outputs are written to `pipeline_output/figures/`:

- Figures (PDF): Figs. 2C, 2F, 4C, 5A–F and S1–S4.
- `Table1_dynamics.csv` / `.xlsx`: Table 1.
- `Table2_contributions_size.csv` / `.xlsx`: Table 2.
- `TableS1_percell.csv` / `.xlsx`: per-cell spindle and chromosome dynamics for
  all analyzed tracks (137 tracks): fitted initial and final distances,
  windowed-linear speed, linear R², movement-window start/end times and the
  duration of movement (min) for every C-C, P-P and P-C track.
- `scaling_pairs.csv`: area, matched track, final C-C and P-P distance and
  strain for each of the 47 cells.

**Table S2** (`TableS2_dataset_properties.xlsx`) is an **input** to the
pipeline, not an output. It lists acquisition details, cell area and diameter,
organism (strain) and the track label for every imaged cell, together with the
links to the raw data, extended-depth-of-focus projections and kymographs in
OMERO. The sheet name *Live-Cell Imaging* must be kept, because the notebook
reads it.

## Repository contents

| Path | Description |
|---|---|
| `Analysis_Firebug_spindles.ipynb` | The complete analysis notebook (run top to bottom) |
| `Chr_input_MeiosisI/`, `Pole_input_MeiosisI/` | Per-cell C-C and P-P tracking CSVs, meiosis I |
| `Chr_input_MeiosisII/`, `Pole_input_MeiosisII/` | Per-cell tracking CSVs, meiosis II |
| `Chr_input_Mitosis/`, `Pole_input_Mitosis/` | Per-cell tracking CSVs, mitosis |
| `TableS2_dataset_properties.xlsx` | Dataset properties, cell area and diameter, strain and track label (input) |
| `requirements.txt` | Python dependencies with pinned versions |
| `CHANGELOG.md` | Version history |
| `LICENSE` | MIT license for the code |
| `.gitignore` | Excludes generated outputs from version control |

## Requirements

- Python 3.12.9
- numpy, pandas, scipy, statsmodels, matplotlib, openpyxl, XlsxWriter, jupyter
  (exact versions in `requirements.txt`)

## How to run

1. Clone or download this repository.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start Jupyter and open the notebook:
   ```bash
   jupyter notebook Analysis_Firebug_spindles.ipynb
   ```
4. Run all cells (**Kernel → Restart & Run All**).

The notebook is self-contained: no paths need to be edited, provided the
folder structure above is preserved. The last cell prints the software
versions used.

## Data provenance

Tracking data were extracted from phase-contrast time-lapse recordings of
spermatocytes and spermatogonia as described in the Methods section of the
manuscript (manual pole tracking in FIJI; kymograph generation with
"Kymograph generation for 3D image", Okafornta 2025, https://doi.org/10.5281/zenodo.15010690). 
Pixel size: 0.0454 µm/pixel. In total: 20 meiosis I cells, 20 meiosis II cells and 7
mitotic cells (137 fitted tracks). Raw images, extended-depth-of-focus
projections and kymographs are available through OMERO:
https://omero.med.tu-dresden.de/webclient/?show=project-2201

## Citation

If you use this code or data, please cite the Zenodo DOI of the version you
used: https://doi.org/10.5281/zenodo.25073319

## License

Code: MIT License (see `LICENSE`).
Data: CC-BY 4.0.

## Funding

Deutsche Forschungsgemeinschaft (DFG, grant number 258577783).
Deutsche Forschungsgemeinschaft (DFG, grant number 282354882).
Simons Foundation (CCBx program, SF 1157392).
