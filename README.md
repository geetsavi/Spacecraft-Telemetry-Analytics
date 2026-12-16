# Spacecraft Telemetry Analytics

**Statistical Modelling | Stochastic Processes | Constrained Optimization | Quantum Computing**

A Python-based engineering analytics project exploring statistical estimation, uncertainty modelling, spacecraft telemetry behaviour, constrained numerical optimization, and quantum simulation using NASA InSight Entry, Descent and Landing (EDL) data.

The project implements a collection of computational methods for extracting information from spacecraft trajectory observations, characterizing multivariate velocity behaviour, modelling state transitions, and evaluating constrained parameter estimation.

It also includes a quantum computing experiment implementing the **CHSH formulation of Bell's Inequality** using Qiskit Aer.

---

## Overview

Spacecraft telemetry contains measurements that can be affected by sensor uncertainty, correlated variables, changing system states, and operational constraints.

This project explores how mathematical and computational techniques can be applied to these challenges using real mission trajectory data.

The implementation focuses on five technical components:

- **Uncertainty-weighted estimation:** Applying Weighted Least Squares (WLS) to estimate a trajectory trend while accounting for measurement uncertainty.
- **Multivariate statistical modelling:** Characterizing relationships between three velocity variables using a multivariate Gaussian distribution.
- **Stochastic state modelling:** Constructing a Markov chain to represent transitions between spacecraft speed states.
- **Constrained numerical optimization:** Using L-BFGS-B to estimate model parameters subject to data-derived bounds.
- **Quantum simulation:** Implementing a Bell-state-based CHSH experiment and evaluating measured correlations against classical and quantum theoretical limits.

The repository is intended as a computational prototype and technical exploration of methods relevant to aerospace data analysis, statistical engineering, and quantum computing.

---

## Dataset

**Source:** NASA InSight Entry, Descent and Landing (EDL) trajectory dataset.

Official dataset reference:

https://pdsatmospheres.nmsu.edu/data_and_services/atmospheres_data/INSIGHT/insight_edl.html

### Dataset characteristics

| Property | Value |
|---|---|
| Mission | NASA InSight |
| Dataset | Entry, Descent and Landing trajectory data |
| Observations | 41,855 |
| Variables | 52 columns |
| Original sampling interval | 0.005 seconds |
| Sampling frequency | 200 Hz |
| Additional reference data | Ancillary spacecraft parameters |

The dataset contains time-indexed trajectory observations and associated numerical measurements. Ancillary parameters are also used to cross-check the spacecraft's initial position and velocity.

### Data preparation

The processing workflow includes:

- Loading the NASA trajectory dataset using Pandas.
- Handling missing-value indicators.
- Inspecting all 52 columns.
- Computing descriptive statistics.
- Checking data validity and numerical consistency.
- Extracting selected position, velocity, and uncertainty variables.
- Comparing initial trajectory observations against ancillary mission parameters.

**Note:** The analytical notebook currently uses provisional mappings for selected numerical column indices. These mappings must be verified against the official NASA dataset documentation before interpreting all derived values as validated physical measurements.

---

## Technical Implementation

### 1. Weighted Least Squares Estimation

**Objective:** Estimate a linear trajectory trend while incorporating measurement uncertainty.

The implementation uses inverse-variance weighting:

wᵢ = 1 / σᵢ²

The fitted parameters minimize:

J(β) = ∑ᵢ₌₁ⁿ wᵢ(yᵢ − β₀ − β₁tᵢ)²


Implementation details:

- Extracts time, selected position observations, and corresponding uncertainty values.
- Removes invalid measurements and non-positive uncertainty values.
- Constructs a weighted design matrix.
- Solves the weighted least-squares system using NumPy's linear algebra routines.
- Calculates weighted R-squared.
- Generates fitted trajectory and residual plots.

**Observed output:**

| Metric | Result |
|---|---:|
| Valid observations | 41,855 |
| Estimated intercept | -3,483,520.4543 |
| Estimated slope | 541.8363 |
| Weighted R-squared | 0.994254 |

The result indicates a strong fit under the implemented weighted linear model. It should not be interpreted as a general trajectory prediction accuracy or out-of-sample performance measurement.

### 2. Multivariate Gaussian Modelling

**Objective:** Characterize the joint statistical behaviour and correlations of three selected velocity variables.

