# Reproducibility checklist

This document tracks what must be supplied before the repository can be called
a reproducible implementation of the Zenodo preprint.

## Required from the paper and author

- [ ] Full PDF and exact version confirmation.
- [ ] Formal definition of a possibility space.
- [ ] Formal definition of Trellis Width.
- [ ] Exact definition and update rules of the Two-Way Time model.
- [ ] Forward and backward computation procedures, if used.
- [ ] Complexity analysis with separate time and memory costs.
- [ ] All experimental datasets or deterministic generation scripts.
- [ ] Parameter tables and random seeds.
- [ ] Reference outputs for every reported experiment.
- [ ] Environment and dependency versions.

## Experiment record template

For each experiment, record:

- **Name and research question**
- **Paper section / equation**
- **Input and data provenance**
- **Algorithm and parameter values**
- **Command used to run**
- **Random seed**
- **Expected output**
- **Observed output**
- **Comparison / tolerance**
- **Known limitations**

## Interpretation safeguards

A smaller number of retained or surviving states does not by itself establish
lower total computational complexity. Include the cost of generating states,
computing transitions, pruning, storing intermediate structures, and decoding
the final result.

Toy demonstrations must be labelled as toy demonstrations. They are not
evidence of cryptographic security or a general solution to NP-hard problems.
