# EM Steering — Wet-Lab Candidate Explorer

Interactive candidate selection panel for canonical-shell `em_max` steering of blue/cyan/green fluorescent proteins (93,504 designs across 12 held-out FP scaffolds; FluorCode + RP3Net solubility + ESM3ΔG stability + single-sequence ESMFold v1).

- **Live Explorer (GitHub Pages)**: https://wz7475.github.io/fp_steer_results_vis/
- **Per-protein static maps**: `static_plots/<slug>.png`

## Features
- **★ Input protein (WT native)** shown with crosshairs and hoverable summary metrics.
- **Highlight ≥ Input (WT)**: check any combination of properties (`EM`, `QY`, `Solubility`, `Stability ΔG`, `Foldability pLDDT`, `Brightness`, `Stokes shift`) in the sidebar to highlight designs not worse than the input protein with gold rings (plus an optional *Show highlighted only* filter).
- **Inspect & Export**: hover any dot to view metrics, mutations, and relative PDB path; click to copy the PDB path, copy a `pymol` overlay command, view the mutation-highlighted sequence, or add designs to the Wet-Lab Pick Basket and export CSV.

## Using with the PDB archive

Download and unpack `all_designs_pdbs.tar.gz` locally:

```bash
tar -xzf all_designs_pdbs.tar.gz
```

Every dot displays its exact relative path inside the unpacked archive (`pdbs/<slug>/<method>/r<r>_s<s>_rep<rep>.pdb`, plus `pdbs/<slug>/native.pdb` for the input protein `★`).
