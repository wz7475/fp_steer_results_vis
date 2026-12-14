# FP Steering — Wet-Lab Candidate Explorer

Interactive candidate selection panel for SAE / neuron steering of fluorescent proteins, supporting switching between **Round 2 (Final, default)** and **Round 1 (Baseline)** via the header **Round** dropdown.

- **Live Explorer (GitHub Pages):** https://wz7475.github.io/fp_steer_results_vis/
- **Google Drive Archives (Round 2 ESMFolded designs):**
  - **Generated CIFs (`.tar.gz`, 61,898 designs + 15 WT natives):** https://drive.google.com/file/d/1AmsfrHKTaOBA-Da9HWRdjThuIFcXSbMN/view?usp=drivesdk
  - **FASTAs (`.tar.gz`, natives + per-scaffold + combined + manifest):** https://drive.google.com/file/d/1mnyakdLnaYBM52SSO6-TGS3GyJXATokn/view?usp=drivesdk
  - **Drive Folder:** https://drive.google.com/drive/folders/18_K_33NDj6Fi6tVi2tAPPei0YmhzN774?usp=sharing

## Rounds
1. **Round 2 (Final — default):** Canonical-triad (`X-Y-G`) + catalytic-lock (`T62`/`R96`/`E222`) `em_max` and `ex_max` steering across **15 red/orange basic crystal FPs** (`r = 5, 6 Å`; `61,898` QC-valid designs, 100% ESMFold v1 refolded). Includes FluorCode spectral predictions (`em_max`, `ex_max`, `qy`, `brightness`, `stokes_shift`) and ESMFold structural QC (`pLDDT`, `ΔpLDDT vs WT`, `scRMSD`, `catalytic RMSD`, `pocket RMSD`).
2. **Round 1 (Baseline):** Canonical-shell `em_max` steering of 12 blue/cyan/green FPs (`93,312` designs; FluorCode + RP3Net solubility + ESM3ΔG stability + ESMFold v1). Per-protein static maps live in `static_plots/<slug>.png`.

## Features
- **Round Selector Dropdown:** Switch between Round `2` (Final) and Round `1` (Baseline), or link directly via `?round=2` / `?round=1`.
- **★ Input protein (WT native):** Shown with crosshairs and hoverable summary metrics.
- **Highlight ≥ Input (WT):** Check any combination of properties in the sidebar to highlight designs not worse than the input protein with gold rings (plus *Show highlighted only*).
- **Inspect & Export:** Hover any dot to view metrics, mutations, and relative structure path; click to copy the CIF/PDB path, copy a `pymol` overlay command, view the mutation-highlighted sequence, or add designs to the Wet-Lab Pick Basket and export CSV.

## Using with the Round 2 Archives

Download and unpack `round2_catlock_cifs.tar.gz` (and optionally `round2_catlock_fastas.tar.gz`) locally:

```bash
tar -xzf round2_catlock_cifs.tar.gz
tar -xzf round2_catlock_fastas.tar.gz
```

Every Round 2 dot displays its exact relative path inside `round2_catlock_cifs.tar.gz` (`cifs/<slug>/<em|ex>/<method>/r<r>_s<s>_rep<rep>.cif.gz`, plus `cifs/<slug>/native.pdb` for the WT input protein `★`).
