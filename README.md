# Dynamics with Neural Quantum States — hands-on tutorial

Hands-on tutorial of the NQS track of the school
[*Machine Learning for Complex Quantum Systems*](https://indico.mlcqs.de/event/1/)
(MPL Erlangen, 29 Nov – 4 Dec 2026). This is the third session of the track:
after variational Monte Carlo for ground states of spins and fermions (Sessions A and B),
we now do
**real-time dynamics** with the time-dependent variational principle (t-VMC / TDVP),
written from scratch in plain JAX.

The notebooks of Sessions A and B are in this repository as well: `notebooks/session_A.ipynb`
(variational Monte Carlo from scratch for the transverse-field Ising chain) and `notebooks/session_B.ipynb`
(fermions: Slater determinants and hidden-fermion determinant states). They use the single-file helper
module `notebooks/nqs_helpers.py` and the optimizer library `optax`, and they follow the same conventions
as Session C.

## How to run the notebook

### Option A — Google Colab (recommended, nothing to install)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MarcMachaczek/mlcqs_nqs_tutorial/blob/main/notebooks/nqs_dynamics.ipynb)

Click the badge, then **File → Save a copy in Drive** so that your edits are kept.
The first cell installs the small helper package from this repository, with exactly pinned
versions of JAX and friends. It may restart the runtime once to load them. In that case, run the cell
again. A CPU runtime is sufficient.

### Option B — locally

You need Python ≥ 3.12. All package versions are pinned exactly, so please use a **fresh**
virtual environment rather than an existing environment (e.g. one with NetKet).
The same environment serves Sessions A, B and C:

```bash
git clone https://github.com/MarcMachaczek/mlcqs_nqs_tutorial.git
cd mlcqs_nqs_tutorial
python -m venv .venv && source .venv/bin/activate      # or: uv venv && source .venv/bin/activate
pip install -e ".[notebook]"                           # or: uv pip install -e ".[notebook]"
jupyter lab notebooks/nqs_dynamics.ipynb
```

## Repository layout

```
notebooks/      student notebooks (exercises marked with "# TODO")  <- start here
                and nqs_helpers.py, the helper module of Sessions A and B
solutions/      solution notebooks with instructor notes
nqs_tutorial/   helper package: Hamiltonian, exact reference, samplers, checks, plotting
scripts/        tooling to generate the student notebooks from the solution notebooks
tests/          tests for the helper package and the tooling
```

## For maintainers

The notebook in `solutions/` contains the solution. Solution code is wrapped in
`# SOLUTION BEGIN` / `# SOLUTION END` markers; cells containing `# SOLUTION CELL` are
dropped from the student version. After editing, run

```bash
pip install -e ".[dev]"
make student     # regenerate notebooks/ from solutions/
make execute     # run every solution notebook top to bottom from a clean kernel
make test        # unit tests, including a check that no solution leaks into notebooks/
```

All dependencies are pinned exactly in `pyproject.toml` (mirrored in `requirements.txt`; a test
checks that both agree). To upgrade, bump the pins together, reinstall, and re-run
`make execute` and `make test`.

## License

Apache 2.0, see [LICENSE](LICENSE).