The implementation estimates:

- Mean vector.
- Covariance matrix.
- Correlation matrix.
- Multivariate Gaussian samples.

A fitted Gaussian distribution is used to generate 5,000 simulated observations.

**Observed correlation structure:**

| Variable Pair | Correlation |
|---|---:|
| X – Y | -0.853842 |
| X – Z | 0.871364 |
| Y – Z | -0.998001 |

**Implementation outputs:**

- Velocity distribution histogram.
- Correlation heatmap.
- Actual observations versus Gaussian-generated samples.
- Mean and covariance estimates.

This component provides a statistical representation of the selected variables. The Gaussian assumption is a modelling choice and requires additional goodness-of-fit testing before being used as a validated uncertainty model.

### 3. Markov Chain State Modelling

**Objective:** Represent changes in spacecraft speed using a discrete stochastic state model.

The resultant speed is calculated from the three selected velocity components:

v = √(vₓ² + vᵧ² + v₂²)


The observations are divided into three quantile-based states:

- Low Speed
- Medium Speed
- High Speed

Transition counts are converted into a row-normalized transition probability matrix.

**Observed transition matrix:**

| Current State | Low | Medium | High |
|---|---:|---:|---:|
| Low | 1.0000 | 0.0000 | 0.0000 |
| Medium | 0.0001 | 0.9999 | 0.0000 |
| High | 0.0000 | 0.0001 | 0.9999 |

The implementation also generates a simulated sequence of future states using the estimated transition probabilities.

**Important observation:** The transition matrix is highly diagonal at the original sampling resolution. This indicates strong state persistence in the discretized sequence, but does not establish strong predictive performance. Evaluation against a persistence baseline and alternative sampling intervals would be necessary.

### 4. Constrained Numerical Optimization

**Objective:** Estimate trajectory-model parameters while enforcing a data-derived slope constraint.

The implementation uses:

- SciPy optimization.
- L-BFGS-B.
- A weighted squared-error objective.
- Bounds derived from the 5th and 95th percentiles of local slope estimates.

The optimization is initialized using the earlier WLS parameter estimates.

**Observed output:**

| Metric | Result |
|---|---:|
| Lower slope bound | 228.37 |
| Upper slope bound | 668.19 |
| Optimized slope | 541.8363 |
| Optimization status | Successful |
| Constrained weighted R-squared | 0.994254 |

The constrained optimizer converged to the same solution as the WLS model.

This demonstrates successful optimization under the selected bounds, but does not demonstrate an improvement in fit quality over the original WLS estimate.

### 5. Quantum Computing: Bell's Inequality and CHSH Experiment

**Objective:** Implement and simulate a quantum correlation experiment using Qiskit.

The implementation constructs an entangled two-qubit Bell state using:

- Hadamard gate.
- Controlled-NOT gate.
- Parameterized measurement rotations.
- Computational-basis measurements.

Four measurement settings are evaluated to calculate the CHSH parameter:

\[
S=E(A_0,B_0)+E(A_0,B_1)+E(A_1,B_0)-E(A_1,B_1)
\]

Each measurement setting is evaluated using 20,000 simulation shots.

**Measured results:**

| Measurement | Correlation |
|---|---:|
| E(A0, B0) | 0.6989 |
| E(A0, B1) | 0.7053 |
| E(A1, B0) | 0.7168 |
| E(A1, B1) | -0.7034 |
| Absolute CHSH S | **2.8244** |

The measured result is compared against:

| Reference | CHSH value |
|---|---:|
| Classical bound | 2 |
| Simulated result | 2.8244 |
| Quantum theoretical maximum | 2.8284 |

The simulation produces a CHSH value above the classical bound and close to the theoretical quantum maximum.

**Implementation environment:** Qiskit Aer simulator.

This is a simulator-based quantum experiment, not a physical quantum hardware execution. It is included as a separate quantum computing module rather than as a component of the spacecraft trajectory estimator.

---

## Trajectory Data Validation and Visualization

The notebook also includes a descriptive trajectory-data preparation workflow using NASA ancillary parameters.

Implemented operations include:

- Extraction of three-dimensional position and velocity vectors.
- Extraction of corresponding uncertainty variables.
- Temporal subsampling at a nominal 0.5-second interval.
- Validation of time ordering and sampling consistency.
- Cross-checking the initial position and velocity against ancillary reference values.
- Calculation of altitude relative to the Mars reference radius.
- Two-dimensional altitude-versus-time visualization.
- Three-dimensional trajectory visualization.

