# Study 2 – Narrative Embeddings and Student Knowledge Trajectories

This repository contains the analysis code for the study. Raw data and generated figures are **not** included; data are available on request (see `DATA_AVAILABILITY.md`).

The pipeline uses encoder-only sentence-transformer models (`all-mpnet-base-v2`, `all-MiniLM-L6-v2`) to embed per-student narratives, then clusters the embeddings and compares them to a numeric GMM baseline and subject-wise marks.

## Repository structure

- `cluster_knowledge_trajectories.py` — numeric baseline pipeline (features, clustering, diagnostics, figures).
- `subjectwise_by_cluster.py` — links numeric clusters to subject marks and produces cluster profiles.
- `compare_models_final.py` — aggregates metrics across templates/models and ranks combinations.
- `narrative_embedding_clustering/` — narrative embedding pipeline.
  - `01_build_narratives.py`
  - `02_compute_embeddings.py`
  - `03_cluster_embeddings.py`
  - `04_compare_with_gmm_bic.py`
  - `05_visualize_embeddings.py`
  - `06_plot_metrics.py`
  - `07_run_all_models.py`
  - `config.py`
  - `generate_rebuttal_figures.py`
  - `reviewer_ablation.py`
- `requirements.txt` — Python dependencies.
- `DATA_AVAILABILITY.md` — how to request data and provide it at runtime.

## Installation

Tested with Python 3.10+.

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

## Running the code

The scripts expect the data files to be supplied at runtime. They are **not** bundled in the repository.

```bash
# 1. Numeric baseline
python cluster_knowledge_trajectories.py /path/to/itemwise.csv
#    or: set ITEMWISE_PATH=/path/to/itemwise.csv

# 2. Subject-wise analysis
python subjectwise_by_cluster.py /path/to/marks.xlsx
#    or: set MARKS_PATH=/path/to/marks.xlsx

# 3. Narrative embedding pipeline
cd narrative_embedding_clustering
python 07_run_all_models.py
#    or run step-by-step: 01, 02, 03, 04, 05
```

Generated outputs are written to:
- `diagnostics/` and `figures/` for the numeric pipeline
- `narrative_embedding_clustering/outputs/` and `narrative_embedding_clustering/figures/` for the narrative pipeline

## Data availability

See `DATA_AVAILABILITY.md`.
