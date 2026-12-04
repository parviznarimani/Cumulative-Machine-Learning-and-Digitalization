# Intelligent Grinding Digitalization Platform

**MATLAB application source code | Cumulative Machine Learning and Digitalization**

![MATLAB](https://img.shields.io/badge/Platform-MATLAB-orange) ![Task](https://img.shields.io/badge/Task-Surface%20Roughness%20Prediction-b42335) ![License](https://img.shields.io/badge/License-MIT-blue)

[Research overview](../README.md) · [Experimental datasets](../Data%20Set/) · [Application demonstration and media](../Media/README.md)

## 1. Overview

The Intelligent Grinding Digitalization Platform is a MATLAB App Designer–based research application for data-driven surface roughness prediction in grinding processes. The application integrates heterogeneous experimental datasets, machine-learning model development, statistical performance evaluation and interactive prediction within a unified graphical user interface (GUI).

The software, distributed as `alvyngrinder.mlapp`, accompanies the research project *Cumulative Machine Learning and Digitalization Insights into Grinding Processes with Multi-Alloy and Multi-Cooling Variability*. Its scientific objective is to incorporate workpiece alloy and cooling conditions alongside conventional grinding parameters in a single predictive framework for surface roughness, $R_z$ (µm).

## 2. Application demonstration

[**Watch the application demonstration (MP4)**](../Media/Application%20of%20Intelligent%20Machining.mp4)

*Video 1. Interactive execution of the Intelligent Grinding Digitalization Platform.*

## 3. Computational architecture

<p align="center">
  <img src="../Media/Intelligent%20Grinding%20Digitalization%20Platform%20Diagram.png" alt="Computational architecture of the Intelligent Grinding Digitalization Platform" width="900">
</p>
<p align="center"><em>Figure 1. Computational architecture integrating cumulative data processing, machine-learning evaluation and surface roughness prediction.</em></p>

The platform comprises three functional engines: cumulative data integration, machine-learning development and prediction. The App Designer interface coordinates the workflow, while separate MATLAB functions implement model evaluation and user-input prediction.

## 4. Source-code organization

```text
Application source directory/
├── alvyngrinder.mlapp
├── readingDefaultData.m
├── ANN.m
├── ANNCalculator.m
├── Ensemble.m
├── EnsembleCalculator.m
├── GPR.m
├── GPRCalculator.m
├── KNearest.m
├── KNearestCalculator.m
├── SVR.m
├── SVRCalculator.m
├── accuracyAnalysis.m
├── MBDFCalculator.m
├── defaultFolder/
│   ├── Aluminum.xlsx
│   ├── Inconel.xlsx
│   ├── Steel.xlsx
│   └── allDatasetHere/
└── media/
```

*Listing 1. Application source organization documented in the prior software review.*

| Component | Computational responsibility |
|---|---|
| `alvyngrinder.mlapp` | Application entry point and graphical interface |
| `readingDefaultData.m` | Excel import, cumulative dataset assembly and partitioning |
| `ANN.m`, `Ensemble.m`, `GPR.m`, `KNearest.m`, `SVR.m` | Model development and evaluation |
| `*Calculator.m` | Model-specific prediction from user-defined parameters |
| `accuracyAnalysis.m` | Statistical performance indicators |
| `MBDFCalculator.m` | Additional model evaluation and selection calculation |
| `defaultFolder/` | Default experimental Excel datasets |
| `media/` | Local graphical resources required by the GUI |

*Table 1. Responsibilities of the application components.*

## 5. Experimental data and input schema

The default workflow reads three Excel datasets using MATLAB `readtable` and concatenates compatible tables vertically. The research manuscript reports 293 consolidated observations, ten predictors and one continuous target. The current workbook row counts have not been independently rechecked.

| Predictor | Type | Reported experimental domain |
|---|---|---|
| Alloy type | Categorical | Inconel 738, UNS S34700, AA6061 |
| Grinding wheel type | Categorical | WA60K9V, 180K6, 80L6(2), 120I8(8) |
| Wheel speed | Numerical | 30–47 m/s |
| Work speed | Numerical | 1.5, 4.5, 15 m/min |
| Depth of grinding | Numerical | 5–65 µm |
| Dresser type | Categorical | Single / four-edge |
| Dressing feed | Numerical | 50–600 mm/min |
| Depth of dressing pass | Numerical | 2–40 µm |
| Specific removal rate | Numerical | 7.5–450 mm²/min |
| Cooling type | Categorical | Dry, Wet, Fluid, MQL, MQL1, MQL2 |
| **Surface roughness ($R_z$)** | **Continuous target** | **0.4–7.85 µm** |

*Table 2. Predictor and response domains reported in the research manuscript; these are not a fully crossed experimental design.*

For custom datasets, retain compatible column names, order, types, units and categorical labels across all workbooks. The documented loader expects the response in the final column. Preserve the existing schema or update the loader and calculator functions consistently.

## 6. Machine-learning implementation

| Approach | Training module | Prediction module | Documented application configuration |
|---|---|---|---|
| Artificial Neural Network (ANN) | `ANN.m` | `ANNCalculator.m` | `fitrnet`; two 15-neuron hidden layers; ReLU; standardization; 1000 iterations |
| Ensemble learning | `Ensemble.m` | `EnsembleCalculator.m` | LSBoost; regression trees; learning rate 0.1 |
| Gaussian Process Regression (GPR) | `GPR.m` | `GPRCalculator.m` | Rational quadratic kernel; constant basis; standardization |
| K-Nearest Neighbors (KNN) | `KNearest.m` | `KNearestCalculator.m` | 9 neighbors; Minkowski distance; exhaustive search; standardization |
| Support Vector Regression (SVR) | `SVR.m` | `SVRCalculator.m` | Third-order polynomial kernel; automatic kernel scale; data-dependent epsilon and box constraint |

*Table 3. Model-specific modules and settings documented in the earlier software review.*

The application documentation describes an 85% training / 15% holdout testing partition and five-fold cross-validation. These configurations should not be confused with the Bayesian-optimized settings reported in the research manuscript.

```mermaid
flowchart TD
    A([Launch App Designer application]) --> B[Load and consolidate Excel datasets]
    B --> C[85% training / 15% testing]
    C --> D[Train candidate models and cross-validate]
    D --> E[Evaluate holdout predictions and compare metrics]
    E --> F[Select prediction model]
    G[User-defined grinding parameters] --> H[Model-specific calculator]
    F --> H
    H --> I([Predicted surface roughness Rz])
    classDef core fill:#252830,color:#fff,stroke:#252830;
    classDef result fill:#b42335,color:#fff,stroke:#b42335;
    class A,D,F core;
    class I result;
```

*Figure 2. Conceptual execution workflow from application initialization to surface roughness estimation.*

## 7. Performance evaluation

The documented `accuracyAnalysis.m` module reports correlation, coefficient of determination, MSE, RMSE, MAE, MAPE, SMAPE and percentage-accuracy summary statistics. The `MBDFCalculator.m` module provides an additional evaluation calculation using training and testing responses and corresponding predictions.

Representative regression metrics are:

$$R^2=1-\frac{\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}{\sum_{i=1}^{n}(y_i-\bar{y})^2}$$

$$RMSE=\sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}$$

