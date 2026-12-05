Classical Classifiers for Binary DDoS Detection on CICIoT2023
Threshold Calibration and Feature Concentration

> ⚠️ **Key message of this study:** 99.99% accuracy on CICIoT2023 does NOT mean the detector is ready for real deployment. High F1 can hide high false-positive rates and dataset-construction bias.

---

📖 Overview

This repository contains the code, thresholds, and results for evaluating five classical classifiers for **binary benign vs. DDoS detection** on the **CICIoT2023** dataset.

We do not claim to build the best detector. We test whether the benchmark is trustworthy by focusing on:
1.  **Group-disjoint evaluation** - to reduce exact-duplicate leakage
2.  **Threshold calibration** - to control False Positive Rate (FPR), not just accuracy
3.  **Feature concentration** - to audit the suspiciously powerful `Number` feature

**Dataset:** `MaheshBaja/CIC-IoT-2023`, config `random_3way`
**Filtered data:** 652,183 records, 39 numerical features
**Models:** XGBoost, Random Forest, k-Nearest Neighbors (KNN), Decision Tree, Linear SVM

---

🚀 Quick Start

1. Clone
```bash
git clone https://github.com/maazomer345-tech/CICIoT2023-DDoS-Detection.git
cd CICIoT2023-DDoS-Detection
2. Install
pip install -r requirements.txt
3. Download Data
We do NOT upload the full CSV (too large). Download from Hugging Face:
https://huggingface.co/datasets/MaheshBaja/CIC-IoT-2023

Then filter to Benign + DDoS only, as described in `notebooks/01_preprocessing_and_group_split.ipynb`.

4. Run
jupyter notebook notebooks/01_preprocessing_and_group_split.ipynb
jupyter notebook notebooks/02_train_5_classifiers.ipynb
jupyter notebook notebooks/03_threshold_calibration.ipynb
jupyter notebook notebooks/04_number_ablation.ipynb
---

📁 Repository Structure
CICIoT2023-DDoS-Detection/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 01_preprocessing_and_group_split.ipynb
│   ├── 02_train_5_classifiers.ipynb
│   ├── 03_threshold_calibration.ipynb
│   └── 04_number_ablation.ipynb
├── src/
│   ├── split.py
│   ├── train.py
│   └── evaluate.py
├── results/
│   ├── Table_2a_metrics.csv
│   ├── Table_4_FPR.csv
│   └── thresholds.json
└── paper/
    └── CICIoT2023_AlButana_Pedagogy_Style.docx
---

🧪 Methodology

1. Group-Disjoint Split (Not Random Split)
Exact duplicate 39-feature vectors are hashed and assigned wholly to one partition. This prevents the same exact vector appearing in both train and test.

- *Train:* 417,330 records
- *Validation:* 104,535 records
- *Test:* 130,318 records (40,285 Benign + 90,033 DDoS)

> *Important:* This is group-disjoint at exact-feature-vector level only. It is *NOT* capture-disjoint, device-disjoint, or temporal holdout.

2. Threshold Calibration for Low FPR (RQ2)
For each model, we select a threshold on the *validation* set to target *at most 1% FPR*, then apply it to the test set.

A record is classified as DDoS only if `score > threshold`.

Thresholds are model-specific score cutoffs, not calibrated probabilities. Linear SVM uses signed decision-function scores and can have a negative threshold.

3. Number Ablation (RQ3)
`Number` = number of packets in a flow.

We run:
- *Univariate audit:* ROC-AUC of each single feature on validation
- *Ablation:* Retrain all models with 38 features (without `Number`)

---

📊 Results

With All 39 Features - Test Set
Model	Accuracy	F1	MCC	Test FPR	Approx. False Positives*
**Decision Tree**	**0.999931**	**0.999950**	**0.999838**	**0.000149**	**~6**
KNN	0.997575	0.998247	0.994321	0.006255	~252
Random Forest	0.997422	0.998137	0.993968	0.008316	~335
XGBoost	0.997038	0.997861	0.993071	0.009557	~385
Linear SVM	0.996854	0.997728	0.992640	0.010053	~405
*On 40,285 benign test records. Counts are approximate due to rounding.

*Takeaway:* F1 scores look almost identical, but FPR reveals a huge difference in alert burden.

Without `Number` - Test F1
Model	F1 (39 features)	F1 (38 features)	Δ F1
Decision Tree	0.999950	0.999861	-0.000089
XGBoost	0.997861	0.997817	-0.000044
Linear SVM	0.997728	0.997745	+0.000017
Random Forest	0.998137	0.997656	-0.000481
KNN	0.998247	0.997178	-0.001069
All models retain high F1 after removing `Number`. Strong separation is not attributable solely to `Number`.

The `Number` Problem
Feature	Univariate ROC-AUC (Validation)
**Number**	**0.999745**
HTTPS	0.936792
ack_flag_number	0.925041
IAT	0.917669
Rate	0.908590
*Why is this suspicious?*
In the original dataset paper (Neto et al., 2023), CSV rows are aggregated over fixed-size packet windows:
- Benign traffic: *10-packet windows*
- DDoS groups: *100-packet windows*

This creates a plausible dataset-construction pathway where packet-count features become unusually discriminative. The near-perfect univariate score is a *validity warning*, not proof of a real detection signal.

Controls

- *Label Permutation Control:* XGBoost trained on shuffled labels -> Test ROC-AUC *0.480207* (chance level). This does not exclude every form of leakage, but rules out trivial label memorization.
- *Bootstrap CI:* 200 exact-feature-group bootstrap replicates. For full-feature Decision Tree: F1 95% CI *[0.999917, 0.999978]*, FPR 95% CI *[0.000050, 0.000274]*. Intervals quantify test-group resampling uncertainty only.
- *Feature-Importance Agreement:* Mean pairwise Spearman correlation = *0.472* with all features, *0.609* after removing `Number`. Partial agreement only.

---

⚠️ Limitations

- Evaluation is limited to *one* exact-feature-group-disjoint partition
- *NOT* capture-, device-, or time-disjoint - performance on unseen sessions/devices is unknown
- `Number`'s high AUC raises a dataset-proxy concern but does not prove leakage
- KNN used an 8,000-row training subsample vs. 417,330 for others, so fit-time comparison is not equal
- Timing / model-size results are single-run and hardware-dependent
- Results demonstrate *within-partition separability only*

Do not use these models for operational deployment without capture-, device-, and time-held-out validation.

---

📚 Citation

If you use this work, please cite the CICIoT2023 dataset paper:
Neto, E.C.P. et al. (2023) "CICIoT2023: A real-time dataset and benchmark for large-scale attacks in IoT environment", Sensors, 23(13), Art. no. 5941.
Dataset source: https://www.unb.ca/cic/datasets/iotdataset-2023.html

---

📝 License

MIT License - see LICENSE file for details.
