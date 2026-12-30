# Rolling fill-rate feasibility and order adjustment in two-echelon lost-sales inventory systems

[**Download the complete replication package (ZIP, 175.3 MiB)**](https://github.com/nifangzhebay/rolling-fill-rate-inventory/releases/download/v1.0.0/Supplementary_Material_S1.zip) · [Release v1.0.0](https://github.com/nifangzhebay/rolling-fill-rate-inventory/releases/tag/v1.0.0)

The release attachment `Supplementary_Material_S1.zip` contains the synthetic demand and forecast inputs, simulation code, trained policy weights, experiment results and numerical checks. GitHub's automatic source archives contain only the files on the repository branch.

## Getting started

1. Extract the ZIP into a new directory, keeping its folder structure intact.
2. Open the extracted `README.md` for the experiment index, dependency lists and verification commands. The reference environment uses Python 3.11.9.
3. Verify the extracted files using `SHA256SUMS.txt` and the instructions in that README. Use a working copy to regenerate tables and figures.

## Where to start in the archive

| Research question | Files and directories |
| --- | --- |
| How do the policies compare on cost and service? | `Statistics/results/primary.csv`, `Diagnostics/table4.csv` |
| Which rolling service targets are feasible? | `Capacity/README.md`, `Extension/Bounds/README.md` |
| How do the comparisons change with retail capacity? | `Matched/README.md`, `Matched/data/analysis/paired.csv` |
| How much does the learned proposal contribute? | `Proposal/README.md` |
| How can the checks be repeated? | `Replication/README.md`, `Simulation/README.md` |

## Archive integrity

- File size in bytes — 183,778,123
- SHA-256 — `326bd251e8a7d7ae888351ed74b6a4f4f068ef7edc69baed0ac00bbacd575dbd`