$$MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|$$

Here, $y_i$ is the measured response, $\hat{y}_i$ the predicted response, $\bar{y}$ the measured mean and $n$ the number of observations. Percentage-based metrics require appropriate handling of zero denominators.

## 8. Installation and execution

### Requirements

- MATLAB with App Designer.
- Statistics and Machine Learning Toolbox.
- A MATLAB release supporting `fitrnet` and the other model functions.
- Access to the default Excel workbooks and local `media/` resources.

The minimum tested MATLAB release and operating-system compatibility have not been established.

### Clone the repository

```bash
git clone https://github.com/parviznarimani/Cumulative-Machine-Learning-and-Digitalization.git
cd "Cumulative-Machine-Learning-and-Digitalization/Application source directory"
```

### Launch the application

Open MATLAB and set its Current Folder to `Application source directory`. Alternatively, from the repository root in MATLAB:

```matlab
cd('Application source directory');
open('alvyngrinder.mlapp');
```

In App Designer, select **Run**. Keep the `defaultFolder/` and `media/` directories alongside the application; the documented loader uses paths relative to MATLAB's current working directory.

### Prediction workflow

1. Initialize the GUI and load the default experimental datasets.
2. Train and evaluate the available machine-learning models.
3. Compare their performance and select an appropriate model.
4. Enter the desired grinding parameters using the interface.
5. Execute the prediction and inspect the estimated surface roughness in µm.

## 9. Reproducibility and implementation limitations

- The earlier source review reports a `fitcknn` call in `KNearest.m`. This is a classification estimator, not a continuous regression estimator; audit the KNN implementation before using it for quantitative roughness prediction.
- The documented ANN architecture and SVR kernel differ from the manuscript's optimized settings. Exact reproduction of the paper requires aligning model configurations and validation procedures.
- Record MATLAB release, toolbox versions, random seed, dataset version, partition indices and model settings for reproducible experiments.
- Ensure preprocessing and model selection do not use holdout responses during training. Consider grouped or external validation to assess transfer across alloys and experimental campaigns.
- SHAP analysis and potential SQL connectivity are described in the research manuscript; their integration into the distributed application has not been verified.
- Predictions outside represented experimental conditions require independent validation. The application is a research decision-support tool, not a certified industrial process controller.

## 10. Scientific attribution and license

When using the software, datasets or methodology, cite the associated research manuscript and the [main repository](../README.md). Consult the main README for scientific references and publication details.

The repository is distributed under the [MIT License](../LICENSE), subject to any separately applicable dataset rights.

---

*Technical documentation accompanying the Cumulative Machine Learning and Digitalization research project.*
