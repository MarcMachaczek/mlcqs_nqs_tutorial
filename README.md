# Neural Quantum States — hands-on tutorials

Hands-on tutorials of the NQS track of the school
[*Machine Learning for Complex Quantum Systems*](https://indico.mlcqs.de/event/1/)
(MPL Erlangen, 30 Nov – 4 Dec 2026). In three sessions you write variational Monte Carlo code
for neural quantum states from scratch in plain JAX.

| Session | Topic | Colab | Notebook |
|---|---|---|---|
| A | Variational Monte Carlo from scratch: ground state of the transverse-field Ising chain | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MarcMachaczek/mlcqs_nqs_tutorial/blob/main/notebooks/session_A.ipynb) | [`notebooks/session_A.ipynb`](notebooks/session_A.ipynb) |
| B | Fermions: Slater determinants and hidden-fermion determinant states | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MarcMachaczek/mlcqs_nqs_tutorial/blob/main/notebooks/session_B.ipynb) | [`notebooks/session_B.ipynb`](notebooks/session_B.ipynb) |
| C | Real-time dynamics with the time-dependent variational principle (t-VMC / TDVP) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MarcMachaczek/mlcqs_nqs_tutorial/blob/main/notebooks/nqs_dynamics.ipynb) | [`notebooks/nqs_dynamics.ipynb`](notebooks/nqs_dynamics.ipynb) |

## Handout

The handout [`Handout_NQS_track.pdf`](Handout_NQS_track.pdf) covers all three sessions: the
background, the algorithms, every task (core ★, optional ○, pen & paper ✎) and the references.
Keep it open next to the notebook of your session. The task labels (A1, A2, …) are the same in
the handout and in the notebooks.

## How to run the notebooks

### Option A — Google Colab (recommended, nothing to install)

Click the badge of your session, then **File → Save a copy in Drive** so that your edits are kept.
The setup cell of each notebook installs the helper code from this repository, with exactly pinned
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
jupyter lab notebooks/
```

## Repository layout

```
Handout_NQS_track.pdf   handout of Sessions A, B and C
notebooks/              notebooks (exercises marked with "# TODO")  <- start here
                        and nqs_helpers.py, the helper module of Sessions A and B
nqs_tutorial/           helper package of Session C: Hamiltonian, exact reference, samplers, checks, plotting
tests/                  tests for the helper code and the notebooks
```

`pip install` installs both the package `nqs_tutorial` and the module `nqs_helpers`.

## Tests

```bash
pip install -e ".[dev]"
pytest
```

All dependencies are pinned exactly in `pyproject.toml` (mirrored in `requirements.txt`; a test
checks that both agree). To upgrade, bump the pins together, reinstall, and re-run the notebooks
and the tests.

## License

Apache 2.0, see [LICENSE](LICENSE).
