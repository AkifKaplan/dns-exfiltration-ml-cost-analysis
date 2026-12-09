# Lightweight DNS Exfiltration Detection: Accuracy–Cost Analysis

**Computer Security · Group 6 · Eskişehir Osmangazi University (ESOGU)**

This academic project investigates lightweight machine-learning classification of DNS-based data exfiltration, comparing stateless and stateful representations and measuring the trade-off between detection performance and computational cost. The repository preserves the original experimental notebooks and archived outputs.

## Project highlights

- Binary classification (benign vs. attack) and three-class severity classification (benign, light, heavy).
- 36 original features and 35 engineered past-only temporal/behavioral features; reduction to a shared 10-feature representation.
- Logistic Regression, Linear SVM and Random Forest, including a compact 20-tree, depth-15 forest (RF20-D15).
- Five grouped development folds, reliability checks, controlled cost measurements, a frozen internal held-out evaluation and a supplementary feature-group ablation study.
- Feature computation and classifier cost are evaluated separately; no live raw-packet deployment is claimed.

## Results

The primary RF20-D15 model uses the frozen 10-feature list. The final internal grouped holdout has 145,567 rows; training uses 611,262 development rows.

| Task | Accuracy | Macro F1 | False-positive rate | Light recall |
|---|---:|---:|---:|---:|
| Binary | 96.802% | 96.685% | 5.197% | — |
| Three-class | 92.308% | 78.738% | 5.079% | 35.209% |

Source: [held-out results](results/s11/heldout_results.csv). Selective history computation reduced measured batch wall time by 44.79% and incremental sampled RSS by 70.06% relative to the 35-feature history computation in the controlled benchmark ([cost results](results/s10/history_cost_reduction.csv)). These are history-feature computation savings, not end-to-end raw-packet processing savings.

![Held-out confusion matrices](figures/s11/02_heldout_confusion_matrices.png)

![Accuracy–cost comparison](figures/s10/01_accuracy_vs_combined_cost.png)

### Limitations

The test set is an internal grouped holdout, not an independent capture or a forward-chronological forecast. Low light-attack recall and the observed false-positive rates limit operational readiness. All three final candidate models use stateful inputs. The supplementary ablation is development-only and uses a previously selected fixed feature list; its scores are not independent nested-CV estimates. The study does not benchmark live streaming ingestion or a deployed two-stage detector.

## Repository structure

```text
notebooks/    Original experiment notebooks (Stages 01–11 and 13)
demo/         Standalone demonstration and matching archived results ZIP
results/      Archived CSV tables and JSON experiment records
figures/      Archived experiment plots
docs/         Final report and English presentation (public-sharing copies)
requirements.txt
.gitignore
```

## Experiment workflow

| Stage | Notebook | Purpose |
|---|---|---|
| 01 | [01_exploratory_data_analysis.ipynb](notebooks/01_exploratory_data_analysis.ipynb) | Exploratory Data Analysis (EDA) |
| 02 | [02_data_preprocessing.ipynb](notebooks/02_data_preprocessing.ipynb) | Data Preprocessing |
| 03 | [03_baseline_model_training.ipynb](notebooks/03_baseline_model_training.ipynb) | Baseline Model Training |
| 04 | [04_feature_engineering.ipynb](notebooks/04_feature_engineering.ipynb) | Temporal and Behavioral Feature Engineering |
| 05 | [05_enhanced_model_training.ipynb](notebooks/05_enhanced_model_training.ipynb) | Enhanced Model Training |
| 06 | [06_reliability_analysis.ipynb](notebooks/06_reliability_analysis.ipynb) | Reliability Analysis |
| 07 | [07_feature_selection.ipynb](notebooks/07_feature_selection.ipynb) | Feature Selection and Stateless/Stateful Comparison |
| 08 | [08_model_optimization.ipynb](notebooks/08_model_optimization.ipynb) | Selected-feature model training and optimization |
| 09 | [09_computational_cost_analysis.ipynb](notebooks/09_computational_cost_analysis.ipynb) | Controlled Computational Cost Analysis |
| 10 | [10_accuracy_cost_tradeoff.ipynb](notebooks/10_accuracy_cost_tradeoff.ipynb) | Accuracy–Cost Trade-off Analysis |
| 11 | [11_final_heldout_evaluation.ipynb](notebooks/11_final_heldout_evaluation.ipynb) | Final Held-out Test |
| 12 | [12_feature_group_ablation.ipynb](notebooks/12_feature_group_ablation.ipynb) | Feature Group Ablation Study |

The stage numbering follows the supplied original experiment notebooks; Stage 12 is not part of this 12-notebook set.

## Quick start: view the demo

Open [the demonstration notebook](demo/dns-exfiltration-detection-project-demonstration.ipynb) on GitHub to inspect saved outputs, or run it in a Jupyter environment. It includes embedded, checksum-verified archived results and reference excerpts of the original experiment code. Running the demo displays and verifies archived results; it does not train models. No original dataset is needed for the demo. The matching [results archive](demo/DNS_Demo_Extended_Results.zip) is also included separately.

For local demo use, create a Python environment and install the dependencies:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Open the demo notebook and select **Run All**. The requirements file lists the directly used packages; only scikit-learn is pinned to the explicitly required version in the experiment notebooks. It is not an exact lockfile for the original Kaggle runtime.

## Reproduce the experiments

The original notebooks are designed for Kaggle and use `/kaggle/input` and `/kaggle/working` paths. Attach the cleaned Minimalistic version of [CIC-Bell-DNS-EXF2021 on Kaggle](https://www.kaggle.com/datasets/dhoogla/cicbelldnsexf2021). The benchmark is described by the [Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/dns-exf-2021.html).

Use the three original Parquet files (`minimalistic-clean-BenignExtra.parquet`, `minimalistic-clean-Heavy.parquet`, `minimalistic-clean-Light.parquet`). Follow each notebook's setup instructions in stage order; retain generated outputs and any required stage archives/checkpoints. Several notebooks explicitly enforce scikit-learn 1.6.1. The supplied source code, outputs and environment assumptions are unchanged. Full training can require substantial CPU time and memory. Raw datasets, serialized trained models and large intermediate files are not redistributed here; this package has not rerun the complete training pipeline.

## Documentation

- [Final project report](docs/final_report.pdf)
- [English project presentation](docs/final_presentation_EN.pdf)

The public-sharing PDF copies omit student numbers; the presentation's unused demo-video placeholder is removed. Research content and notebook outputs remain unchanged. No video is included.

## Authors

Kıvanç Bergama · Sefa Çelenk · Akif Kaplan

Group 6, Department of Computer Engineering, Eskişehir Osmangazi University.

## Data attribution and use

The dataset is credited to the Canadian Institute for Cybersecurity and the cleaned Kaggle distribution to dhoogla. See the report for the complete bibliography. This is an academic research artifact; no production security guarantee is made. No open-source license is assigned by this package; the authors should agree on licensing and publication permissions before public distribution.
