# FGCR: Bayesian Networks under Conditioning

This repository provides the FGCR algorithm and its Numba-accelerated implementation for constructing minimal I-maps of conditional models of Bayesian networks. It includes experiments on structural agreement with ROS, runtime performance, conditional probability inference, and conditional causal effect estimation.

## 1. Environment and Dependencies

All experiments run on a CPU using Python 3.11.15.

```bash
conda create -n fgcr python=3.11.15 -y
conda activate fgcr
python -m pip install numpy pandas networkx numba matplotlib openpyxl jupyterlab nbconvert ipykernel
python -m ipykernel install --user --name fgcr --display-name "Python (FGCR)"
```

## 2. Data Preparation

Place the following files in the `data/` directory at the project root:

- Benchmark networks: `asia.bif`, `insurance.bif`, `alarm.bif`, `win95pts.bif`, `andes.bif`, and `munin.bif`, available from the [bnlearn Bayesian Network Repository](https://www.bnlearn.com/bnrepository/).
- `alarm_frozen_protocol.json`: network structure, topological orders, query settings, and fixed experimental protocol for the ALARM network.
- `alarm_parameter_sets.xlsx`: 100 fixed sets of conditional probability tables (CPTs) for the ALARM experiments.

Random DAGs and finite-sample simulation data are generated automatically. No additional preprocessing is required. Keep the fixed protocol and parameter sets unchanged to reproduce the experiments.

## 3. Reproducing Experiments

Run all notebooks from the project root using the `Python (FGCR)` kernel. Open the corresponding notebook and select **Run All**, or execute the complete experiment suite from the command line:

```bash
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=fgcr --ExecutePreprocessor.timeout=-1 --output-dir=executed 00_FGCR_Common_Core.ipynb FGCR_ROS_Numba_consistency.ipynb FGCR_ROS_Numba_runtime.ipynb 01_Known_Parameter_Inference.ipynb 02_Finite_Sample_Inference.ipynb 03_Known_CPT_Causal_Effect.ipynb 04_Finite_Sample_Causal_Effect.ipynb
```

Results are automatically saved to `result/`. All output paths below are relative to this directory.

| Experiment | Notebook | Main Outputs |
| --- | --- | --- |
| Common core self-check | `00_FGCR_Common_Core.ipynb` | `00_fgcr_common_core_selfcheck.xlsx` |
| Structural agreement | `FGCR_ROS_Numba_consistency.ipynb` | `FGCR_ROS_Numba_consistency/` |
| Runtime comparison | `FGCR_ROS_Numba_runtime.ipynb` | `FGCR_ROS_Numba_runtime/` |
| Conditional probability inference with known CPTs | `01_Known_Parameter_Inference.ipynb` | `01_known_parameter_inference.xlsx`, `01_known_parameter_bias.png` |
| Finite-sample conditional probability inference | `02_Finite_Sample_Inference.ipynb` | `02_finite_sample_inference.xlsx`, `02_finite_sample_bias_rmse.png` |
| Conditional causal effects with known CPTs | `03_Known_CPT_Causal_Effect.ipynb` | `causal_effect/01_known_cpt/` |
| Finite-sample conditional causal effect estimation | `04_Finite_Sample_Causal_Effect.ipynb` | `causal_effect/02_finite_sample/` |

The runtime experiment generates `sparse_summary.csv`, `dense_summary.csv`, `standard_summary.csv`, `figures/random_runtime_ratios.png`, and `figures/standard_runtime_times.png`. The causal effect experiments generate CSV summaries and error plots, including `all_N_summary_formal_rep100.csv` for the finite-sample experiment.

### Expected Results

| Metric | Reference Result |
| --- | ---: |
| Structural agreement on random DAGs | 1,980 / 1,980 |
| Structural agreement on benchmark networks | 720 / 720 |
| Maximum absolute error of FGCR conditional probabilities with known CPTs | 3.89 × 10⁻¹⁶ |
| Maximum absolute error of FGCR conditional causal effects with known CPTs | 1.39 × 10⁻¹⁶ |

Reference values are taken from saved experimental outputs. Finite-sample experiments report bias and root mean squared error (RMSE). Runtime experiments report paired runtime ratios with 95% bootstrap confidence intervals. Actual runtimes depend on the hardware and software environment.

## 4. Repository Structure

```text
FGCR/
├── README.md
├── data/                              # Benchmark networks and fixed experimental inputs
├── 00_FGCR_Common_Core.ipynb           # Shared algorithms, probability computations, and self-checks
├── 01_Known_Parameter_Inference.ipynb  # Conditional probability inference with known CPTs
├── 02_Finite_Sample_Inference.ipynb    # Finite-sample conditional probability inference
├── 03_Known_CPT_Causal_Effect.ipynb    # Conditional causal effects with known CPTs
├── 04_Finite_Sample_Causal_Effect.ipynb # Finite-sample conditional causal effect estimation
├── FGCR_ROS_Numba_consistency.ipynb    # Structural agreement verification
├── FGCR_ROS_Numba_runtime.ipynb        # Runtime comparison
├── result/                            # Generated experimental results and figures
└── checkpoints/                       # Generated experimental checkpoints
```

## 5. Experimental Configuration

Structural experiment parameters are specified in `ConsistencyConfig` and `RuntimeConfig`.

| Parameter | Structural Agreement | Runtime Comparison |
| --- | --- | --- |
| Number of nodes in sparse DAGs | 50, 100, 200, 500, 1000 | 50, 100, 200, 500, 1000 |
| Mean in-degree parameter for sparse DAGs | 2, 4, 8 (only 2 when n ≥ 500) | 2, 4, 8 |
| Number of nodes in dense DAGs | — | 50, 100, 200 |
| Edge probability for dense DAGs | — | 0.05, 0.20, 0.40 |
| Independent DAGs per configuration | 10 | 10 |
| Conditioning-set proportion | 0.10, 0.30, 0.50 | 0.10, 0.20, 0.30 |

ALARM experiment parameters are specified in `data/alarm_frozen_protocol.json`, the common core notebook, and the `CAUSAL_*` constants in the causal effect notebooks.

| Parameter | Full Experiment Setting |
| --- | --- |
| Number of CPT parameter sets | 100 |
| Number of topological orders | 4 |
| Sample sizes | 100, 500, 1000, 2500, 5000, 7500, 10000 |
| Repetitions per parameter set and sample size | 100 |
| BDeu equivalent sample size | 10 |
| Conditioning event | `PRSS=NORMAL, ECO2=NORMAL` |
| Probability query target | `INT=ONESIDED, DISC=TRUE, MVS=NORMAL` |
| Interventions for causal effect estimation | `do(SAO2=NORMAL)` and `do(SAO2=LOW)` |
| Causal effect target | `CCHL=HIGH, VLNG=ZERO` |

Full experiments use the default `formal` mode. For small-scale debugging, set the environment variable `FGCR_RUN_MODE=quick` for notebooks 01 and 02, or call `run_known_cpt(mode="quick")` and `run_sample_size(100, mode="quick")` in notebooks 03 and 04, respectively. Experiments support checkpoint reuse. Back up existing results and clear the corresponding checkpoints before rerunning experiments from scratch or changing configurations.
