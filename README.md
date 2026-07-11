# BAN-DHATE v1.2 (Cleaned & Expanded Release)

> A Bangla Dialect Hate Speech Dataset for Dialect-Aware Natural Language Processing

BAN-DHATE v1.2 is a cleaned and expanded release of the **BAN-DHATE** corpus introduced in our IEEE conference paper. The dataset contains manually curated Bangla dialectal text annotated for **binary hate speech classification** across four major dialect regions of Bangladesh.

This public release is intended to support research in:

- Hate Speech Detection
- Bangla Natural Language Processing (NLP)
- Offensive Language Detection
- Dialect-Aware Language Modeling
- Cyberbullying Detection
- Large Language Models (LLMs)
- Content Moderation Systems

---

# Dataset Overview

| Property | Value |
|----------|------:|
| Total Samples | **8,249** |
| Labels | **2** |
| Regions | **4** |
| Language | Bangla |
| File Format | CSV, XLSX |
| Annotation | Manual |

---

# Dataset Schema

| Column | Type | Description |
|---------|------|-------------|
| `text` | String | Bangla dialect sentence |
| `label` | Integer | `0 = Non-Hate Speech`, `1 = Hate Speech` |
| `region` | String | `Barishal`, `Bogura`, `Chittagong`, `Noakhali` |

---

# Dataset Statistics

## Class Distribution

| Region | Non-Hate | Hate | Total |
|---------|---------:|-----:|------:|
| Barishal | 1,067 | 1,107 | 2,174 |
| Bogura | 1,022 | 1,166 | 2,188 |
| Chittagong | 954 | 996 | 1,950 |
| Noakhali | 962 | 975 | 1,937 |
| **Total** | **4,005** | **4,244** | **8,249** |

Overall class ratio:

- Non-Hate Speech: **48.55%**
- Hate Speech: **51.45%**

---

# Data Collection

The dataset consists of Bangla dialectal sentences collected and manually annotated for hate speech detection.

The corpus covers four geographically distinct Bangla dialects:

- Bogura
- Barishal
- Chittagong
- Noakhali

Each sample includes:

- Dialect-aware text
- Binary hate speech label
- Region identifier

---

# Public Release Notes (v1.2)

Compared with the original research dataset, this public release includes:

- Removal of duplicate entries
- Resolution of conflicting annotations
- Correction of region name inconsistencies
- Removal of malformed samples
- Standardized formatting
- Quality verification for public distribution

---

# Research Applications

BAN-DHATE can be used for:

- Hate Speech Detection
- Offensive Language Detection
- Bangla Text Classification
- Dialect Identification
- Transfer Learning
- Transformer-based Models
- BanglaBERT Fine-tuning
- Explainable AI (LIME, SHAP)
- Content Moderation

---

# Repository Structure

```
BAN-DHATE/
│
├── dataset/
│   ├── final_unique_bandhate_v1.2.csv
│   └── final_unique_bandhate_v1.2.xlsx
│
├── README.md
├── LICENSE
└── citation.bib
```

---

# Citation

If you use this dataset in your research, please cite:

```bibtex
@INPROCEEDINGS{11545621,
  author={Alam, Nur and Muktadi, Md. Taisirul and Omi, Madhubi Ashraf and Karim, Sakib},
  booktitle={2026 IEEE 2nd International Conference on Quantum Photonics, Artificial Intelligence & Networking (QPAIN)}, 
  title={BAN-DHATE: Slaying Dialectal Hate with BanglaBERT Intelligence}, 
  year={2026},
  volume={},
  number={},
  pages={1-6},
  keywords={Modeling;Hate speech;Machine learning;Voice activity detection;Accuracy;Printing;Machining;Deep learning;Support vector machines;Transformers;Hate Speech;BIDWESH;BAN-DHATE;LIME;CNN;BiLSTM;BanglaBERT;Dialect-Aware Detection;Explainable AI},
  doi={10.1109/QPAIN69676.2026.11545621}}
```

---

# License

This dataset is distributed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** license.

See the `LICENSE` file for details.

---

# Disclaimer

This dataset contains offensive, abusive, and hateful language collected solely for academic research and the development of safer NLP systems.

The opinions and language contained in the dataset do not represent the views of the authors.
