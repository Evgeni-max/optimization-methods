# Optimization Methods — Linear Programming from Scratch

Implementations of core **linear programming** and **optimization** algorithms written from scratch in pure Python + NumPy. *Methods of Optimization* course (BSUIR), useful as a hands-on reference for the math behind classical optimization.

No solver libraries are used — every method is implemented manually to demonstrate understanding of the underlying linear algebra.

## Contents

| Notebook | Topic |
|----------|-------|
| `lab1.ipynb` | Efficient inverse-matrix update (Sherman–Morrison) and sparse matrix multiplication |
| `lab2.ipynb` | Reduction of an LP problem to normal and canonical form |
| `lab3.ipynb` | Simplex method — main phase |
| `lab4.ipynb` | Two-phase simplex method (initial + main phase) |
| `lab5.ipynb` | Dual simplex method |
| `lab6.ipynb` | Transportation problem (method of potentials / transport simplex) |

## Tech stack

- Python 3
- NumPy
- Jupyter Notebook

## What this demonstrates

- Solid grasp of linear algebra and numerical methods that underpin ML optimization
- Ability to translate mathematical formulations into clean, working code
- Careful handling of numerical stability (epsilon tolerances, degenerate cases)

## Running

```bash
pip install numpy jupyter
jupyter notebook
```

Open any `lab*.ipynb` and run all cells.
