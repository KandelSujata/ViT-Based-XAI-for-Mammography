# ViT-Based Explainable AI for Mammographic Breast Cancer Classification


> MRes Cybersecurity Dissertation — University of Wolverhampton  
> **Sujata Kandel, 2026**

---

## Project Structure

```
C:\Mammography_Project_Sujata\Project\
│
├── README.md                          ← You are here
├── requirements.txt                   ← Python dependencies
│
├── Mammography_ViT.ipynb              ← EfficientNetB0 baseline notebook
├── ViT_Mammography.ipynb              ← Hybrid CNN-ViT notebook
│
├── csv/                               ← CBIS-DDSM metadata CSV files
│   ├── mass_case_description_train_set.csv
│   ├── mass_case_description_test_set.csv
│   ├── calc_case_description_train_set.csv
│   └── calc_case_description_test_set.csv
│
├── Data/                              ← CBIS-DDSM JPEG images
│   └── README.md                      ← Dataset download instructions
│
├── models/                            ← Saved model weights (.keras)
│   ├── efficientnetb0_phase1.keras
│   ├── efficientnetb0_phase2.keras
│   └── vit_hybrid_final.keras
│
└── outputs/                           ← All generated figures and results
    ├── final_results.csv
    ├── vit_results.csv
    ├── confusion_matrix.png
    ├── roc_curve.png
    ├── full_evaluation.png
    ├── phase1_training_curves.png
    ├── phase2_training_curves.png
    ├── vit_training_curves.png
    ├── vit_attention_rollout.png
    ├── data_distribution.png
    └── sample_images.png
```

> **Note:** Raw CBIS-DDSM images (~4 GB) and `.keras` model files are not
> included in this repository. See `Data/README.md` for download instructions.

---

## Results

| Model | AUC-ROC | Accuracy | Recall | Precision | F1 | MCC |
|---|---|---|---|---|---|---|
| EfficientNetB0 | **0.7454** | **70.45%** | 62.68% | **62.23%** | **62.45%** | **0.381** |
| Hybrid CNN-ViT | 0.5656 | 54.26% | **65.22%** | 44.33% | 52.79% | 0.123 |

Evaluated on held-out test set: **704 samples** (428 benign, 276 malignant).  
The Hybrid CNN-ViT achieves higher recall (+2.54 pp) — detecting 7 more
malignant cases — at the cost of more false positives (226 vs 105).

---

## Installation

```powershell
# 1. Clone the repository
git clone https://github.com/KandelSujata/ViT-based-XAI-in-Mammography.git
cd ViT-based-XAI-in-Mammography

# 2. Create virtual environment
python -m venv mammography-env
mammography-env\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

---

## Usage

Update `BASE_DIR` in Cell 0 of each notebook to match your local path:

```python
BASE_DIR = r"C:\Mammography_Project_Sujata\Project"
```

Then run the notebooks in this order:

| Step | Notebook | Purpose | Time (CPU) |
|---|---|---|---|
| 1 | `Mammography_ViT.ipynb` | EfficientNetB0 training + Grad-CAM | ~90 min |
| 2 | `ViT_Mammography.ipynb` | Hybrid CNN-ViT training + Attention Rollout | ~3–4 hrs |

---

## Models

### EfficientNetB0 — CNN Baseline
- ImageNet pretrained backbone
- Two-phase training: Phase 1 (10 epochs, lr=1e-3) → Phase 2 (7 epochs, lr=1e-5)
- XAI: **Grad-CAM** on `top_conv` layer

### Hybrid CNN-ViT
- EfficientNetB0 backbone → 7×7 feature maps → 49 tokens
- Single Transformer encoder block (4 heads, FFN dim=512)
- XAI: **Attention Rollout** via token-norm proxy

---

## Environment

| Item | Value |
|---|---|
| OS | Windows 11 Pro |
| CPU | Intel N97 |
| RAM | 16 GB |
| Python | 3.10 |
| TensorFlow | 2.21.0 |
| GPU | None (CPU only) |

---

## Citation

```
Kandel, S. (2026). Comparative Evaluation of CNN and Hybrid CNN-ViT
Architectures with Explainable AI for Mammographic Breast Cancer
Classification. MRes Dissertation, University of Wolverhampton.
```

---

## Acknowledgements

- CBIS-DDSM: Lee et al. (2017), The Cancer Imaging Archive
- EfficientNetB0: Tan & Le (2019)
- Vision Transformer: Dosovitskiy et al. (2020)
- Grad-CAM: Selvaraju et al. (2017)
- Attention Rollout: Abnar & Zuidema (2020)
