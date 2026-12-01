# Computational Astrophysics Assignments

Python notebooks (NumPy, SciPy, Matplotlib) for a computational astrophysics course.

| Notebook | Topic |
|---|---|
| `assignment_1_ode_solvers.ipynb` | Explicit Euler, implicit Euler, RK4 and Bulirsch–Stoer on a neutron-fraction ODE, with truncation-error, stability and speed comparisons |
| `assignment_2_orbital_motion.ipynb` | Numerical orbit integration (perigee/apogee, animation) |
| `assignment_4_mcmc.ipynb` | Bayesian inference and parameter estimation with MCMC |

## Running

```bash
git clone https://github.com/Shagnik2004/computational-astrophysics-assignments.git
cd computational-astrophysics-assignments
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Data

`assignment_4_mcmc.ipynb` reads `data/correlation.txt`, a three-column file of `x`, `y` and `sigma_y`.
