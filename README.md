# NIH Chest X-ray Sample (ChestX-ray14)

[![Dataset](https://img.shields.io/badge/Dataset-NIH%20ChestX--ray14-4E9A06)](#)
[![Kaggle](https://img.shields.io/badge/Kaggle-Access%20required-20BEFF?logo=kaggle)](https://www.kaggle.com/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas)](https://pandas.pydata.org/)
[![Pillow](https://img.shields.io/badge/Pillow-10.x-DB7093)](https://python-pillow.org/)

Small sample of images and labels from the public NIH Chest X-ray dataset (ChestX-ray14), published by the NIH Clinical Center and widely accessible via Kaggle.
This sample is meant for quick exploration, demos, and prototyping without downloading the full dataset.

This repository includes a subset of images and the corresponding labels file. Use is subject to the NIH’s terms/licenses and, where applicable, Kaggle’s Terms of Use.

---

## 🚀 Tools
- Python 3.10+
- Pandas, Pillow (PIL), Matplotlib (optional)
- Kaggle CLI (optional, only if you want to download the full dataset)

---

## 📂 Structure

- `images/`: sample images (`.png`). Filenames match the `Image Index` column.
- `sample_labels.csv`: sample metadata/labels.

---

## 🧾 CSV Fields

- `Image Index`: image filename
- `Finding Labels`: multi-label field separated by `|` (e.g., `Atelectasis`, `Cardiomegaly`, `Effusion`, `Infiltration`, `Mass`, `Nodule`, `Pneumonia`, `Pneumothorax`, `Consolidation`, `Edema`, `Emphysema`, `Fibrosis`, `Pleural_Thickening`, `Hernia`, `No Finding`)
- `Follow-up #`: exam index in the patient timeline
- `Patient ID`: anonymized identifier
- `Patient Age`: age (`Y` suffix = years)
- `Patient Gender`: `M` or `F`
- `View Position`: projection (`PA`, `AP`, etc.)
- `OriginalImageWidth`, `OriginalImageHeight`: original dimensions
- `OriginalImagePixelSpacing_x`, `OriginalImagePixelSpacing_y`: reported pixel spacing

---

## ⚙️ How to Use

### 🔹 Option 1: Quick exploration with Python (recommended)

Prerequisites:
- [Python 3.10+](https://www.python.org/downloads/)

Steps (macOS/Linux - zsh):

```bash
# create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate

# install useful dependencies
pip install pandas pillow matplotlib

# run a quick inline Python test (or use a script)
python - << 'PY'
import pandas as pd
from pathlib import Path
from PIL import Image
import matplotlib.pyplot as plt

root = Path('.')
df = pd.read_csv(root / 'sample_labels.csv')
print(df.head())

img_name = df.loc[0, 'Image Index']
img = Image.open(root / 'images' / img_name).convert('RGB')
plt.imshow(img)
plt.axis('off')
plt.title(img_name)
plt.show()
PY
```

### 🔹 Option 2: Download the full dataset via Kaggle (optional)

Prerequisites:
- [Kaggle CLI](https://github.com/Kaggle/kaggle-api) configured (`~/.kaggle/kaggle.json`) and acceptance of the dataset terms

General steps (replace `<owner>/<dataset>` with the exact ChestX-ray14 identifier on Kaggle after accepting the terms):

```bash
# create a folder for the full download
mkdir -p data_full && cd data_full

# download (placeholder slug example)
kaggle datasets download -d <owner>/<dataset> -p . --unzip
```

Note: names and structure of the full dataset may differ from this sample. Check the dataset’s official page for instructions and licenses.

---

## 📎 References to the Full Dataset

- NIH Clinical Center (ChestX-ray14): search for "ChestX-ray14 NIH Clinical Center".
- Kaggle: search for "NIH Chest X-ray (ChestX-ray14)".

Notes:
- To download the full dataset, you must accept the NIH and/or Kaggle terms of use.
- The full dataset contains a large volume of PA/AP images with labels mined from reports (see citation below).

---

## 📜 License and Usage

- Images and metadata belong to the NIH Clinical Center and are provided for research under their terms. Kaggle usage also requires agreeing to their terms.
- This repository only repackages a small sample for educational/demo purposes, with no warranties. Verify original licenses before commercial use or redistribution.
- Consider adding a `LICENSE` file for original content in this repository (e.g., scripts), clarifying that third-party data follows the source licenses.

---

## 🤝 Contributions

- Feel free to open an issue or PR to improve the README or sample organization.
- For licensing/terms concerns, open an issue so we can adjust as needed.
