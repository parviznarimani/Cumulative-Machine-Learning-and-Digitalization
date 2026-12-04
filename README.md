# Cumulative Machine Learning and Digitalization Insights into Grinding Processes with Multi-Alloy and Multi-Cooling Variability

**Research repository | AlvynGrinder — Intelligent Grinding Digitalization Platform**

![MATLAB](https://img.shields.io/badge/MATLAB-App%20Designer-red) ![License](https://img.shields.io/badge/License-MIT-blue) ![Machine learning](https://img.shields.io/badge/Machine%20Learning-Regression-black)

## Abstract

Grinding is a complex and non‑homogeneous process influenced by multiple parameters, typically 8–15, that directly affect surface roughness and workpiece quality. This complexity is especially critical in high‑precision industries such as aerospace and medical device manufacturing. Yet, most studies remain limited to single‑alloy implementations, leaving a gap in cumulative approaches that treat alloy type as a variable predictor alongside other process parameters. This study addresses that gap by consolidating three grinding datasets, including Inconel 738, UNS S34700, and Aluminum AA6061, under diverse cooling conditions into a single dataset. A multi‑criteria decision‑making framework was used to harmonize 16 parameters, which resulted in 10 key predictors, including the novel parameters: alloy type and coolant type. The pre-processing and statistical analysis showed that classic approaches like N-Way ANOVA were inadequate for sophisticated machine learning methods. Machine learning models, namely Support Vector Regression, Gaussian Process Regression, Artificial Neural Networks, Ensemble methods, and k-Nearest Neighbors, were implemented with Bayesian hyperparameter tuning. Among them, the Ensemble model achieved the highest predictive accuracy (R2=0.83, mean accuracy=83% on testing), followed closely by GPR. SHAP-based sensitivity analysis confirmed the dominant influence of specific removal rate, grinding wheel type, and dressing speed, while validating alloy type and coolant type as significant contributors. Finally, the dataset, models, and sensitivity analysis were integrated into a user-friendly Intelligent Grinding Digitalization Platform. This tool offers parameter input, prediction, and interpretability and optimizes grinding operations for diverse alloys on a scale basis while enabling sustainable and intelligent production.

**Keywords: Grinding process, Data consolidation, Multi-criteria decision making, Machine learning, Surface roughness, Sustainable manufacturing**

## Application demonstration

### AlvynGrinder — Intelligent Grinding Digitalization Platform

[▶ Watch the application demonstration — open the repository Media directory](./Media/)

<!-- Replace the directory link above with the exact video file URL once confirmed. For inline GitHub playback, use a GitHub-hosted video attachment URL. -->

The demonstration accompanies the MATLAB App Designer application for predicting grinding surface roughness from user-defined process parameters.

## Table of contents

- [1. Introduction](#1-introduction)
- [2. Methods and materials](#2-methods-and-materials)
- [3. Results and discussion](#3-results-and-discussion)
- [4. Intelligent Grinding Digitalization Platform](#4-intelligent-grinding-digitalization-platform)
- [5. Repository architecture](#5-repository-architecture)
- [6. Installation and execution](#6-installation-and-execution)
- [7. Conclusion and future development](#7-conclusion-and-future-development)
- [8. Citation and references](#8-citation-and-references)
- [9. License](#9-license)

## 1. Introduction

Grinding is a finishing process whose surface quality depends on nonlinear interactions between workpiece material, abrasive wheel characteristics, dressing conditions, machining parameters and cooling strategies. Single-alloy models restrict the scope of prediction when production conditions change. This research investigates a cumulative approach that explicitly incorporates alloy and coolant type as predictors rather than treating them as fixed experimental conditions.

| Research characteristic | Scope |
|---|---:|
| Experimental campaigns | 3 |
| Consolidated observations | 293 |
| Initial grinding parameters | 16 |
| Final predictors | 10 |
| Quantitative / qualitative predictors | 6 / 4 |
| Target response | Surface roughness Rz (µm) |
| Machine-learning approaches | 5 |

### Research objectives

- Harmonize heterogeneous experimental grinding datasets using a structured multi-criteria decision-making (MCDM) procedure.
- Develop and compare predictive models across three alloy systems and multiple cooling conditions.
- Quantify the contribution of material, cooling, dressing and machining parameters.
- Translate the research into an interactive digital engineering application.

## 2. Methods and materials

### 2.1. Experimental campaigns

| Alloy | Experimental scope |
|---|---|
| Inconel 738 | Prompt 300–1000; single- and four-edge diamond dressing; wet and MQL conditions |
| UNS S34700 stainless steel | M7135A surface grinding; three grinding wheels; varying coolant and depth of cut |
| AA6061 aluminum | M7135A; three grinding wheels; compressed air, MQL and conventional fluid |

### 2.2. Cumulative methodology

The MCDM harmonization follows five rules: retain alloy type as a variable; preserve each source's fixed and variable parameters; treat a parameter as variable if it varies in any source; retain a fixed designation only when consistent across all sources; exclude study-specific parameters that cannot be harmonized.

```mermaid
flowchart TD
 A[Inconel 738] --> D[MCDM harmonization]
 B[UNS S34700] --> D
 C[AA6061] --> D
 D --> E[293 observations / 10 predictors]
 E --> F[Statistical preprocessing]
 F --> G[Machine learning and validation]
 G --> H[Taylor diagram and SHAP]
 H --> I[AlvynGrinder]
```

### 2.3. Consolidated dataset

| Predictor | Type | Observed domain |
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

The single target is **Rz**, with a reported observed range of 0.4–7.85 µm. These domains describe the available experiments, not a fully crossed experimental design.

### 2.4. Statistical preprocessing

The manuscript reports descriptive statistics, categorical encoding and N-way ANOVA as preliminary analyses. The ANOVA results did not adequately reflect some expected grinding-mechanics relationships, motivating nonlinear predictive modeling.

### 2.5. Machine-learning models

| Model | Scientific principle | Manuscript optimized configuration |
|---|---|---|
| SVR | Kernel-based epsilon-insensitive regression | Gaussian kernel; C = 1.915; epsilon = 0.1915 |
| GPR | Probabilistic kernel regression | Rational quadratic kernel; sigma = 3.2314 |
| ANN | Nonlinear feedforward network | Two hidden layers (30, 100); ReLU |
| Ensemble | Sequential combination of weak learners | LSBoost; 5 learners; learning rate 0.1 |
| KNN | Local instance-based prediction | 9 neighbors |

The manuscript reports Bayesian hyperparameter optimization. These settings describe the research experiments, not necessarily the defaults of the distributed application.

### 2.6. Accuracy metrics

The study emphasizes R², RMSE, MAPE and mean percentage accuracy. The application documentation additionally identifies correlation, MSE, MAE, SMAPE and accuracy dispersion statistics.

$$R^2=1-\frac{\sum_i(y_i-\hat y_i)^2}{\sum_i(y_i-\bar y)^2}$$

$$RMSE=\sqrt{\frac{1}{n}\sum_i(y_i-\hat y_i)^2}$$

$$MAPE=\frac{100}{n}\sum_i\left|\frac{y_i-\hat y_i}{y_i}\right|$$

Here, $y_i$ denotes measured roughness, $\hat y_i$ the prediction, $\bar y$ the measured mean, and $n$ the sample count. MAPE requires nonzero measured responses.

## 3. Results and discussion

### 3.1. Predictive performance

| Model | Training R² | Testing R² | Training mean accuracy | Testing mean accuracy |
|---|---:|---:|---:|---:|
| Ensemble | 0.80 | 0.83 | 85% | 83% |
| GPR | 0.80 | 0.77 | — | — |

Values are reported in the supplied manuscript, not independently reproduced software benchmarks. Ensemble achieved the strongest overall reported performance, followed by GPR.

### 3.2. Taylor diagram

The Taylor diagram jointly evaluates correlation, standard deviation and centered root-mean-square difference. The manuscript identifies Ensemble as the strongest performer for steel and aluminum, while GPR provides the strongest agreement for Inconel 738 in the alloy-specific Taylor analysis.

### 3.3. SHAP sensitivity analysis

SHAP analysis of Ensemble and GPR identifies specific removal rate, grinding wheel type and dressing speed as dominant predictors. Alloy type and coolant type also contribute to predictions. These are model-based attributions, not proof of causal effects.

## 4. Intelligent Grinding Digitalization Platform

**AlvynGrinder** is a MATLAB App Designer–based research application that connects cumulative grinding datasets with machine-learning evaluation and surface-roughness estimation.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 12, "rankSpacing": 18, "padding": 6, "curve": "linear"}, "themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    A("AlvynGrinder · MATLAB App Designer<br/>GUI initialization · Media resources")
    subgraph DATA["01 · CUMULATIVE DATA ENGINE"]
        direction TB
        C1[(Inconel 738)] & C2[(UNS S34700)] & C3[(AA6061)] --> D("Excel import · Consolidation<br/>85% training / 15% testing")
    end
    subgraph ML["02 · MACHINE LEARNING ENGINE"]
        direction TB
        F("Training · 5-fold cross-validation") --> M1(ANN) & M2(Ensemble) & M3(GPR) & M4(KNN) & M5(SVR)
        M1 & M2 & M3 & M4 & M5 --> G("Accuracy analysis · MBDF<br/>Model comparison and selection")
    end
    subgraph PRED["03 · PREDICTION ENGINE"]
        direction TB
        U("User-defined grinding parameters") --> I("Selected model calculator")
        I --> J("Predicted surface roughness · Rz")
    end
    A --> C1 & C2 & C3
    D --> F
    G --> I
    classDef primary fill:#20242c,stroke:#20242c,color:#ffffff,stroke-width:1.5px;
    classDef data fill:#f1f3f5,stroke:#9ca3af,color:#20242c;
    classDef model fill:#ffffff,stroke:#b42335,color:#20242c,stroke-width:1.5px;
    classDef result fill:#b42335,stroke:#8b1928,color:#ffffff,stroke-width:2px;
    class A,F,G primary;
    class C1,C2,C3,D,U,I data;
    class M1,M2,M3,M4,M5 model;
    class J result;
    style DATA fill:#fafafa,stroke:#d1d5db,color:#20242c
    style ML fill:#fff5f5,stroke:#d1a1a7,color:#20242c
    style PRED fill:#fafafa,stroke:#d1d5db,color:#20242c
```

The manuscript describes a broader platform integrating interpretability and potential database connectivity. The available software documentation establishes the Excel-based prediction workflow; SQL connectivity and integrated SHAP execution have not been independently verified in the distributed code.

## 5. Repository architecture

| Repository resource | Purpose |
|---|---|
| [Data Set](./Data%20Set/) | Research datasets |
| [Media](./Media/) | Research and application media |
| [Application source directory](./green%20machining%20machine%20learning%20%28ML%29%20predictor%20framework/) | MATLAB application directory under its legacy repository name |
| [LICENSE](./LICENSE) | MIT license |

The application layout below is based on the supplied prior software documentation. The root repository listing currently exposes a legacy application-directory name; if renamed to `AlvynGrinder`, update the corresponding link above.

```text
Application directory/
├── alvyngrinder.mlapp
├── ANN.m / ANNCalculator.m
├── Ensemble.m / EnsembleCalculator.m
├── GPR.m / GPRCalculator.m
├── KNearest.m / KNearestCalculator.m
├── SVR.m / SVRCalculator.m
├── accuracyAnalysis.m
├── MBDFCalculator.m
├── readingDefaultData.m
├── defaultFolder/
│   ├── Aluminum.xlsx
│   ├── Inconel.xlsx
│   └── Steel.xlsx
└── media/
```

| Component | Responsibility |
|---|---|
| `.mlapp` | Graphical interface and application entry point |
| `readingDefaultData.m` | Import, concatenate and partition datasets |
| Model `.m` files | Training and evaluation |
| `*Calculator.m` | Prediction for user-defined inputs |
| `accuracyAnalysis.m` | Performance metrics |
| `MBDFCalculator.m` | Additional model evaluation |
| `defaultFolder/` | Default Excel data |
| `media/` | Interface resources |

### Implementation and reproducibility notes

The prior software review documents ANN hidden layers of 15 and 15 neurons and a third-order polynomial SVR kernel, unlike the manuscript's optimized configurations. It also reports a `fitcknn` call in `KNearest.m`; this is a classification function and should be audited before interpreting its output as continuous regression. These differences require verification before claiming exact reproduction of the manuscript results.

## 6. Installation and execution

### Requirements

MATLAB with App Designer and Statistics and Machine Learning Toolbox, in a release supporting `fitrnet`. The minimum tested release is not established.

```bash
git clone https://github.com/parviznarimani/Cumulative-Machine-Learning-and-Digitalization.git
```

1. Open MATLAB and navigate to the application directory containing `alvyngrinder.mlapp`.
2. Keep the `defaultFolder` and `media` subdirectories alongside the application.
3. Open `alvyngrinder.mlapp` in App Designer and select **Run**.
4. Load the experimental data, train/evaluate the desired model and enter grinding parameters in the interface.
5. Obtain the predicted surface roughness.

For custom Excel datasets, preserve the expected predictor names, order, types and target column. Modify the data loader if filenames or schema change. Predictions outside the represented experimental conditions require independent validation.

## 7. Conclusion and future development

The cumulative study demonstrates the feasibility of integrating multi-alloy and multi-cooling experimental data into a unified predictive workflow. The reported results favor Ensemble and GPR, while SHAP supports the inclusion of material and coolant characteristics. AlvynGrinder provides an interactive route from experimental data to engineering prediction. Future work includes broader alloy and machining coverage, stronger external validation and alignment of software defaults with the manuscript's optimized models.

## 8. Citation and references

Please cite the associated manuscript and repository when using the research methodology, datasets or application. Final author order, publication venue and DOI should be added once confirmed.

**Repository:** [Cumulative Machine Learning and Digitalization](https://github.com/parviznarimani/Cumulative-Machine-Learning-and-Digitalization)

### Selected scientific references

- Hadad et al. (2024). Exploring New Parameters to Advance Surface Roughness Prediction in Grinding Processes for the Enhancement of Automated Machining. [DOI](https://doi.org/10.3390/jmmp8010041).
- Dehghanpour Abyaneh et al. (2024). Predicting Surface Roughness and Grinding Forces in UNS S34700 Steel Grinding: A Machine Learning and Genetic Algorithm Approach to Coolant Effects. [DOI](https://doi.org/10.3390/physchem4040035).
- Abyaneh et al. (2025). Enhancing Grinding Efficiency in Aluminum Alloys: An Ensemble-Stacking and Single Machine Learning Framework for Predicting Surface Roughness with SHAP-based interpretability. Bibliographic details as supplied in the manuscript.
- Rasmussen and Williams (2005). Gaussian Processes for Machine Learning. MIT Press.
- Smola and Schölkopf (2004). A tutorial on support vector regression. [DOI](https://doi.org/10.1023/B:STCO.0000035301.49549.88).
- Pan et al. (2021). New insights into the methods for predicting ground surface roughness in the age of digitalisation. [DOI](https://doi.org/10.1016/j.precisioneng.2020.11.001).

## 9. License

See the repository [MIT License](./LICENSE). This research software is intended for engineering investigation; validate predictions before industrial use.
