# Hybrid Optimal Control, Worksheet 1

Worksheet 1 of CSC_5RO01_TA (Hybrid Optimal Control), ENSTA Paris, winter 2026/27. Python notebook with python-control.

Contents:

- room heating modelled as a PT1 element: input-output and state-space models, step and impulse responses checked against theory
- P controller in closed loop, built with `ct.feedback` and by hand
- two-tank system: model and simulation from an initial state

`hoc-01TP-elias-dasilva.ipynb` is the notebook, the PDF is its export, and `results/` holds the figures.

## Run

```
pip install numpy matplotlib control jupyter
jupyter notebook hoc-01TP-elias-dasilva.ipynb
```

## Authors

Edilberto Elias, Joab da Silva
