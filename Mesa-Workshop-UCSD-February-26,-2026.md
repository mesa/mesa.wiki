# Mesa Workshop Read-Ahead

## Workshop Overview
This workshop will walk through the Mesa introductory tutorial where we will build the *Boltzmann Wealth Model*. We will also go over the basics of contributing to Mesa through a pull request. If you just want to do the tutorial or you do not want to set up a virtual environment. 

> **Note:** Each tutorial has a Google Colab or Binder link available if you do not wish to set up a local environment.

### What we will cover

1. **Mesa tutorial walkthrough**
   - We will work through the Boltzmann Wealth Model tutorial:
     - https://mesa.readthedocs.io/latest/overview.html
   - We will walk through creating your first model, agentset, agent activation, event scheduling, adding space, collecting data and visualization.

2. **Quick contributing overview**
   - Branching, pull requests, and review expectations.
   - Basic contributor workflow using linting and pre-commit checks.
   - Optional Mesa contribution guide reference:
     - https://github.com/mesa/mesa/blob/main/CONTRIBUTING.md 

---

## Local Environment Setup (One-Time)

### 1) Clone the repository
First you want to fork the mesa repo (https://github.com/mesa/mesa)
Then clone it...
```bash
git clone https://github.com/<your repo>/mesa.git
cd mesa (go to the directory)
```

### 2) Create and activate a virtual environment
Use Python 3.11+.



**Windows (PowerShell):**
```powershell
python -m venv mesa-dev
.\mesa-dev\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv mesa-dev
source mesa-dev/bin/activate
```

**anaconda:**
```bash
conda create -n mesa-dev
conda activate mesa-dev
```

### 3) Upgrade packaging tools
```bash
python -m pip install --upgrade pip setuptools wheel
```

### 4) Install project in editable mode + dev tooling
This installs runtime dependencies from `pyproject.toml` and dev extras (including `ruff`, `pytest`, notebooks, etc.).
From you mesa directory....

```bash
pip install -e ".[dev]"
pip install pre-commit
```

### 5) Enable pre-commit hooks
```bash
pre-commit install
pre-commit run --all-files
```

### 6) Run Ruff manually (optional but recommended)
```bash
ruff check .
```

---

**We are looking forward to seeing you on the 26th of February.**
