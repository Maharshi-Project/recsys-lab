# recsys-lab
Learning recommendation systems hands-on

## Setup

Requires Python 3.10+.

```bash
# 1. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install --upgrade pip
pip install -r requirement.txt
```

## Download the data

The notebooks use the [MovieLens 100K](https://grouplens.org/datasets/movielens/100k/) dataset, expected at `data/raw/ml-100k/`. The `data/` folder is git-ignored, so download it after cloning:

```bash
mkdir -p data/raw data/processed
curl -L -o data/raw/ml-100k.zip https://files.grouplens.org/datasets/movielens/ml-100k.zip
unzip -o data/raw/ml-100k.zip -d data/raw
rm data/raw/ml-100k.zip
```

Check it worked: `ls data/raw/ml-100k` should list `u.data`, `u.item`, `u.user`, etc.

## Run the notebooks

Open a notebook (e.g. `Day-01/exercises.ipynb`) in VS Code and select the `.venv` interpreter as the kernel. Run it from inside its `Day-XX/` folder, since it loads data from `../data/raw/ml-100k`.
