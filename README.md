# 803-Project-BB-Codes

An experimental implementation of a symmetric bivariate bicycle (BB) quantum error-correcting code. The notebook builds the parity-check matrices, tests transversal Hadamard-compatible qubit permutations, constructs Stim circuits, and evaluates circuit noise with BP-OSD decoding.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rezm1r/803-Project-BB-Codes/blob/main/803_Project.ipynb)

## Overview

The main notebook, [`803_Project.ipynb`](803_Project.ipynb), implements the following workflow:

- Constructs a symmetric BB code with block length `l = 7` and terms `(1,0)`, `(0,3)`, and `(0,4)`.
- Builds the X and Z parity-check matrices, each with shape `(49, 98)`.
- Verifies the code parameters: 98 physical qubits and 6 logical qubits.
- Searches for valid involutive qubit permutations for transversal folding.
- Builds noise-free and noisy Stim circuits for Z- and X-basis preparation.
- Samples detector outcomes and logical observables.
- Uses `ldpc.BpOsdDecoder` to estimate the BP-OSD logical error rate.

## Requirements

The notebook is designed for Google Colab, but it can also run in a local Jupyter environment:

- Python 3
- NumPy
- `galois`
- `stim`
- `pymatching`
- `ldpc`

The first notebook cells install the required Python packages.

## Running the Notebook

### Google Colab

Open the notebook with the Colab badge above and run the cells from top to bottom.

### Local Jupyter

```bash
git clone https://github.com/rezm1r/803-Project-BB-Codes.git
cd 803-Project-BB-Codes
python -m pip install numpy galois stim pymatching ldpc
jupyter notebook 803_Project.ipynb
```

## Experiment Results

The embedded notebook results use 100,000 shots for the noisy simulation and a circuit model with independent one-qubit, two-qubit, reset, and measurement noise at `1e-3`.

| Basis | Detector-round rate | Raw logical-error rate | BP-OSD logical-error rate |
|---|---:|---:|---:|
| Z | 37.32% | 13.73% | 4.98% |
| X | 41.33% | 17.19% | 5.45% |

These values describe the current notebook configuration and are not general guarantees for other code parameters or noise models.

## Repository Files

- [`803_Project.ipynb`](803_Project.ipynb) - main implementation and experiment.
- [`Untitled3.ipynb`](Untitled3.ipynb) - additional or earlier notebook work.

## Modifying the Experiment

The symmetric code is configured in the main notebook:

```python
code = sym(l=7, terms_a=[(1, 0), (0, 3), (0, 4)])
```

To change the code, update `l` and `terms_a`. Afterward, rerun the matrix construction, permutation search, circuit simulation, and decoder cells.