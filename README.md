# Jacob James Rasmussen

**Independent Researcher, Wisconsin, USA** · ORCID: [0009-0009-7084-6523](https://orcid.org/0009-0009-7084-6523) · OSF: [osf.io/rtxy8](https://osf.io/rtxy8/) · GitHub: [rj553483-sys](https://github.com/rj553483-sys)

Solo independent researcher in Wisconsin, USA, bridging 15 years of hands-on industrial manufacturing and metal fabrication (CNC machining, precision tool-steel grinding, complex multi-bend press brake forming, and quality-control inspection) with open-source multi-physics modeling across magnetic-confinement fusion engineering (liquid-metal MHD blanket flows, REBCO magnet quench protection, capillary porous systems, and vacuum-vessel disruption mechanics), power-to-gas decarbonization kinetics, computational cosmology, and pan-tissue aging genomics—with an emphasis on reproducible solvers, empirical null results, and active error auditing.

Each repository states its own scope and validity boundary in its README; the models are reduced-order or screening calculations unless a README says otherwise.

## Research Repositories

### Fusion Engineering

| Repository | Version | CI | Zenodo DOI (this version) | Concept DOI | Focus |
|---|---|---|---|---|---|
| [fusion-cross-domain-simulation-suite](https://github.com/rj553483-sys/fusion-cross-domain-simulation-suite) | 2.3.0 | [![CI](https://github.com/rj553483-sys/fusion-cross-domain-simulation-suite/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/fusion-cross-domain-simulation-suite/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25612164.svg)](https://doi.org/10.5281/zenodo.25612164) | [10.5281/zenodo.25604781](https://doi.org/10.5281/zenodo.25604781) | Cross-domain 0D/1D coupling and benchmark verification for Papers I–IV |
| [paper-I-liquid-cps-hydrodynamics](https://github.com/rj553483-sys/paper-I-liquid-cps-hydrodynamics) | 2.1.0 | [![CI](https://github.com/rj553483-sys/paper-I-liquid-cps-hydrodynamics/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/paper-I-liquid-cps-hydrodynamics/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610732.svg)](https://doi.org/10.5281/zenodo.25610732) | [10.5281/zenodo.25610731](https://doi.org/10.5281/zenodo.25610731) | Liquid-lithium capillary porous system hydrodynamics |
| [paper-II-rebco-magnet-protection](https://github.com/rj553483-sys/paper-II-rebco-magnet-protection) | 2.1.0 | [![CI](https://github.com/rj553483-sys/paper-II-rebco-magnet-protection/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/paper-II-rebco-magnet-protection/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610734.svg)](https://doi.org/10.5281/zenodo.25610734) | [10.5281/zenodo.25610733](https://doi.org/10.5281/zenodo.25610733) | Coupled electro-thermal quench protection in non-insulated REBCO magnets |
| [paper-III-vacuum-vessel-mechanics](https://github.com/rj553483-sys/paper-III-vacuum-vessel-mechanics) | 3.0.0 | [![CI](https://github.com/rj553483-sys/paper-III-vacuum-vessel-mechanics/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/paper-III-vacuum-vessel-mechanics/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610736.svg)](https://doi.org/10.5281/zenodo.25610736) | [10.5281/zenodo.25610735](https://doi.org/10.5281/zenodo.25610735) | Vacuum-vessel structural reserves under asymmetric halo currents |
| [paper-IV-blanket-mhd-channel-flows](https://github.com/rj553483-sys/paper-IV-blanket-mhd-channel-flows) | 2.3.0 | [![CI](https://github.com/rj553483-sys/paper-IV-blanket-mhd-channel-flows/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/paper-IV-blanket-mhd-channel-flows/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610738.svg)](https://doi.org/10.5281/zenodo.25610738) | [10.5281/zenodo.25610737](https://doi.org/10.5281/zenodo.25610737) | High-Hartmann Pb-17Li blanket MHD channel flows |
| [tokamak-fusion-architecture-001](https://github.com/rj553483-sys/tokamak-fusion-architecture-001) | 3.0.0 | [![CI](https://github.com/rj553483-sys/tokamak-fusion-architecture-001/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/tokamak-fusion-architecture-001/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610740.svg)](https://doi.org/10.5281/zenodo.25610740) | [10.5281/zenodo.25610739](https://doi.org/10.5281/zenodo.25610739) | Compact high-field ARC-class tokamak systems architecture |

### Microfluidics / RTL

| Repository | Version | CI | Zenodo DOI (this version) | Concept DOI | Focus |
|---|---|---|---|---|---|
| [microfluidic-cps-fabrication](https://github.com/rj553483-sys/microfluidic-cps-fabrication) | 10.2.0 | [![CI](https://github.com/rj553483-sys/microfluidic-cps-fabrication/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/microfluidic-cps-fabrication/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25612165.svg)](https://doi.org/10.5281/zenodo.25612165) | [10.5281/zenodo.25605709](https://doi.org/10.5281/zenodo.25605709) | Project AMBROSIUM v10 RTL verification: Icarus Verilog testbench, thermal/CFL checks, Artix-7 constraints (simulation only) |

### Cosmology & Astrophysics

| Repository | Version | CI | Zenodo DOI (this version) | Concept DOI | Focus |
|---|---|---|---|---|---|
| [cosmic-void-phase-drift](https://github.com/rj553483-sys/cosmic-void-phase-drift) | 1.7.0 | [![CI](https://github.com/rj553483-sys/cosmic-void-phase-drift/actions/workflows/ci.yml/badge.svg)](https://github.com/rj553483-sys/cosmic-void-phase-drift/actions/workflows/ci.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610721.svg)](https://doi.org/10.5281/zenodo.25610721) | [10.5281/zenodo.22011409](https://doi.org/10.5281/zenodo.22011409) | Kinematic phase-drift and galaxy structural maturation in cosmic voids (Cosmicflows-4) |
| [nested-black-hole-cosmology](https://github.com/rj553483-sys/nested-black-hole-cosmology) | 2.1.0 | [![CI](https://github.com/rj553483-sys/nested-black-hole-cosmology/actions/workflows/ci.yml/badge.svg)](https://github.com/rj553483-sys/nested-black-hole-cosmology/actions/workflows/ci.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25612169.svg)](https://doi.org/10.5281/zenodo.25612169) | [10.5281/zenodo.23961522](https://doi.org/10.5281/zenodo.23961522) | Archival computational verification suite for interior FLRW matching and quantum bounce dynamics |

### Transmedium Fluid Dynamics

| Repository | Version | CI | Zenodo DOI (this version) | Concept DOI | Focus |
|---|---|---|---|---|---|
| [transmedium-vehicle-dynamics](https://github.com/rj553483-sys/transmedium-vehicle-dynamics) | 4.0.0 | [![CI](https://github.com/rj553483-sys/transmedium-vehicle-dynamics/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/transmedium-vehicle-dynamics/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25612168.svg)](https://doi.org/10.5281/zenodo.25612168) | [10.5281/zenodo.23839163](https://doi.org/10.5281/zenodo.23839163) | Bounding / null-result audit of a 20,000 kg transmedium vehicle concept (algebraic 0D/1D bounds) |

### Power-to-Gas Decarbonization

| Repository | Version | CI | Zenodo DOI (this version) | Concept DOI | Focus |
|---|---|---|---|---|---|
| [powertogas-decarbonization-kinetics](https://github.com/rj553483-sys/powertogas-decarbonization-kinetics) | 3.0.0 | [![CI](https://github.com/rj553483-sys/powertogas-decarbonization-kinetics/actions/workflows/python-test.yml/badge.svg)](https://github.com/rj553483-sys/powertogas-decarbonization-kinetics/actions/workflows/python-test.yml) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610750.svg)](https://doi.org/10.5281/zenodo.25610750) | [10.5281/zenodo.25610749](https://doi.org/10.5281/zenodo.25610749) | Project REGENESIS power-to-gas SOEC decarbonization kinetics |

## Standalone Manuscripts & Archival Audits (GitHub + Zenodo)

| Repository | Version | Zenodo DOI (this version) | Concept DOI | Focus |
|---|---|---|---|---|
| [pan-tissue-aging-atlas](https://github.com/rj553483-sys/pan-tissue-aging-atlas) | 10.0.0 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610752.svg)](https://doi.org/10.5281/zenodo.25610752) | [10.5281/zenodo.25610751](https://doi.org/10.5281/zenodo.25610751) | Empirical DerSimonian–Laird random-effects cross-tissue aging meta-analysis (31 cohorts, 6,694 samples, 22,746 genes) and methodological audit |
| [principia-complex-system-containment](https://github.com/rj553483-sys/principia-complex-system-containment) | 3.5.0 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610754.svg)](https://doi.org/10.5281/zenodo.25610754) | [10.5281/zenodo.25610753](https://doi.org/10.5281/zenodo.25610753) | Unified prescriptive safety and governance architecture with deterministic PRA, Bayesian + CCF sensitivity, and statutory verification |
| [gthi-observational-constraints-errata](https://github.com/rj553483-sys/gthi-observational-constraints-errata) | 2.1.0 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25610758.svg)](https://doi.org/10.5281/zenodo.25610758) | [10.5281/zenodo.25610757](https://doi.org/10.5281/zenodo.25610757) | Archival observational-constraints audit against SPARC, Blondin et al. (2008), Pantheon+ (1,701 × 1,701 STAT+SYS), and DESI 2024 7-bin BAO |
| [host-defense-aging-infiltration-audit](https://github.com/rj553483-sys/host-defense-aging-infiltration-audit) | 1.0.1 | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25632489.svg)](https://doi.org/10.5281/zenodo.25632489) | [10.5281/zenodo.25632262](https://doi.org/10.5281/zenodo.25632262) | Sample-level leukocyte-infiltration adjustment separating parenchymal-intrinsic from infiltration-driven host-defence ageing across 28 human solid-organ cohorts (n = 5,927), with matched-tissue GEO/GTEx and annotation-QC controls |

## Other Repositories

- [cosmic-inflow-regularization](https://github.com/rj553483-sys/cosmic-inflow-regularization) — archival placeholder

## Reproducibility Standards

- GitHub Actions CI runs each repository's test or verification suite.
- SHA-256 manifests (`data/manifest.json`) are checked by `scripts/validate_manifest.py` in CI where present.
- The fusion suite and Papers I–IV check solver parameters against a shared physical-constants file (schema v2.1.0).
- Citation metadata is maintained in `CITATION.cff`, and Zenodo deposition metadata in `.zenodo.json`.

## Licensing

Source code is released under the MIT License, except `cosmic-void-phase-drift` (Apache License 2.0). The standalone Zenodo manuscripts are deposited under CC BY 4.0. Manuscript prose and figures in the repositories are covered by the licensing note in each repository's README.
