# special-lectures

Interactive Google Colab labs accompanying two separate public lectures by **Wookjin Choi, Ph.D.**

All notebooks use **synthetic data only** and require no local clinical files or coding background. Click **Runtime -> Run all**, then adjust the sliders and dropdowns.

- **License:** MIT (code) / CC BY 4.0 (text)

## AI in Radiation Oncology

Lecture notes: [qradiomics.com/courses/ai-in-radiation-oncology/](https://qradiomics.com/courses/ai-in-radiation-oncology/)

| Lab | Notebook | Focus |
|---|---|---|
| **Lab 01** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/special-lectures/blob/main/01_Calibration_and_Trust.ipynb) ([`01_Calibration_and_Trust.ipynb`](01_Calibration_and_Trust.ipynb)) | ROC-AUC vs Calibration (ECE, Brier), OOD shift, Decision Curve Analysis |
| **Lab 02** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/special-lectures/blob/main/02_Contour_Variability_and_DVH.ipynb) ([`02_Contour_Variability_and_DVH.ipynb`](02_Contour_Variability_and_DVH.ipynb)) | Volumetric Dice vs Surface DSC & HD95, OAR/PTV DVH impact |
| **Lab 03** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/special-lectures/blob/main/03_Clinical_LLM_Audit_and_TG263.ipynb) ([`03_Clinical_LLM_Audit_and_TG263.ipynb`](03_Clinical_LLM_Audit_and_TG263.ipynb)) | AAPM TG-263 nomenclature audit, LLM hallucination & omission verification |

## Bridging AI and Quantum Computing for Precision Radiotherapy

Lecture notes: [qradiomics.com/courses/quantum-computing-radiotherapy/](https://qradiomics.com/courses/quantum-computing-radiotherapy/)

| Lab | Notebook | Focus |
|---|---|---|
| **Quantum Lab** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/choilab-jefferson/special-lectures/blob/main/Quantum_Superposition_and_QUBO.ipynb) ([`Quantum_Superposition_and_QUBO.ipynb`](Quantum_Superposition_and_QUBO.ipynb)) | Phase interference ($H R_z(\phi) H$), NISQ depolarizing noise, and 8-beam radiotherapy QUBO (Exact vs Simulated Annealing vs Greedy) |

## Local Execution

```bash
git clone https://github.com/choilab-jefferson/special-lectures.git
cd special-lectures
pip install -r requirements.txt
jupyter lab
```
