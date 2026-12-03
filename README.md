# Quantum Encoding of Triple-Negative Breast Cancer Features Using Angle Encoding

**CRA DREU-QIS Summer Research Program 2026** · University of Maryland Baltimore County | Meharry Medical College

Research poster on encoding clinical features of triple-negative breast cancer (TNBC) as quantum states, as a first step toward a hybrid quantum-classical prediction model.

![Research poster](poster_preview.jpg)

📄 **Full-resolution poster:** [tnbc_quantum_encoding_poster.pdf](tnbc_quantum_encoding_poster.pdf)

## Background

TNBC cells test negative for estrogen receptors, progesterone receptors, and HER2 protein, so patients lack access to the most effective targeted treatments. TNBC also disproportionately affects African American women due to a combination of genetic and systemic healthcare factors. This project explores how quantum encoding of clinical features can support TNBC prediction.

## What I did

- **Data:** Worked with a harmonized clinical dataset combining cBioPortal and SEER (imputed) records.
- **Feature selection:** Chose three clinically important features for this proof of concept: **tumor size**, **tumor stage**, and **age**.
- **Normalization:** Scaled each feature to the range 0 to 1 with min-max normalization.
- **Angle encoding:** Mapped each normalized value to a rotation angle θ = π · x_norm and applied an R_Y(θ) rotation, producing the quantum state |ψ⟩ = cos(θ/2)|0⟩ + sin(θ/2)|1⟩.
- **Interpretation:** Calculated measurement probabilities with the Born rule and visualized each encoded state on the Bloch sphere.

### Example encodings

| Feature | Value | x_norm | θ | Encoded state |ψ⟩ |
|---|---|---|---|---|
| Tumor size | 25 | 0.3478 | 62.6° | 0.854\|0⟩ + 0.519\|1⟩ |
| Age | 50.42 | 0.3669 | 66.03° | 0.8385\|0⟩ + 0.5449\|1⟩ |
| Tumor stage | 2 | 0.5 | 90.00° | 0.7071\|0⟩ + 0.7071\|1⟩ |

## Results

The team connected the quantum-encoded features to **SHAP (SHapley Additive exPlanations)** analysis to see which features matter most for TNBC prediction. SHAP identified six influential features: survival months, age, tumor size, tumor stage, race, and nodes. All three features I selected were among them. The remaining SHAP-identified features are candidates for future work.

## Next steps

The encoded quantum states are designed to feed into an **A-QLSTM-A** model, a hybrid architecture combining attention mechanisms, quantum computing, and Long Short-Term Memory (LSTM) networks, for TNBC prediction.

## Note on code and data

The patient data is sensitive, so the dataset and code are shared only within the lab and are not included in this repository.

## Acknowledgements

Thanks to the CRA DREU-QIS Summer Research Program 2026, and to Dr. Pushpita Chatterjee and Jaclyn Claiborne at Meharry Medical College for their mentorship, support, and collaboration.

**Skills:** quantum state encoding, Qiskit, data preprocessing and normalization, SHAP model interpretation, clinical data (cBioPortal, SEER)
