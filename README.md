# Advanced Composite Fitness Particle Swarm Optimization for S-box Design

> Robustness validation of the ACF-PSO framework under worst-case initialisation conditions: achieving theoretical maximum nonlinearity (112) for 8-bit S-boxes starting from trivial permutations (NL = 0).

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Repository Structure](#repository-structure)
- [Experiments](#experiments)
- [File Format Reference](#file-format-reference)
- [Requirements](#requirements)
- [Contact](#contact)

---

## 🔍 Overview

This repository provides the complete experimental data for the worst-case robustness validation of the **ACF-PSO** algorithm introduced in our prior work ([ACF-PSO](https://github.com/DurdaneKCaglar/ACF-PSO)). While the original study demonstrated consistent NL = 112 achievement starting from moderately good initialisations (NL = 97.25 to NL = 104.25), this repository extends that validation to **trivial permutations (NL = 0)** — including identity, linear transformations, and bit-level manipulations — to establish robustness guarantees for practical deployment scenarios where initialisation quality cannot be guaranteed.

The proposed algorithm employs a **composite fitness function** that simultaneously optimizes nonlinearity (NL), Strict Avalanche Criterion (SAC), and Differential Distribution Table (DDT) properties to construct cryptographically strong S-boxes. The framework introduces **guided swap (local best & global best)**, **triple swap**, and **perturbation** mechanisms that work together to escape local optima and reach the **theoretical maximum nonlinearity of 112** for 8-bit S-boxes.

## ✨ Key Features

- **Composite Fitness Function** — Joint optimization of NL, SAC, DDT, and Entropy
- **Guided & Triple Swap Operators** — Domain-specific mutation strategies for S-box permutations
- **Adaptive Perturbation** — Escape mechanism for stagnation in local optima
- **Early Stopping** — NL-threshold-based termination for computational efficiency
- **Worst-Case Robustness** — Validated on 10 trivial permutations with NL = 0

## 📁 Repository Structure

```
experiments/

├── TABLE I-TRIVIAL INITIALISATION RESULTS/          # 10 trivial permutation experiments

│   ├── Case_1_Identity/
│   │   ├── initial_sbox.txt
│   │   ├── final_sbox.txt
│   │   └── global_best_swaps_only.log

│   ├── Case_2_LinearTransformation/
│   └── ...

└── readme.md
```

## 🧪 Experiments

### Trivial Initialisation Experiments (`TABLE I-TRIVIAL INITIALISATION RESULTS/`)

| Detail | Value |
|---|---|
| **Total Cases** | 10 |
| **Starting NL** | 0 (trivial permutations) |
| **Initialisation Types** | Identity, Linear Transformations, Bit-level Manipulations |
| **Target NL** | 112 (theoretical maximum) |

This experiment tests the algorithm under worst-case conditions where initialisation quality cannot be guaranteed. Ten trivial permutations with NL = 0 are used as starting points, representing the most challenging optimisation scenario. Each `Case_X` folder represents an independent optimisation trial.

Each case directory contains three files: the starting S-box permutation (`initial_sbox.txt`), the optimised result (`final_sbox.txt`), and a detailed log of every global best improvement (`global_best_swaps_only.log`).

---

## 📄 File Format Reference

Every experiment run produces three files:

| File | Description |
|---|---|
| `initial_sbox.txt` | The starting 16×16 S-box permutation (256 `UInt8` values, 16 per line) |
| `final_sbox.txt` | The optimised S-box after PSO convergence or early stopping |
| `global_best_swaps_only.log` | Timestamped log of every global best improvement, including step number, particle ID, swap type, indices, and fitness deltas |

The log file records each global best event with its full context: the swap operations applied (e.g., `RANDOM_SWAP`, `GUIDED_SWAP`), local and global fitness improvements, and the timestamp at which the improvement occurred.

## 🔧 Requirements

```
Julia v1.11.2

ProgressMeter v1.11.0
Random        v1.11.0
Statistics    v1.11.1
Distributed   v1.11.0
Dates         v1.11.0
Printf        v1.11.0
Base.Threads  (Julia core)
```

## 📧 Contact

**Durdane (Kocacoban) Caglar** — [dk796@alumni.york.ac.uk](mailto:dk796@alumni.york.ac.uk)

**Ibrahim Caglar** — [ibrahimcaglar@alumni.york.ac.uk](mailto:ibrahimcaglar@alumni.york.ac.uk)
