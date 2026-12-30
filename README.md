# Quantum Encoding of Triple-Negative Breast Cancer Features Using Angle Encoding

**CRA DREU-QIS Summer Research Program 2026** · University of Maryland Baltimore County | Meharry Medical College

NSF-funded research on whether quantum computing can improve classification of triple-negative breast cancer (TNBC), from data preparation through quantum encoding to a benchmark against classical models.

![Research poster](poster_preview.jpg)

📄 **Full-resolution poster:** [tnbc_quantum_encoding_poster.pdf](tnbc_quantum_encoding_poster.pdf)

>> **Note:** The poster covers data preparation, feature selection, and quantum encoding (steps 1–4 below). The variational quantum classifier (VQC), hybrid quantum-classical model, and benchmark (steps 5 and 6) were completed later in the same internship and are not on the poster.

## Background

TNBC cells test negative for estrogen receptors, progesterone receptors, and HER2 protein, so patients lack access to the most effective targeted treatments. TNBC also disproportionately affects African American women due to a combination of genetic and systemic healthcare factors. This project explores how quantum encoding of clinical features can support TNBC prediction.

## What I did

1. **Data pipeline:** Built a pandas ETL pipeline to clean, preprocess, and merge two independent TNBC clinical-genomic datasets (cBioPortal and SEER, 30K+ records), handling missing values and keeping patient data confidential throughout.
2. **Feature selection:** Chose three features for quantum encoding from my own analysis of the data: **tumor size**, **tumor stage**, and **age**.
3. **Validation:** The team checked my choice with SHAP on Random Forest and XGBoost models. All three of my features ranked among the six most influential predictors (survival months, age, tumor size, tumor stage, race, and lymph nodes).
4. **Angle encoding:** Scaled each feature to 0–1 with min-max normalization, mapped it to a rotation angle θ = π · x_norm, and applied an R_Y(θ) rotation in Qiskit, producing |ψ⟩ = cos(θ/2)|0⟩ + sin(θ/2)|1⟩. Verified each state with Born-rule probabilities and Bloch sphere plots.
5. **Modeling:** Merged the encoded features back into the dataset, then implemented a variational quantum classifier (VQC) and a hybrid quantum-classical model.
6. **Benchmarking:** Compared the hybrid model against a classical Random Forest baseline.

### Example encodings

| Feature | Value | x_norm | θ | Encoded state |ψ⟩ |
|---|---|---|---|---|
| Tumor size | 25 | 0.3478 | 62.6° | 0.854\|0⟩ + 0.519\|1⟩ |
| Age | 50.42 | 0.3669 | 66.03° | 0.8385\|0⟩ + 0.5449\|1⟩ |
| Tumor stage | 2 | 0.5 | 90.00° | 0.7071\|0⟩ + 0.7071\|1⟩ |

## Results

| Model | Accuracy |
|---|---|
| Hybrid quantum-classical | 61.3% |
| Classical Random Forest | **71.7%** |

The classical baseline outperformed the hybrid model, so current quantum approaches did not offer an advantage on this data.

## Next steps

Expand the encoding beyond three features (adding survival months, race, and lymph nodes) and test whether the A-QLSTM-A architecture, which combines attention mechanisms, quantum computing, and LSTM networks, can close the gap with classical baselines.

## Note on code and data

The patient data is sensitive, so the dataset and code are shared only within the lab and are not included in this repository.

## Acknowledgements

Thanks to the CRA DREU-QIS Summer Research Program 2026, and to Dr. Pushpita Chatterjee and Jaclyn Claiborne at Meharry Medical College for their mentorship, support, and collaboration.

**Skills:** pandas ETL, feature selection, SHAP, Random Forest, XGBoost, Qiskit, angle encoding, variational quantum classifiers, clinical data (cBioPortal, SEER)
