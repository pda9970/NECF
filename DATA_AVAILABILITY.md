# Data Availability

This repository contains the analysis code only.

The raw student response data used in the study are not included here because they are not publicly distributable. They will be made available to reviewers and other researchers **on reasonable request** to the corresponding author.

## What to request

To reproduce the analyses, the following files are needed:

1. **Item-level response file** (CSV)
   - Long-format with columns: `IDCode`, `orig_order`, `response`, `response_time_sec`
   - Optional: `sex` for external validity checks

2. **Subject-wise marks file** (Excel)
   - Columns: student ID, `S1`..`S6` (or similar subject mark columns), optional total

## How to provide data at runtime

The scripts accept data paths either via command-line argument or environment variable:

```bash
# Numeric baseline
python cluster_knowledge_trajectories.py /path/to/itemwise.csv
# or
export ITEMWISE_PATH=/path/to/itemwise.csv
python cluster_knowledge_trajectories.py

# Subject-wise analysis
python subjectwise_by_cluster.py /path/to/marks.xlsx
# or
export MARKS_PATH=/path/to/marks.xlsx
python subjectwise_by_cluster.py
```

All generated outputs (figures, diagnostics, cluster labels) are written next to the input data or under the repository root when the pipeline is run.
