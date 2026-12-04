# EM Steering — Wet-Lab Candidate Explorer

Interactive candidate selection panel for canonical-shell `em_max` steering of blue/cyan/green fluorescent proteins (93,504 designs across 12 held-out FP scaffolds; FluorCode + RP3Net solubility + ESM3ΔG stability + single-sequence ESMFold v1).

- **Live Explorer (GitHub Pages)**: https://wz7475.github.io/fp_steer_results_vis/
- **Shortlisted Pareto candidates**: `candidates_pareto.csv` (192 picks = `#1–#16` per parent protein)
- **Per-protein static maps**: `static_plots/<slug>.png` (12 × 4×5 overview figures)

## Using with the PDB archive

Download and unpack `all_designs_pdbs.tar.gz` locally:

```bash
tar -xzf all_designs_pdbs.tar.gz
```

Every dot in the explorer displays its exact relative path inside the unpacked archive (`pdbs/<slug>/<method>/r<r>_s<s>_rep<rep>.pdb`, plus `pdbs/<slug>/native.pdb` for the input protein `★`). Click any dot to copy its PDB path, copy a ready-to-paste `pymol` overlay command, inspect exact mutations vs WT, or bookmark candidates into the Wet-Lab Pick Basket and export CSV.
