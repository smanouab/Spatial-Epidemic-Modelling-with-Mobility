# 🌍 Spatial Epidemic Modelling with Mobility

### Theoretical Framework and Application to COVID-19 in Mayotte

<p align="center">
  <img src="https://img.shields.io/badge/Research-Mathematical%20Epidemiology-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Model-SEIARS-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Framework-Metapopulation-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Application-COVID--19-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Location-Mayotte-lightgrey?style=for-the-badge" />
</p>

---

## 📖 Overview

This repository accompanies the research article:

**Spatial epidemic modelling with mobility: theoretical framework and application to COVID-19 in Mayotte**

The study develops a mathematical and statistical framework for investigating spatial epidemic dynamics through a **SEIARS metapopulation model**, in which spatial patches are interconnected through mobility.

The proposed framework combines deterministic epidemic modelling, stochastic processes, statistical inference and numerical simulations.

The application to Mayotte investigates the spatial heterogeneity of the COVID-19 epidemic and examines how inter-patch mobility influences local transmission dynamics and the island-wide basic reproduction number.

## 🎯 Main Objectives

The main objectives of this work are to:

- Develop a spatial SEIARS metapopulation model incorporating mobility between patches.
- Characterise the global basic reproduction number and establish theoretical bounds.
- Investigate the influence of mobility on epidemic transmission.
- Reconstruct the spatial epidemic state of each patch from daily confirmed cases.
- Formulate the epidemic dynamics as a continuous-time Markov chain.
- Establish asymptotic results and derive maximum likelihood estimators.
- Assess the theoretical framework through numerical simulations and an empirical application to Mayotte.

---

## 🧩 Methodological Framework

The overall methodology combines spatial data analysis, mathematical modelling, stochastic processes and statistical inference.

```mermaid
flowchart TD
    A["📊 Daily confirmed cases"] --> B["Spatial classification"]
    B --> C["Reconstruction of epidemic states"]
    C --> D["SEIARS metapopulation model"]
    E["Mobility structure"] --> D

    D --> F["Reproduction numbers"]
    D --> G["Stochastic Markov chain"]
    D --> H["Mobility sensitivity analysis"]

    G --> I["Law of large numbers and CLT"]
    G --> J["Maximum likelihood estimation"]

    F --> K["Application to Mayotte"]
    H --> K
    I --> K
    J --> K
```

## 🦠 Spatial Epidemic Model

The population is divided into spatial patches connected through a mobility structure represented by a mobility matrix.

Within each patch, epidemic dynamics are described by a **SEIARS compartmental model**, accounting for the different epidemiological states of individuals.

The spatial framework makes it possible to investigate:

- Local epidemic dynamics within each patch.
- Population movements and inter-patch mobility.
- Spatial heterogeneity in transmission rates.
- Local and global basic reproduction numbers.
- The influence of mobility on epidemic thresholds and transmission dynamics.

## 📐 Theoretical Contributions

### 🔹 Basic Reproduction Number

The theoretical analysis provides:

- A characterisation of the global basic reproduction number.
- Bounds showing that it lies between the smallest and largest local reproduction numbers.
- A closed-form expression under a mobility structure proportional to the size of the destination patch.
- A monotonicity result establishing that the global reproduction number decreases as mobility increases under this specific structure.

### 🔹 Stochastic Formulation

The deterministic patch model is extended to a continuous-time Markov chain framework, allowing the analysis of finite-population stochastic fluctuations and their asymptotic behaviour.

The theoretical results include:

- A **Law of Large Numbers (LLN)** establishing convergence towards the deterministic model.
- A **Central Limit Theorem (CLT)** describing Gaussian fluctuations around the deterministic limit.
- A population-size scaling of stochastic fluctuations of order \(N^{-1/2}\).
- An asymptotic characterisation of the stochastic epidemic dynamics.

### 🔹 Statistical Inference

Maximum likelihood estimators are derived from transition counts and their corresponding exposure times.

The statistical framework includes:

- Estimation of epidemic transition rates.
- Reconstruction of monthly transmission parameters.
- Standard errors for reconstructed transmission rates.
- Sensitivity analysis with respect to the assumed mobility rate.
- Asymptotic convergence properties of the estimators.

