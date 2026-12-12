# Magic Moments

Code and data for the paper

**Magic Moments: An Operational Approach of Certifying Nonstabilizerness from Few Copies**
Kunal Sharma<sup>#</sup>, Sudip Chakrabarty<sup>#</sup>, Saheli Mukherjee, Bivas Mallick and Ananda G. Maity
<sup>#</sup> These authors contributed equally to this work.
arXiv:2611.34668

## About the paper

Magic, or nonstabilizerness, is the resource that lifts stabilizer circuits to universal quantum computation. For qudits of odd prime dimension it shows up as negative values of the discrete Wigner function. Certifying it usually means reconstructing the whole state, which becomes expensive quickly as the number of qudits grows.

The paper shows that a few low-order moments of the discrete Wigner function, $w_k=\sum_{\mathbf u}W(\mathbf u)^k$, are enough.

- For pure states of any number of qudits, the third moment alone decides whether a state is magic.
- For mixed states, a hierarchy of higher-moment conditions reaches the exact negativity threshold.
- The second, third and fourth moments give certified lower bounds on the sum negativity and on the mana.
- Each moment is the average of a two-outcome measurement on a few copies of the state, so the number of measurement rounds does not grow with the number of qudits.
- As an application, the moments certify the sampling cost of quasiprobability simulation of circuits with injected magic states.

## What this repository contains

The notebook `magic_moments_numerics.ipynb` reproduces every numerical result, table and figure of the paper. It has been run from start to finish, and all figures are shown inline, so it can be read on GitHub without running anything.

| Paper | What the notebook does |
|---|---|
| Sec. II A, Fig. 1, Table I | Wigner functions and moments of the example states, detection thresholds, Hankel hierarchy |
| Sec. II B, Figs. 2 to 4 | Certified lower bounds on the sum negativity and the mana, tested on noisy families and on 10 000 random states per dimension |
| Sec. II C, Fig. 5 | Checks of the multicopy observable and a simulation of the three-copy measurement for up to 20 qudits |
| Sec. II D, Figs. 6 and 7 | Classical-shadow estimation of the moments and a cost comparison with state tomography for up to four qutrits |
| Sec. II E, Fig. 8 | Certified number of samples for quasiprobability simulation |

```
magic_moments_numerics.ipynb   main notebook, executed, with all figures inline
figures/                       figure PDFs used in the paper
data/                          saved simulation data for Sec. II D
code/                          the same code as stand-alone scripts (see code/README.txt)
requirements.txt               Python packages
```

## How to run

Python 3.9 or later is needed.

```
pip install -r requirements.txt
jupyter notebook magic_moments_numerics.ipynb
```

The first code cell has a switch `RUN_HEAVY`.

- `RUN_HEAVY = False` (default) reuses the saved data in `data/` and redraws every figure in a few minutes.
- `RUN_HEAVY = True` reruns the classical-shadow and tomography simulations of Sec. II D. This takes about one and a half hours on two cores, most of it for four qutrits.

Each figure is also saved as a PDF in `figures/`. The scripts in `code/` produce the same results and can be run one by one from inside that folder.

## Citation

If you use this code, please cite

```bibtex
@article{sharma2026magic,
  title   = {Magic Moments: An Operational Approach of Certifying Nonstabilizerness from Few Copies},
  author  = {Sharma, Kunal and Chakrabarty, Sudip and Mukherjee, Saheli and Mallick, Bivas and Maity, Ananda G.},
  journal = {arXiv preprint arXiv:2611.34668},
  year    = {2026}
}
```

## Contact

For questions about the code, open an issue or write to Sudip Chakrabarty (sudip27042000@gmail.com).
