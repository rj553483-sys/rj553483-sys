# Jacob James Rasmussen

**Independent Researcher (CVTC STEM Division)** · ORCID: [0009-0009-7084-6523](https://orcid.org/0009-0009-7084-6523)

Open-source computational research repositories spanning fusion engineering screening models, FPGA/RTL verification, cosmology analyses, and archival bounding studies. Every repository below states its own scope and validity boundary in its README.

## Flagship Repositories (Tier 1)

| Repository | Release | Archive DOI | Focus |
|---|---|---|---|
| [fusion-cross-domain-simulation-suite](https://github.com/rj553483-sys/fusion-cross-domain-simulation-suite) | [`V2.1.0`](https://github.com/rj553483-sys/fusion-cross-domain-simulation-suite/releases/tag/V2.1.0) | [10.5281/zenodo.25604782](https://doi.org/10.5281/zenodo.25604782) | Cross-domain 0D/1D fixed-point coupling and benchmark checks for Papers I–IV |
| [microfluidic-cps-fabrication](https://github.com/rj553483-sys/microfluidic-cps-fabrication) | [`V2.0.0`](https://github.com/rj553483-sys/microfluidic-cps-fabrication/releases/tag/V2.0.0) | [10.5281/zenodo.25605710](https://doi.org/10.5281/zenodo.25605710) | Project AMBROSIUM v10 RTL: Icarus Verilog testbench, thermal/CFL checks, Artix-7 XC7A100T @ 10 MHz constraints (simulation only; no hardware results claimed) |
| [cosmic-void-phase-drift](https://github.com/rj553483-sys/cosmic-void-phase-drift) | [`V1.6.0`](https://github.com/rj553483-sys/cosmic-void-phase-drift/releases/tag/V1.6.0) | [10.5281/zenodo.22236603](https://doi.org/10.5281/zenodo.22236603) (V1.5 archive) | Kinematic phase-drift and galaxy structural maturation in cosmic voids |

## Engineering Screening & Companion Suite (Tier 2)

- [paper-I-liquid-cps-hydrodynamics](https://github.com/rj553483-sys/paper-I-liquid-cps-hydrodynamics) — liquid lithium capillary porous system hydrodynamics
- [paper-II-rebco-magnet-protection](https://github.com/rj553483-sys/paper-II-rebco-magnet-protection) — passive quench protection in non-insulated REBCO magnets
- [paper-III-vacuum-vessel-mechanics](https://github.com/rj553483-sys/paper-III-vacuum-vessel-mechanics) — vacuum vessel structural reserves under asymmetric halo currents
- [paper-IV-blanket-mhd-channel-flows](https://github.com/rj553483-sys/paper-IV-blanket-mhd-channel-flows) — high-Hartmann Pb-17Li blanket MHD channel flows
- [tokamak-fusion-architecture-001](https://github.com/rj553483-sys/tokamak-fusion-architecture-001) — compact high-field ARC-class tokamak systems architecture
- [powertogas-decarbonization-kinetics](https://github.com/rj553483-sys/powertogas-decarbonization-kinetics) — Project REGENESIS power-to-gas SOEC kinetics screening model

## Archival / Bounding Analyses

- [transmedium-vehicle-dynamics](https://github.com/rj553483-sys/transmedium-vehicle-dynamics) — bounding / null-result audit (algebraic 0D/1D bounds) · Zenodo [10.5281/zenodo.23839164](https://doi.org/10.5281/zenodo.23839164) (v3.0.0 snapshot)
- [nested-black-hole-cosmology](https://github.com/rj553483-sys/nested-black-hole-cosmology) — archival computational verification suite
- [cosmic-inflow-regularization](https://github.com/rj553483-sys/cosmic-inflow-regularization) — archival placeholder

## Reproducibility Standards

- GitHub Actions CI on Python 3.12 runs each repository's test or verification suite.
- Committed vector SVGs are regenerated deterministically (`svg.hashsalt` set; `Date`/`Creator` metadata omitted).
- SHA-256 manifests (`data/manifest.json`) with `scripts/validate_manifest.py` in CI; `cosmic-void-phase-drift` and `transmedium-vehicle-dynamics` require every tracked file to be listed.
- Fusion suite and Papers I–IV check solver parameters against a shared physical constants file (schema v2.1.0).
- Citation metadata in `CITATION.cff` and Zenodo deposition metadata in `.zenodo.json`.

## Licensing

Source code is released under the MIT License, except `cosmic-void-phase-drift` (Apache License 2.0). Manuscript prose and figures are covered by the licensing note in each repository's README.