**Observed validation outputs:**

| Parameter | Result |
|---|---:|
| Selected observations | 419 |
| Mean time interval | 0.5000007 seconds |
| Initial altitude | 126.01 km |
| Final altitude | 5.7384 km |
| Entry mass from ancillary data | 605.648 kg |

The initial position and velocity differences between the first selected dataset observation and ancillary reference values were also calculated.

This section performs trajectory-data preparation and validation; it should not be confused with a complete physics-based re-entry trajectory simulator.

---

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core implementation |
| NumPy | Numerical computation and matrix operations |
| Pandas | Dataset processing and analysis |
| SciPy | Numerical optimization |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Qiskit | Quantum circuit construction |
| Qiskit Aer | Quantum circuit simulation |
| Jupyter Notebook / Google Colab | Interactive execution environment |

---

## Repository Outputs

The notebook generates the following analytical outputs:

| Output | Description |
|---|---|
| `final_research_summary.csv` | Summary of implemented experiments |
| `gaussian_covariance_matrix.csv` | Estimated covariance matrix |
| `markov_transition_matrix.csv` | Estimated state transition probabilities |
| `model_parameters.csv` | WLS, optimization, and CHSH parameters |

Visual outputs include fitted trajectory plots, residual plots, velocity distributions, correlation heatmaps, Markov transition heatmaps, altitude profiles, 3D trajectory visualizations, and CHSH comparison charts.

---

## Engineering and Industry Relevance

The methods implemented in this project are relevant to several engineering and computational domains.

**Aerospace and telemetry analytics**
- Statistical analysis of spacecraft trajectory measurements.
- Measurement-uncertainty-aware parameter estimation.
- Multivariate sensor-variable correlation analysis.
- Trajectory data validation and visualization.

**Reliability and industrial monitoring**
- Statistical characterization of sensor measurements.
- Discrete-state modelling of system behaviour.
- Transition-probability analysis for monitoring workflows.

**Numerical and optimization engineering**
- Weighted parameter estimation.
- Bound-constrained numerical optimization.
- Residual analysis and model diagnostics.

**Quantum computing**
- Quantum circuit construction.
- Entangled-state simulation.
- Measurement correlation analysis.
- CHSH inequality evaluation.

These are potential application areas for the techniques explored. The current implementation is a research and engineering analytics prototype, not a deployed aerospace navigation or operational monitoring system.

---

## Limitations and Further Engineering Work

The current implementation establishes a foundation for further development. Several areas require additional validation before operational use:

- Verify every selected NASA column mapping against the official data dictionary.
- Evaluate WLS against ordinary least squares and chronological holdout observations.
- Perform Gaussian goodness-of-fit and distributional validation.
- Evaluate Markov predictions against persistence baselines and alternative sampling intervals.
- Investigate the effect of alternative constraint bounds on optimization results.
- Add reproducible multi-seed and shot-count experiments for the CHSH simulation.
- Improve notebook portability by separating Google Colab-specific file uploads from the analytical pipeline.
- Add automated tests, configuration management, and structured result logging.

The current results should be interpreted within the assumptions and scope of the implemented experiments.

---

## Execution

The original implementation was developed in Google Colab.

1. Open the notebook in Google Colab.
2. Download the required NASA EDL trajectory and ancillary parameter files from the official dataset source.
3. Upload the required files when prompted by the notebook.
4. Install the dependencies listed in the notebook.
5. Execute the cells in sequence.
6. Review the generated plots, numerical outputs, and exported CSV files.

### Dependencies

The core implementation uses:

- numpy
- pandas
- scipy
- matplotlib
- seaborn
- scikit-learn
- qiskit
- qiskit-aer

---

## Project Scope

This repository presents an implementation of statistical modelling, stochastic analysis, constrained numerical optimization, trajectory-data validation, and quantum circuit simulation using spacecraft EDL telemetry.

The emphasis is on computational implementation, mathematical modelling, numerical outputs, and engineering interpretation.

**Project category:** Aerospace Data Analytics | Statistical Computing | Numerical Optimization | Quantum Simulation

**Primary language:** Python

**Execution environment:** Google Colab / Jupyter Notebook
