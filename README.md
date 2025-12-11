# quick-pp_training

Applied Petrophysics with Python — workshop materials and example notebooks.

**Contents**
- Notebooks covering basic petrophysics workflows (data loading, QC, lithology, porosity, permeability, water saturation, reservoir summary).
- Example LAS files in `notebooks/data/` used for exercises.

**Prerequisites**
- Python 3.10+ recommended
- Git (for cloning the repository)

**1) Clone the repository**

First, clone this repository to your local machine:

```
git clone https://github.com/imranfadhil/quick-pp_training.git
cd quick-pp_training
```

**2) Create a Python environment**

This project uses the `uv` Python helper for creating and managing virtual environments. The steps below are tailored for Windows `cmd.exe`.

- Install `uv` (if not already installed):


- Create a virtual environment named `.venv` (example):

```
uv venv --python 3.11
```

- Activate the environment:

```
.venv\Scripts\activate
```

- Install the project dependencies (using `uv`'s pip wrapper or the activated pip):

```
uv pip install -r requirements.txt
```

Notes:
- `uv` exposes convenient entry points but exact subcommands can vary by `uv` version. If a `uv` command fails, run `uv --help`.
- Activating the created `.venv` then using `pip` is always a reliable fallback.


**3) Troubleshooting & tips**
- If imports fail, confirm the environment is activated (`.venv\Scripts\activate`).
- Upgrade pip if installation issues occur: `uv pip install -U pip`.
- If notebooks can't find data files, confirm Jupyter's working directory is the repository root or use explicit paths (for example, `notebooks/data/A/15-9-19-A.las`).
- To convert a notebook to HTML: `jupyter nbconvert --to html notebooks/01_python_101.ipynb`.
