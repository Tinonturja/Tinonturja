<h1 align="left">Tinon Turja Majumder</h1>

**Physics-informed machine learning for industrial chemical processes** — textile wet processing · adsorption · process control

[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--0684--398X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-0684-398X)
[![Email](https://img.shields.io/badge/Email-tinonturja%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:tinonturja@gmail.com)
[![Website](https://img.shields.io/badge/Website-tinonturjamajumder.net-2EA44F?logo=googlechrome&logoColor=white)](https://tinonturjamajumder.net)
[![ChemRxiv](https://img.shields.io/badge/ChemRxiv-2%20preprints-F15A22)](https://doi.org/10.26434/chemrxiv.15009673/v2)

> 🎓 **Looking for a fully funded PhD position** in machine learning for chemical / materials / process engineering — physics-informed ML, hybrid mechanistic–data models, and learned control of industrial processes.

---

## 🔬 Research

I trained as a textile (dyes & chemicals) engineer before moving into data science, so I work on industrial ML problems from inside the chemistry rather than from a dataset someone else exported. My question is simple: **when data is scarce and noisy, how much physics do you need to build into a model before it generalises?**

- **Physics-informed ML for adsorption** — inverse PINNs that recover kinetic parameters (PSO `k₂`, `qₑ`) as constrained learnable quantities, benchmarked against GPR, random forest and XGBoost under leave-one-out validation.
- **Multiscale modelling** — molecular dynamics (GROMACS) and DFT (Gaussian, B3LYP/6-31G(d)) to explain *why* a dye binds, feeding interpretable predictive models.
- **Learned process control** — ML for closed-loop control and resource reduction in reactive exhaust dyeing of cotton.

---

## 📄 Publications & preprints

1. **Sk. Mainuddin, T. T. Majumder\*, M. S. K. Faisal.** *From prediction to process control: a critical review of machine learning in reactive dyeing of cotton.* ChemRxiv preprint (2026). [doi:10.26434/chemrxiv.15009673/v2](https://doi.org/10.26434/chemrxiv.15009673/v2) — *submitted to Process Safety and Environmental Protection.* \*corresponding author

2. **M. S. K. Faisal, T. T. Majumder\*, K. S. Islam\*, Sk. Mainuddin, M. F. Hossain, N. Sultana, M. Hasan.** *Interfacial mechanisms of reactive dye adsorption on a waste-cotton derived PVA/TiO₂/cellulose biofilm: a molecular dynamics and physics-informed predictive framework.* ChemRxiv preprint (2026). [doi:10.26434/chemrxiv.15008049/v1](https://doi.org/10.26434/chemrxiv.15008049/v1) · code: [WCF_Biofilm_Adsorption](https://github.com/Tinonturja/WCF_Biofilm_Adsorption) \*co-corresponding

3. *Cellulose microcrystals from* Saccharum spontaneum *flower fibre in a PVA/TiO₂ adsorptive film for anionic reactive dye removal* — in preparation · code: [Catkin_Biofilm_Adsorption](https://github.com/Tinonturja/Catkin_Biofilm_Adsorption)

---

## 🚀 Featured work

### 🏭 SMART DYEING — AI-driven closed-loop control for knit-fabric dyeing
**Lead Research Assistant**, Bangladesh University of Textiles (2024–2025). ADB/BIRDI-funded industry project (Skills for Industry Competitiveness and Innovation Program, Ministry of Finance, Bangladesh) building data-driven control for reactive dyeing to cut water, energy and chemical use.

### 🧪 [WCF_Biofilm_Adsorption](https://github.com/Tinonturja/WCF_Biofilm_Adsorption) &nbsp;[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21952872.svg)](https://doi.org/10.5281/zenodo.21952872)
MD + physics-informed modelling of reactive-dye adsorption on a waste-cotton biofilm.
- Inverse PINN constrained by the PSO rate law gave the best generalisation of 6 models (**LOO R² = 0.989**, MAE = 0.021 mg/g).
- A 4-parameter unified surface model (Freundlich + PSO via mass balance) reproduced both datasets (R² = 0.962 / 0.992) across a 2.4× dosage range.

`PyTorch` `PINN` `GPR` `XGBoost` `GROMACS` `Gaussian` `SciPy`

### 🌾 [Catkin_Biofilm_Adsorption](https://github.com/Tinonturja/Catkin_Biofilm_Adsorption)
Companion study on a new cellulose source (*S. spontaneum* flower fibre): kinetic/isotherm fitting, model selection and a restrained modelling-reliability analysis.

`Kinetics` `Isotherms` `Model selection` `Python`

---

## 🛠️ Toolkit

| Area | Tools |
| :--- | :--- |
| Machine learning | PyTorch, scikit-learn, XGBoost, Gaussian Process Regression, PINNs |
| Scientific computing | Python, NumPy, SciPy (`curve_fit`), pandas, Matplotlib |
| Molecular simulation | GROMACS (MD), Gaussian (DFT, B3LYP/6-31G(d)) |
| Research workflow | Git, LaTeX (elsarticle), Zenodo, CITATION.cff, GitHub Actions |

---

## 📊 GitHub activity

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=Tinonturja&show_icons=true&include_all_commits=true&hide_rank=true&hide=stars,prs,issues,contribs&theme=github_dark&hide_border=true&title_color=58A6FF&icon_color=58A6FF&custom_title=GitHub%20Activity" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tinonturja&layout=compact&langs_count=6&hide=jupyter%20notebook&theme=github_dark&hide_border=true&title_color=58A6FF" alt="Top languages" />
</p>

---

## 🎓 Education

- **M.Sc. Computer Science & Engineering (Data Science)** — United International University, 2025 · CGPA 3.61/4.00
- **B.Sc. Textile Engineering (Dyes & Chemical)** — Bangladesh University of Textiles, 2023

---

<sub>Open to PhD supervision conversations and research collaborations — the fastest way to reach me is email.</sub>
