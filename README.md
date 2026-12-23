
# 🌍 Spatial Epidemic Modelling with Mobility
Computational framework for spatial epidemic modelling with mobility, stochastic dynamics and statistical inference, with an application to COVID-19 in Mayotte.
### Theoretical framework and application to COVID-19 in Mayotte

![Research](https://img.shields.io/badge/Research-Mathematical%20Epidemiology-blue)
![Model](https://img.shields.io/badge/Model-SEIARS-green)
![Framework](https://img.shields.io/badge/Framework-Metapopulation-orange)
![Application](https://img.shields.io/badge/Application-COVID--19-red)
![Location](https://img.shields.io/badge/Location-Mayotte-lightgrey)

---

## 📖 Overview

This repository is associated with the research article:

**Spatial epidemic modelling with mobility: theoretical framework
and application to COVID-19 in Mayotte**

The study develops a mathematical and statistical framework for
spatial epidemic dynamics using a SEIARS metapopulation model
in which spatial patches are connected through mobility.

The framework combines deterministic modelling, stochastic
processes, statistical inference and numerical simulations.

The application to Mayotte investigates the spatial heterogeneity
of the COVID-19 epidemic and the influence of inter-patch mobility
on local transmission and the global reproduction number.

## 🎯 Main objectives

- Develop a spatial SEIARS metapopulation model incorporating mobility.
- Characterise the global basic reproduction number.
- Investigate the effect of mobility on epidemic transmission.
- Reconstruct spatial epidemic states from confirmed cases.
- Develop a continuous-time Markov chain formulation.
- Establish asymptotic results and statistical estimators.
- Assess the framework through numerical simulations and
  an application to Mayotte.

---

## 🧩 Methodological framework

The overall methodology can be summarised as follows:

```mermaid
flowchart TD
    A["Daily confirmed cases"] --> B["Spatial classification"]
    B --> C["Reconstruction of epidemic states"]
    C --> D["SEIARS metapopulation model"]
    E["Mobility structure"] --> D
    D --> F["Reproduction numbers"]
    D --> G["Stochastic Markov chain"]
    D --> H["Mobility sensitivity analysis"]
    G --> I["Asymptotic analysis"]
    G --> J["Maximum likelihood estimation"]
    F --> K["Application to Mayotte"]
    H --> K
    J --> K
```

## 🦠 Spatial epidemic model

The population is divided into spatial patches connected
through a mobility matrix. Epidemic dynamics within each patch
are described by a SEIARS compartmental model.

The spatial framework allows us to investigate:

- Local epidemic dynamics.
- Inter-patch mobility.
- Spatial heterogeneity in transmission.
- Local and global reproduction numbers.
- The influence of mobility on epidemic thresholds.

## 📐 Theoretical contributions

### Reproduction numbers

- Characterisation of the global basic reproduction number.
- Bounds in terms of local reproduction numbers.
- Closed-form expression under a specific mobility structure.
- Monotonicity with respect to the mobility rate under
  destination-size proportional mobility.

### Stochastic formulation

The epidemic model is formulated as a continuous-time
Markov chain, allowing the study of finite-population
fluctuations and their asymptotic behaviour.

The theoretical framework includes:

- Law of large numbers (LLN).
- Central limit theorem (CLT).
- Deterministic large-population limit.
- Gaussian fluctuations around the deterministic trajectory.
- Population-size scaling of stochastic fluctuations.

### Statistical inference

Maximum likelihood estimation is developed using transition
counts and their corresponding exposures.

The framework includes:

- Estimation of transmission rates.
- Reconstruction of monthly epidemic parameters.
- Standard errors of parameter estimators.
- Sensitivity analysis with respect to mobility.
- Numerical investigation of estimator convergence.

---

## 🗺️ Application to Mayotte

The empirical application investigates the spatial dynamics
of COVID-19 across the communes of Mayotte.

The analysis focuses on:

- Classification of communes according to epidemic dynamics.
- Reconstruction of spatial epidemic states.
- Estimation of local transmission rates.
- Estimation of the island-wide reproduction number.
- Sensitivity to alternative mobility assumptions.
- Simulation of epidemic waves using a three-patch model.

The results highlight the robustness of the global reproduction
number to the assumed mobility rate, in contrast to the
greater sensitivity of local transmission estimates.

---

## 💻 Numerical experiments

The numerical experiments are designed to illustrate the
theoretical and statistical results of the article.

They investigate:

- Reproduction of observed epidemic waves.
- Convergence of the stochastic model towards its
  deterministic limit.
- The theoretical N^(-1/2) fluctuation scaling.
- Gaussian asymptotic fluctuations.
- Convergence of maximum likelihood estimators.

## 📂 Suggested repository structure

```text
Spatial-Epidemic-Modelling-with-Mobility/
│
├── README.md
├── data/
│   ├── raw/
│   └── processed/
├── R/
│   ├── deterministic_model.R
│   ├── mobility.R
│   ├── reproduction_number.R
│   ├── stochastic_model.R
│   └── estimation.R
├── scripts/
│   ├── 01_data_preparation.R
│   ├── 02_spatial_classification.R
│   ├── 03_epidemic_reconstruction.R
│   ├── 04_reproduction_numbers.R
│   ├── 05_mobility_sensitivity.R
│   └── 06_stochastic_simulations.R
├── figures/
└── results/
```

## 📊 Data availability

The application is based on confirmed COVID-19 cases
in Mayotte.

Data dissemination is subject to the applicable
permissions and data-sharing conditions.

## 📚 Citation

If you use this framework in your research, please cite:

```bibtex
@misc{manouabi_balicchi_spatial_epidemic,
  title  = {Spatial epidemic modelling with mobility:
            theoretical framework and application to
            COVID-19 in Mayotte},
  author = {Manou-Abi, Solym Mawaki and Balicchi, Julien}
}
```

## 👥 Authors

**Solym Mawaki Manou-Abi**

Laboratoire de Mathématiques et Applications  
Université de Poitiers, France

**Julien Balicchi**

Agence Régionale de Santé de Mayotte, France

---

## ✉️ Contact

For questions regarding the mathematical framework,
statistical methodology or computational implementation:

**Solym Mawaki Manou-Abi**  
solym.manou.abi@univ-poitiers.fr

---

<p align="center">
  <i>Mathematical epidemiology · Spatial dynamics ·
  Stochastic processes · Statistical inference</i>
</p>
