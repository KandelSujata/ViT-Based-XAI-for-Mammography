# Dataset Setup — CBIS-DDSM

This project uses the **CBIS-DDSM** (Curated Breast Imaging Subset of the Digital Database for Screening Mammography) dataset.

> Lee, R.S., Gimenez, F., Hoogi, A., Miyake, K.K., Gorovoy, M. and Rubin, D.L. (2017).
> A curated mammography data set for use in computer-aided detection and diagnosis research.
> *Scientific Data*, 4, p.170177.

---

## Dataset Summary

| Property | Value |
|---|---|
| Total cases | 3,566 |
| Benign cases | 2,110 |
| Malignant cases | 1,456 |
| Image format | JPEG (cropped lesion patches) |
| Labels | Biopsy-verified: MALIGNANT / BENIGN / BENIGN_WITHOUT_CALLBACK |
| Annotations | Expert pixel-level segmentation masks for mass and calcification |

---

## Download Instructions

The CBIS-DDSM dataset is hosted on **Kaggle** and is free to download with a Kaggle account.

### Step 1 — Create a Kaggle account

Go to [https://www.kaggle.com](https://www.kaggle.com) and sign up for a free account if you do not already have one.

### Step 2 — Accept the dataset licence

Visit the dataset page and click **Download**. You must accept the terms before downloading:

```
https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset
```

### Step 3 — Download via Kaggle CLI (recommended)

Install the Kaggle CLI:

```bash
pip install kaggle
```

Place your `kaggle.json` API token (from Kaggle → Account → Create API Token) in:

```
# Windows
C:\Users\<YourUsername>\.kaggle\kaggle.json

# macOS / Linux
~/.kaggle/kaggle.json
```

Then download the dataset:

```bash
kaggle datasets download -d awsaf49/cbis-ddsm-breast-cancer-image-dataset
```

### Step 4 — Extract the archive

```bash
# Windows (PowerShell)
Expand-Archive cbis-ddsm-breast-cancer-image-dataset.zip -DestinationPath raw_data

# macOS / Linux
unzip cbis-ddsm-breast-cancer-image-dataset.zip -d raw_data
```

---

## Required Directory Structure

After extraction, your data folder must match this structure exactly for the notebooks to work without modification:

```
raw_data/
├── csv/
│   ├── mass_case_description_train_set.csv
│   ├── mass_case_description_test_set.csv
│   ├── calc_case_description_train_set.csv
│   └── calc_case_description_test_set.csv
├── jpeg/
│   ├── 1.3.6.1.4.1.9590.100.1.2.xxx/   ← DICOM-derived JPEG folders
│   └── ...
├── outputs/                              ← created automatically by notebooks
└── models/                               ← created automatically by notebooks
```

> The `outputs/` and `models/` directories are created automatically when you run the notebooks. You do not need to create them manually.

---

## Update Data Paths in Notebooks

After placing the data, update `BASE_DIR` at the top of each notebook to point to your `raw_data` folder.

**Mammography_ViT_Classifier_recovered.ipynb** — Cell 0:

```python
BASE_DIR   = r"C:\your\path\to\raw_data"    # ← update this line
CSV_DIR    = os.path.join(BASE_DIR, "csv")
JPEG_DIR   = os.path.join(BASE_DIR, "jpeg")
OUTPUT_DIR = os.path.join(BASE_DIR, "outputs")
MODEL_DIR  = os.path.join(BASE_DIR, "models")
```

**Vision_Transformer_ViT_Hybrid_Model.ipynb** — Cell 0:

```python
BASE_DIR   = r"C:\your\path\to\raw_data"    # ← update this line
CSV_DIR    = os.path.join(BASE_DIR, "csv")
JPEG_DIR   = os.path.join(BASE_DIR, "jpeg")
OUTPUT_DIR = os.path.join(BASE_DIR, "outputs")
MODEL_DIR  = os.path.join(BASE_DIR, "models")
```

For **macOS / Linux**, use forward slashes:

```python
BASE_DIR = "/home/yourname/raw_data"
```

---

## CSV Label Alignment — Critical Note

The CBIS-DDSM CSV files contain inconsistent capitalisation in the `pathology` column (e.g. `"Malignant"`, `"MALIGNANT"`, `"malignant"`). Both notebooks apply the following fix automatically:

```python
merged['pathology'] = (merged['pathology']
                       .astype(str)
                       .str.strip()
                       .str.upper())
```

This is already implemented in the notebooks. **Do not skip this cell** or you will get zero malignant cases.

---

## Dataset Split Used in This Study

| Split | Total | Benign | Malignant |
|---|---|---|---|
| Training | ~2,494 | ~1,477 | ~1,017 |
| Validation | ~536 | ~317 | ~219 |
| Test (held-out) | 704 | 428 | 276 |

Splits are created using `sklearn.model_selection.train_test_split` with `stratify=label` and `random_state=42`. The test set is derived from the original CBIS-DDSM CSV `split=test` column and is never used during training or validation.

---

## Alternative: Download from TCIA (official source)

The original CBIS-DDSM dataset is also available from The Cancer Imaging Archive (TCIA) as DICOM files. The Kaggle version used in this project contains pre-converted JPEG images and is substantially easier to work with for machine learning:

```
Official TCIA: https://www.cancerimagingarchive.net/collection/cbis-ddsm/
Kaggle JPEG version: https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset
```

**This project uses the Kaggle JPEG version only.** The TCIA DICOM version requires additional conversion steps not covered here.

---

## Disk Space Requirements

| Item | Size |
|---|---|
| Kaggle ZIP archive | ~3.9 GB |
| Extracted JPEG images | ~4.2 GB |
| CSV metadata files | ~10 MB |
| Model outputs (`.keras` files) | ~250 MB |
| **Total required** | **~8.5 GB** |

---

## Licence

The CBIS-DDSM dataset is made available under the **TCIA Data Usage Policy**:

```
https://www.cancerimagingarchive.net/data-usage-policies-and-restrictions/
```

By downloading and using this dataset you agree to:
- Cite the original dataset paper (Lee et al., 2017) in any publication
- Not use the data for commercial purposes without explicit permission
- Not attempt to re-identify any patient from the imaging data

---

## Verification

After extraction, run this quick check in Python to verify your setup:

```python
import os
import pandas as pd

BASE_DIR = r"C:\your\path\to\raw_data"   # update this

csv_files = [
    'mass_case_description_train_set.csv',
    'mass_case_description_test_set.csv',
    'calc_case_description_train_set.csv',
    'calc_case_description_test_set.csv',
]

print("Checking CSV files...")
for f in csv_files:
    path = os.path.join(BASE_DIR, 'csv', f)
    df = pd.read_csv(path)
    print(f"  {f}: {len(df)} rows")

jpeg_count = sum(
    len(files)
    for _, _, files in os.walk(os.path.join(BASE_DIR, 'jpeg'))
    if any(f.endswith('.jpg') or f.endswith('.jpeg') for f in files)
)
print(f"\nJPEG images found: {jpeg_count}")
print("Expected: ~10,000+")
```

If all four CSV files load and JPEG count exceeds 10,000, your dataset is correctly set up.
