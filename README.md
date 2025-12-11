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

```
python -m pip install --user uv
```

- Create a virtual environment named `.venv` (example):

```
uv venv create .venv
```

- Activate the environment:

```
.venv\Scripts\activate
```

- Install the project dependencies (using `uv`'s pip wrapper or the activated pip):

```
uv pip install -r requirements.txt
# or, after activation
pip install -r requirements.txt
```

Notes:
- `uv` exposes convenient entry points but exact subcommands can vary by `uv` version. If a `uv` command fails, run `uv --help`.
- Activating the created `.venv` then using `pip` is always a reliable fallback.

**3) Register the environment as a Jupyter kernel (optional but recommended)**

```
uv pip install ipykernel
uv python -m ipykernel install --user --name quick-pp_training --display-name "Python (quick-pp_training)"
```

After this you can pick `Python (quick-pp_training)` from the Jupyter kernel menu.

**4) Running the notebooks**

Start JupyterLab or Notebook from the activated environment and open files in the `notebooks/` folder:

```
jupyter lab
# or
jupyter notebook
```

Open notebooks like `notebooks/01_python_101.ipynb` and run cells top-to-bottom.

**5) Quick start (copy-paste) — Windows `cmd.exe`**

```
git clone https://github.com/imranfadhil/quick-pp_training.git
cd quick-pp_training
python -m pip install --user uv
uv venv create .venv
.venv\Scripts\activate
uv pip install -r requirements.txt
uv pip install ipykernel
uv python -m ipykernel install --user --name quick-pp_training --display-name "Python (quick-pp_training)"
jupyter lab
```

**6) Troubleshooting & tips**
- If imports fail, confirm the environment is activated (`.venv\Scripts\activate`).
- Upgrade pip if installation issues occur: `python -m pip install -U pip`.
- If notebooks can't find data files, confirm Jupyter's working directory is the repository root or use explicit paths (for example, `notebooks/data/A/15-9-19-A.las`).
- To convert a notebook to HTML: `jupyter nbconvert --to html notebooks/01_python_101.ipynb`.
