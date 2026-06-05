# Eksperimen SML Fajaryan-Wijananto

Repository ini berisi eksperimen awal sesuai Template Eksperimen MSML.

## Struktur

- `breast_cancer_raw/breast_cancer.csv`: dataset raw Breast Cancer Wisconsin.
- `preprocessing/Eksperimen_Fajaryan-Wijananto.ipynb`: notebook eksperimen dari template MSML.
- `preprocessing/breast_cancer_preprocessing/breast_cancer_preprocessed.csv`: dataset hasil preprocessing siap training.

## Cara Menjalankan

```bash
cd preprocessing
jupyter nbconvert --to notebook --execute Eksperimen_Fajaryan-Wijananto.ipynb --inplace
```
