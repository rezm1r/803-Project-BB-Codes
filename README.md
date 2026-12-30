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
python -m pip install numpy galois stim pymatching ldpc jupyter
jupyter notebook 803_Project.ipynb
```

## Experiment Results

The table shows the notebook's currently saved output from one 100,000-shot run with independent one-qubit, two-qubit, reset, and measurement noise at `1e-3`. Rates are rounded to one decimal place; rerunning the simulation can produce slightly different values.

| Basis | Detector-round rate | Raw logical-error rate | BP-OSD logical-error rate |
|---|---:|---:|---:|
| Z | 37.3% | 13.5% | 5.0% |
| X | 41.1% | 17.1% | 5.7% |

The detector-round rate is the fraction of shots with at least one detector firing; it is not the logical-error rate. The raw and BP-OSD columns report logical-observable failures before and after decoding, respectively. These results describe this particular notebook configuration and run, not general guarantees for other code parameters or noise models.

### Interpreting the X/Z difference

The BB construction is designed with an X/Z exchange symmetry: the generator terms are coordinate-swapped, and the fold permutation swaps the two blocks while negating the cyclic coordinates. The differing rates above therefore should not, by themselves, be read as evidence that the code intrinsically has worse X- or Z-error performance.

There is a circuit-level asymmetry in the current experiment. For X-basis preparation, `build_circuit("X")` applies a Hadamard to every data qubit after reset. The noise-insertion function adds one-qubit depolarizing noise after each Hadamard, so this branch receives an extra noisy gate layer that the Z-preparation branch does not. This can contribute to the higher X-basis rates. The comparison is valid for the two circuits as currently modeled, but it is not a like-for-like test of X/Z performance under matched preparation noise. For that comparison, use matched basis-preparation noise (for example, an `RX` reset for X-basis preparation with the corresponding reset-noise model), then rerun the experiment and replace the table with the new results.

## Repository Files

- [`803_Project.ipynb`](803_Project.ipynb) - main implementation and experiment.

## Modifying the Experiment

The symmetric code is configured in the main notebook:

```python
code = sym(l=7, terms_a=[(1, 0), (0, 3), (0, 4)])
```

To change the code, update `l` and `terms_a`. Afterward, rerun the matrix construction, permutation search, circuit simulation, and decoder cells.
