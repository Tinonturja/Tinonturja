<h1 align="left">Tinon Turja Majumder</h1>

**Modelling and machine learning for industrial and chemical processes** · digital twins · kinetic and physics-informed models · process control

[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--0684--398X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-0684-398X)
[![Email](https://img.shields.io/badge/Email-tinonturja%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:tinonturja@gmail.com)
[![Website](https://img.shields.io/badge/Website-tinonturjamajumder.net-2EA44F?logo=googlechrome&logoColor=white)](https://tinonturjamajumder.net)
[![ChemRxiv](https://img.shields.io/badge/ChemRxiv-3%20preprints-F15A22)](https://orcid.org/0009-0000-0684-398X)

> 🎓 **Applying for a funded PhD (Fall 2027)** in industrial engineering and chemical engineering, on data-driven and
> physics-based models of manufacturing and chemical processes, and on using those models for monitoring and control.

---

## 🔬 About

I trained as a textile (dyes and chemicals) engineer and then completed an M.Sc. in computer science. I
am Lead Research Assistant on **SMART DYEING**, an Asian Development Bank-funded project at Bangladesh University of
Textiles that aims to cut water, energy and chemical use in industrial reactive dyeing.

My work combines first-principles process models with machine learning on real plant and laboratory data. The question
behind it: **when data are scarce, noisy or drifting, what must a model contain, and how must it be tested, before an
engineer can act on it?**

| 🏭 Process modelling and digital twins | ⚗️ Kinetic and physics-informed modelling | 🎥 Quality inspection |
| :--- | :--- | :--- |
| Thermal models identified from batch-controller logs, hybrid physics + ML forecasting, offline MPC replay | Adsorption kinetics and isotherms, model discrimination, parameter identifiability, inverse PINNs | Evaluation design for anomaly detection on fabric and industrial images |

---

## ⭐ Featured work

### 1 · 🏭 SMART DYEING — AI-driven process control for industrial knit-fabric dyeing
**Lead Research Assistant** (Mar 2026 – present) · Asian Development Bank funding through BIRDI under SICIP,
BDT 2.18 crore (≈ US$177,000) · PI: Prof. Dr. Mohammad Forhad Hossain. I wrote and defended the project proposal
through four competitive review rounds to funding approval.
- **Field instrumentation:** installed water flowmeters on production dyeing machines at an industrial dyeing facility.
- **Plant data pipeline:** a recipe corpus of 47,403 production batches (2021–2026) built from 459,267 ERP records,
  plus about 97,000 binary dyeing-controller logs (temperature, setpoint, level, water, dosing) that I reverse-engineered
  and checked against production reports and meter readings.
- **Models built on it:** the digital twin and thermal MPC study below, and a chronological benchmark for predicting
  in-process recipe corrections, with calibration and block-bootstrap uncertainty.
- The partner plant issued a Letter of Appreciation for the baseline characterization delivered to its dyeing division.

### 2 · 🏭 [smart-dyeing-digital-twin](https://github.com/Tinonturja/smart-dyeing-digital-twin) — forecasting bath temperature in dyeing machines
Offline digital twin built from controller events, stored dyeing programs and temperature logs. A first-order thermal
model follows the planned setpoint path, and a gradient-boosted model learns a correction from earlier batches.
- Over **4,800 evaluation batches** in two time-split tests, the hybrid lowered 15-minute forecast error from
  **4.90 to 3.33 °C** against holding the current setpoint, and beat a program-aware ML model by 0.20 °C
  (95 % batch-bootstrap interval 0.15–0.24 °C).
- Batch–clock alignment, leakage tests for future information and a replay viewer. Reported as exploratory until an
  independent factory export is evaluated.

`thermal modelling` `hybrid physics + ML` `gradient boosting` `time-split evaluation` `bootstrap` `pytest`

### 3 · 🎛️ Thermal model identification and supervisory MPC for batch dyeing &nbsp;🔒 *code private, available on request*
Closed-loop thermal models (setpoint → bath temperature) identified from plant controller logs under a protocol
hash-locked before any fit, tested on held-out months and held-out machines, and only then used to replay supervisory
model-predictive control. A labelled simulation asks when an in-line dyebath sensor would add value.
- A rate-limited first-order model fitted per machine type cut heating-ramp error by **47 %** against ideal tracking
  (2.13 vs 4.06 °C), with a hold error of 0.86 °C.
- The model passed its validation gate on 5 of 9 machine types (72 % of validation batches); the other four failed
  machine-to-machine transfer.
- Supervisory MPC reached hold temperature a median of 1 minute sooner, within the model's own error, with no change
  to overshoot or hold tracking. Nothing has run on a live machine.

`system identification` `MPC` `PI control` `held-out validation` `preregistered protocol` `Python`

### 4 · ⚗️ [WCF_Biofilm_Adsorption](https://github.com/Tinonturja/WCF_Biofilm_Adsorption) &nbsp;[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21952872.svg)](https://doi.org/10.5281/zenodo.21952872)
Kinetic, isotherm, molecular-dynamics and physics-informed modelling of reactive-dye adsorption on a waste-cotton
PVA/TiO₂/cellulose biofilm. Paper in revision at *Chemical Engineering Journal Advances*.
- An inverse PINN constrained by the pseudo-second-order rate law recovers the same rate constants as nonlinear least
  squares (leave-one-out R² = 0.997); AICc gives the PSO law an Akaike weight of 0.97 over PFO.
- A surface model coupling the Freundlich isotherm and the kinetics through a mass balance fits both experiment series
  (leave-one-out R² = 0.988).

`ODE kinetics` `parameter estimation` `AICc` `inverse PINN` `PyTorch` `GROMACS` `Gaussian (DFT)`

### 5 · ⚗️ [Catkin_Biofilm_Adsorption](https://github.com/Tinonturja/Catkin_Biofilm_Adsorption) &nbsp;[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23195584.svg)](https://doi.org/10.5281/zenodo.23195584)
Kinetic model discrimination on sparse adsorption data, with a preregistered simulation of the sampling design
(95,000 classical and 270 learned-model replicates). ChemRxiv preprint.
- With the eight sampling times used, the true kinetic law was recovered in 4 % to 96 % of replicates depending on the
  law; placing points early helped more than placing them late.
- A physics-informed network predicted worse than the AICc-selected classical law in all nine conditions, a negative
  result reported in full.

`model discrimination` `identifiability` `profile likelihood` `simulation study` `SciPy`

### More work in quality inspection

| Repository | What it is |
| :--- | :--- |
| 🎥 [raw-fabrid-study](https://github.com/Tinonturja/raw-fabrid-study) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24459807.svg)](https://doi.org/10.5281/zenodo.24459807) | Code and data for a manuscript submitted to *Engineering Applications of Artificial Intelligence*: how crop coverage, tiling and memory banks change anomaly-localization scores on four industrial image benchmarks (RAW-FABRID, AITEX, VisA, TSFabrics). Tiling lowered pixel AP by up to 0.028 for the primary detector. |
| 🎥 [tsfabrics_alignment_pilot](https://github.com/Tinonturja/tsfabrics_alignment_pilot) | Preregistered test of motion-aligned anomaly detection on knitted-fabric video, test set sealed. Stopped at validation by its own rule, and the repository records why. |

---

## 📄 Publications and preprints

1. **Sk. Mainuddin, T. T. Majumder\*, M. S. K. Faisal.** *From prediction to process control: a critical review of
   machine learning in reactive dyeing of cotton.* ChemRxiv (2026).
   [doi:10.26434/chemrxiv.15009673/v2](https://doi.org/10.26434/chemrxiv.15009673/v2). Under review at
   *Chemical Engineering Journal Advances.*

2. **M. S. K. Faisal, T. T. Majumder, K. S. Islam, Sk. Mainuddin, M. F. Hossain, N. Sultana, M. Hasan.**
   *Interfacial mechanisms of reactive dye adsorption on a waste-cotton derived PVA/TiO₂/cellulose biofilm: a molecular
   dynamics and physics-informed predictive framework.* ChemRxiv (2026).
   [doi:10.26434/chemrxiv.15008049/v1](https://doi.org/10.26434/chemrxiv.15008049/v1). In revision at
   *Chemical Engineering Journal Advances.*

3. **K. S. Islam, M. S. K. Faisal\*, T. T. Majumder\*, Sk. Mainuddin, M. Hasan, M. F. Hossain, N. Sultana, A. A. Aulia.**
   *Reactive dye adsorption and recovery using a PVA/TiO₂ film containing* Saccharum spontaneum *flower-fibre
   cellulose: kinetic model discrimination beyond pseudo-second-order.* ChemRxiv (2026).
   [doi:10.26434/chemrxiv.15011158/v1](https://doi.org/10.26434/chemrxiv.15011158/v1).

**Manuscripts under review** (no preprint)

4. *Hidden evaluation choices in high-resolution anomaly localization: crop coverage, tiling and memory banks.*
   Submitted to *Engineering Applications of Artificial Intelligence* (Elsevier), 2026. Code and data:
   [raw-fabrid-study](https://github.com/Tinonturja/raw-fabrid-study) · [doi:10.5281/zenodo.24459807](https://doi.org/10.5281/zenodo.24459807)

5. **F. Farabi, T. T. Majumder\*, M. F. Hossain.** *Unmasking free VPNs: an empirical evaluation of performance,
   data-leak protection and privacy policies of five popular services.* Under review at *Security and Privacy* (Wiley), 2026.

\*corresponding author. Preprints have not yet been peer-reviewed.

---

## 🛠️ Toolkit

| Area | Methods and tools |
| :--- | :--- |
| Process modelling | First-order thermal models with rate limits, kinetic ODEs, isotherm models, mass balances, nonlinear least squares |
| Model testing | AICc model selection, profile likelihood, leave-one-out, time-split and held-out-machine validation, bootstrap intervals, simulation studies |
| Control | Supervisory MPC (offline replay), PI baselines |
| Machine learning | Gradient boosting, XGBoost, Gaussian process regression, physics-informed neural networks (PyTorch) |
| Statistics | Fixed-effects models, cluster-robust inference, block bootstrap |
| Computer vision | PyTorch, OpenCV, PatchCore-style and DINOv2 anomaly detection |
| Molecular simulation | GROMACS (MD), Gaussian (DFT) |
| Research workflow | Python, SciPy, pandas, pytest, preregistered and hash-locked protocols, Zenodo, Git, LaTeX |

---

## 🎓 Education

- **M.Sc. Computer Science and Engineering (Data Science)**, United International University, 2025 · CGPA 3.61/4.00
- **B.Sc. Textile Engineering (Dyes and Chemicals)**, Bangladesh University of Textiles, 2023

---

<sub>Open to PhD supervision conversations and research collaborations. Email is the fastest way to reach me.<br>
Code in my repositories is MIT-licensed and documentation, figures and results are CC BY 4.0: both require credit to
me when the work is reused. Please cite the paper or Zenodo DOI given in each repository.</sub>
