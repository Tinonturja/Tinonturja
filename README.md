<h1 align="left">Tinon Turja Majumder</h1>

**Computer vision and physics-informed machine learning for industrial processes** · textile manufacturing · visual inspection · process control

[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--0684--398X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-0684-398X)
[![Email](https://img.shields.io/badge/Email-tinonturja%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:tinonturja@gmail.com)
[![Website](https://img.shields.io/badge/Website-tinonturjamajumder.net-2EA44F?logo=googlechrome&logoColor=white)](https://tinonturjamajumder.net)
[![ChemRxiv](https://img.shields.io/badge/ChemRxiv-2%20preprints-F15A22)](https://doi.org/10.26434/chemrxiv.15009673/v2)

> 🎓 **Looking for a fully funded PhD position (Fall 2027)** in computer vision and machine learning for physical and
> manufacturing systems: visual inspection under real operating conditions, physics-informed and hybrid models, and
> learned control of industrial processes.

---

## 🔬 Research

I trained as a textile (dyes and chemicals) engineer and then completed an M.Sc. in computer science, so I work on
industrial ML problems from inside the process rather than from a dataset someone else exported. The question that
runs through my work: **when data is scarce, noisy or moving, what has to be built into a model, and into its
evaluation, before its result can be trusted?**

- **Computer vision for manufacturing.** A preregistered, staged test of motion-aligned anomaly detection on video of
  moving knitted fabric, with the test set sealed until the end. It stopped at validation, and the repository records
  why.
- **Physics-informed ML on small data.** An inverse PINN that recovers adsorption rate constants under leave-one-out
  validation, and a preregistered simulation study showing when such a network does *not* beat a classical law.
- **Learned process control.** Data and modelling for resource reduction in industrial reactive dyeing (SMART DYEING),
  and a critical review of machine learning in reactive dyeing.

---

## 🚀 Featured work

### 🎥 [tsfabrics_alignment_pilot](https://github.com/Tinonturja/tsfabrics_alignment_pilot)
Preregistered test of whether aligning frames to the measured fabric motion improves a normal-only (PatchCore-style)
defect detector on the public TSFabrics video dataset.
- Protocol and every constant hashed before coding; test frames behind an access gate; three sealed stages on Kaggle;
  144 automated tests.
- **Stopped at Stage 2:** a motion-direction check held on 112 of 200 frame pairs (190 required), because the fabric's
  pattern repeats about once per frame of motion. Reported without post-hoc tuning; **no test result exists.**

`PyTorch` `WRN-50-2` `PatchCore` `phase correlation` `OpenCV` `Kaggle GPU` `preregistration`

### 🌾 [Catkin_Biofilm_Adsorption](https://github.com/Tinonturja/Catkin_Biofilm_Adsorption) &nbsp;[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23195584.svg)](https://doi.org/10.5281/zenodo.23195584)
Re-analysis of sparse adsorption data plus a preregistered simulation of the sampling design (95,000 classical and
270 learned-model replicates).
- With the eight sampling times used, the true kinetic law was recovered in 4 % to 96 % of replicates depending on
  the law; placing points early helped more than placing them late.
- A physics-informed network predicted worse than the AICc-selected classical law in all nine conditions (1.2 to 6.5
  times its error), so it was left out of the manuscript.

`SciPy` `AICc` `leave-one-out` `profile likelihood` `simulation study` `PyTorch`

### 🧪 [WCF_Biofilm_Adsorption](https://github.com/Tinonturja/WCF_Biofilm_Adsorption) &nbsp;[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21952872.svg)](https://doi.org/10.5281/zenodo.21952872)
Molecular dynamics and physics-informed modelling of reactive-dye adsorption on a waste-cotton biofilm.
- An inverse PINN constrained by the pseudo-second-order rate law generalised best of six models compared (Gaussian
  process, polynomials, random forest, XGBoost): **leave-one-out R² = 0.989**, MAE = 0.021 mg/g.
- A four-parameter model coupling the Freundlich isotherm and the kinetics through a mass balance reproduced both
  datasets (R² = 0.962 and 0.992) across a 2.4-fold dosage range.

`PyTorch` `PINN` `GPR` `XGBoost` `GROMACS` `Gaussian` `SciPy`

### 🏭 SMART DYEING: data-driven control for knit-fabric dyeing
Lead Research Assistant, Bangladesh University of Textiles. Funded by the Asian Development Bank through BIRDI (SICIP).
Building the data foundation and models for closed-loop control that reduces water, energy and chemical use in
industrial reactive dyeing. Code and data are not public.

---

## 📄 Publications and preprints

1. **Sk. Mainuddin, T. T. Majumder\*, M. S. K. Faisal.** *From prediction to process control: a critical review of
   machine learning in reactive dyeing of cotton.* ChemRxiv preprint (2026).
   [doi:10.26434/chemrxiv.15009673/v2](https://doi.org/10.26434/chemrxiv.15009673/v2). Under review at
   *Chemical Engineering Journal Advances.* \*corresponding author

2. **M. S. K. Faisal, T. T. Majumder\*, K. S. Islam\*, Sk. Mainuddin, M. F. Hossain, N. Sultana, M. Hasan.**
   *Interfacial mechanisms of reactive dye adsorption on a waste-cotton derived PVA/TiO₂/cellulose biofilm: a molecular
   dynamics and physics-informed predictive framework.* ChemRxiv preprint (2026).
   [doi:10.26434/chemrxiv.15008049/v1](https://doi.org/10.26434/chemrxiv.15008049/v1). Under review at
   *Chemical Engineering Journal Advances.* · code: [WCF_Biofilm_Adsorption](https://github.com/Tinonturja/WCF_Biofilm_Adsorption) \*co-corresponding

3. *Reactive-dye adsorption on a PVA/TiO₂ film containing cellulose from* Saccharum spontaneum *flower fibre*
   (working title). In preparation · code: [Catkin_Biofilm_Adsorption](https://github.com/Tinonturja/Catkin_Biofilm_Adsorption)

Neither preprint has been peer-reviewed yet.

---

## 🛠️ Toolkit

| Area | Tools |
| :--- | :--- |
| Computer vision | PyTorch, torchvision, timm, OpenCV, PatchCore-style anomaly detection, phase correlation |
| Machine learning | scikit-learn, XGBoost, Gaussian process regression, PINNs |
| Scientific computing | Python, NumPy, SciPy, pandas, Matplotlib, exact rational arithmetic for decision rules |
| Molecular simulation | GROMACS (MD), Gaussian (DFT, B3LYP/6-31G(d)) |
| Research workflow | Git, preregistration and hashed protocols, Kaggle GPU, Zenodo, CITATION.cff, LaTeX |

---

## 📊 GitHub activity

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=Tinonturja&show_icons=true&include_all_commits=true&hide_rank=true&hide=stars,prs,issues,contribs&theme=github_dark&hide_border=true&title_color=58A6FF&icon_color=58A6FF&custom_title=GitHub%20Activity" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tinonturja&layout=compact&langs_count=6&hide=jupyter%20notebook&theme=github_dark&hide_border=true&title_color=58A6FF" alt="Top languages" />
</p>

---

## 🎓 Education

- **M.Sc. Computer Science and Engineering (Data Science)**, United International University, 2025 · CGPA 3.61/4.00
- **B.Sc. Textile Engineering (Dyes and Chemicals)**, Bangladesh University of Textiles, 2023

---

<sub>Open to PhD supervision conversations and research collaborations. The fastest way to reach me is email.</sub>
