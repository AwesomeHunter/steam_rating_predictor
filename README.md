# Steam Rating Predictor

A small machine-learning project that predicts Steam game rating.

The main workflow is implemented in `SteamRatingPredictor.ipynb`.

## Dataset (Git LFS)

The dataset file (`games.json`) is stored with Git LFS.

Install Git LFS (Ubuntu/Debian):

```bash
sudo apt update
sudo apt install git-lfs
git lfs install
```

After cloning the repository, download LFS files:

```bash
git lfs pull
```

## Quick Start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The notebook includes a baseline predictor and multiple regression models, with PCA + KNN as the main approach.
