# Methane Seep Energetics

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25107011.svg)](https://doi.org/10.5281/zenodo.25107011)

Code and data supporting: (paper BibTeX placeholder)

Paper DOI: (paper DOI placeholder)

## Overview

This repository contains code to calculate the thermodynamic favorability of methanogenesis and anaerobic 
oxidation of methane (AOM) microbial metabolisms under the geochemical conditions measured in pore fluids 
of methane seep push cores collected in Astoria Canyon off the coast of Oregon, USA.

## Requirements

Individuals wishing to use the code contained within this repository must have an account
on the WORM Portal.

Please see `requirements.txt` for required packages and versions.

## How to Run this Code

1. Log in to the WORM Portal at https://worm-portal.asu.edu/jupyter.
2. Upload or clone this repository into your workspace.
3. Open `Methane-Seep-pH-Calculations.ipynb`. Run the first code cell to check package
   versions.
4. Run the remaining cells in order.
5. Open `Methane-Seep-Energy-Calculations.ipynb`. Run the first code cell to check package
   versions.
6. Run the remaining cells in order.

The results reported in the associated paper were produced on the WORM Portal
on 2026-12-11 with the versions listed in `requirements.txt`. The Portal's
software is updated over time (see its changelog), so newer versions may 
produce slightly different results.

Running these notebooks creates intermediate EQ3/6 folders (rxn_3i/, rxn_3o/, rxn_6i/, eqpt_files/, etc.).
These are git-ignored and regenerated on each run. (Raw outputs for the published results are archived at Zenodo / not retained.)

## How to Cite

If you use this code or data, please cite:

1. The paper: (paper BibTeX placeholder)
2. This repository: Ward, J. M. (2026). Methane Seep Energetics (Version v1.0.2). Zenodo. https://doi.org/10.5281/zenodo.25106418

GitHub's "Cite this repository" button uses `CITATION.cff`.

## Software and Acknowledgments

Calculations were run on the WORM Portal (https://worm-portal.asu.edu)
with AqEquil [1.6.1] (which runs EQ3/6) and pyCHNOSZ [1.5.5] using the
thermodynamic database wrm_data_latest.csv, accessed 12/2026.

> This work used the Water-Organic-Rock-Microbe (WORM) Portal, which is
> supported by National Science Foundation grants EAR-1949030 and
> EAR-2149016.

If you reuse this code, please also cite:

- Boyer, G., Robare, J., Park, N., Ely, T., & Shock, E. (2024). AqEquil:
  Python package for aqueous geochemical speciation (v0.19.0). Zenodo.
  https://doi.org/10.5281/zenodo.13530217
- Wolery, T.J. (2013). EQ3/6 - Software for Geochemical Modeling,
  Version 8.0a, LLNL-CODE-2013-683958. Lawrence Livermore National
  Laboratory.
- Boyer, G. (2025). pyCHNOSZ: Python conversion of the thermodynamic
  package CHNOSZ (v1.1.11). Zenodo. https://doi.org/10.5281/zenodo.18080477
- Dick, J.M. (2019). CHNOSZ: Thermodynamic calculations and diagrams for
  geochemistry. Frontiers in Earth Science, 7, 180.
  https://doi.org/10.3389/feart.2019.00180

## Licenses

- Code: MIT License (see `LICENSE`)
- Data, results, figures: CC BY 4.0 (see `LICENSE-data.txt`)

## AI Assistance

Generative AI (Claude Opus 5.5, accessed through MIT Parley, 10/2026) was used to
help write and debug Python code in `Methane-Seep-pH-Calculations.ipynb` and
`Methane-Seep-Energy-Calculations.ipynb`. It was not used to generate or alter
data or results. All AI-assisted code was reviewed and tested by the author,
and outputs were verified by performing analog calculations for selected samples
using The Geochemist's Workbench. The author is responsible for the final code.