---

## 🗺️ Application to Mayotte

The empirical application investigates the spatial dynamics of COVID-19 across the communes of Mayotte.

The analysis focuses on:

- Classification of communes according to their epidemic dynamics.
- Reconstruction of the spatial epidemic state from daily confirmed cases.
- Estimation of local transmission rates.
- Estimation of the island-wide basic reproduction number.
- Sensitivity analysis under alternative mobility assumptions.
- Simulation of epidemic waves using a three-patch stochastic model.

The results highlight an important distinction:

- The island-wide reproduction number is relatively robust to the assumed mobility rate.
- Local transmission rates are more sensitive to mobility assumptions.
- The observed case data provide an upper bound on the admissible mobility rate.

These findings illustrate the importance of accounting for spatial interactions when analysing epidemic dynamics in geographically structured populations.

---

## 💻 Numerical Experiments

Numerical experiments are conducted to illustrate the theoretical results and assess the performance of the proposed statistical methodology.

The simulations investigate:

- Reproduction of observed epidemic waves within their 95% ranges.
- Convergence of the stochastic Markov chain towards its deterministic limit.
- The theoretical \(N^{-1/2}\) convergence rate.
- Gaussian asymptotic fluctuations.
- Convergence of maximum likelihood estimators at the predicted rate.

---

## 📂 Repository Structure

The repository is organised to distinguish the data, model implementation, numerical experiments and resulting outputs.

```text
Spatial-Epidemic-Modelling-with-Mobility/
│
├── README.md
│
├── data/
│   ├── raw/
│   └── processed/
│
├── R/
│   ├── deterministic_model.R
│   ├── mobility.R
│   ├── reproduction_number.R
│   ├── stochastic_model.R
│   └── estimation.R
│
├── scripts/
│   ├── 01_data_preparation.R
│   ├── 02_spatial_classification.R
│   ├── 03_epidemic_reconstruction.R
│   ├── 04_reproduction_numbers.R
│   ├── 05_mobility_sensitivity.R
│   └── 06_stochastic_simulations.R
│
├── figures/
│
└── results/
    ├── tables/
    └── estimates/
```

*Note: The directory structure is indicative and may be adapted to the actual implementation.*

## 📊 Data Availability

The empirical application relies on daily confirmed COVID-19 cases in Mayotte.

Data availability and redistribution are subject to the applicable permissions and data-sharing conditions.

Where raw data cannot be publicly redistributed, the repository may provide the corresponding data-processing scripts and permitted aggregated or synthetic datasets to facilitate reproducibility.

## 📚 Citation

If you use this framework in your research, please cite the associated article:

**Solym Mawaki Manou-Abi and Julien Balicchi.**

*Spatial epidemic modelling with mobility: theoretical framework and application to COVID-19 in Mayotte.*

```bibtex
@misc{manouabi_balicchi_spatial_epidemic,
  author = {Manou-Abi, Solym Mawaki and Balicchi, Julien},
  title  = {Spatial epidemic modelling with mobility:
            theoretical framework and application to
            COVID-19 in Mayotte},
  year   = {2026}
}
```

## 👥 Authors

**Solym Mawaki Manou-Abi**  
Laboratoire de Mathématiques et Applications, UMR CNRS 7031  
Université de Poitiers, France

**Julien Balicchi**  
Agence Régionale de Santé de Mayotte  
Mamoudzou, France

---

## ✉️ Contact

For questions regarding the mathematical framework, statistical methodology or computational implementation, please contact:

**Solym Mawaki Manou-Abi**  
📧 solym.manou.abi@univ-poitiers.fr

---

<p align="center">
  <b>Mathematical Epidemiology · Spatial Dynamics · Stochastic Processes · Statistical Inference</b>
</p>

<p align="center">
  🌍 Understanding epidemic dynamics through mathematical and statistical modelling.
</p>

<p align="center">
  <i>Mathematical epidemiology · Spatial dynamics ·
  Stochastic processes · Statistical inference</i>
</p>
