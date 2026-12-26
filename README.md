# Farzad Machine

**From Two-Way Time to Trellis Width: A Hierarchical Physical Representation of Possibility Spaces**

- **Author:** Farzad Hafezizadeh
- **Preprint:** Zenodo, Version 1
- **Published:** 11 December 2026
- **DOI:** [10.5281/zenodo.25075472](https://doi.org/10.5281/zenodo.25075472)
- **Record:** https://zenodo.org/records/25075472
- **Resource type:** Preprint

## Overview

This repository is the public software and reproducibility companion for the Farzad Machine research project.

The Zenodo preprint describes a hierarchical computational framework using **Trellis Width** as a structural measure of computational complexity in large possibility spaces. It builds on the **Two-Way Time** model and investigates structured representations intended to reduce the effective search space without explicitly enumerating every candidate path.

The record lists these topics:

- Computational Complexity
- Trellis Width
- Dynamic Programming
- Possibility Spaces
- Hierarchical Computation
- Viterbi Algorithm
- Structured Search

## Repository status

This is an initial repository scaffold. It records the publication metadata and defines a place for reproducible materials. It does **not** yet claim to contain a complete implementation or to reproduce the paper's results.

The full paper text, formal definitions, experimental parameters, source datasets, random seeds, and executable reference implementation must be added and checked against the published preprint before this repository can be described as a complete reproduction package.

## Planned layout

```text
.
├── README.md
├── CITATION.cff
├── pyproject.toml
├── docs/
│   └── REPRODUCIBILITY.md
├── src/
│   └── farzad_machine/
│       └── __init__.py
└── tests/
    └── README.md
```

## Reproducibility policy

Every experiment added here should include:

1. A precise mathematical or algorithmic definition.
2. Exact input data or a documented data-generation procedure.
3. Parameter values and random seeds, where applicable.
4. A runnable command.
5. Expected outputs and a comparison procedure.
6. Software and environment versions.

Do not interpret a reduction in retained states as proof of a reduction in total computational complexity unless construction, transition, memory, and decoding costs are measured.

Do not describe toy hashing or limited-mixing demonstrations as cryptographic security results. Do not claim that the framework solves NP-hard or cryptographic problems unless such a claim is rigorously established.

## Citation

If you use this research, cite the Zenodo preprint using the metadata in [`CITATION.cff`](CITATION.cff).

## License

No software or data license has been selected in this initial scaffold. Until a license is added, do not assume that repository contents may be reused, modified, or redistributed beyond applicable legal permissions.
