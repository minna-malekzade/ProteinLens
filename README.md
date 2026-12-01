# ProteinLens

### Protein Subcellular Localization Using Machine Learning and Deep Learning

ProteinLens is an end-to-end bioinformatics and machine learning project focused on predicting protein subcellular localization directly from amino acid sequences.

The project explores different levels of protein sequence representation, from amino acid composition to sequential patterns and pretrained protein language models.

## Project Objectives

- Predict protein subcellular localization from primary amino acid sequences.
- Compare traditional machine learning and deep learning architectures.
- Investigate the importance of amino acid composition and sequence order.
- Evaluate model performance across imbalanced localization classes.
- Develop an interactive protein localization prediction application.

## Biological Background

Protein localization is closely related to protein function. Amino acid composition, targeting signals, sequence motifs, and physicochemical properties can provide important information about where a protein is localized within a cell.

## Dataset

The project uses the DeepLoc 1.0 dataset.

| Dataset characteristic | Value |
|---|---:|
| Original protein sequences | 14,004 |
| Cleaned protein sequences | 13,809 |
| Localization classes | 10 |
| Training pool | 11,036 |
| Independent test set | 2,773 |

Dataset source: [DeepLoc 1.0](https://services.healthtech.dtu.dk/services/DeepLoc-1.0/)

## Planned Models

| Model | Protein representation | Status |
|---|---|---|
| Logistic Regression | Amino Acid Composition (AAC) | Planned |
| MLP | Amino Acid Composition (AAC) | Planned |
| 1D CNN | Sequence encoding | Planned |
| GRU | Sequential representation | Planned |
| Bidirectional GRU | Bidirectional sequence representation | Planned |
| ESM-2 + Mean Pooling | Pretrained protein embeddings | Planned |
| ESM-2 + Attention Pooling | Pretrained protein embeddings | Planned |

## Evaluation Metrics

- Accuracy
- Macro F1-score
- Weighted F1-score
- Precision
- Recall
- Confusion Matrix

## Project Structure

```text
ProteinLens/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_data_exploration.ipynb
├── results/
├── .gitignore
├── requirements.txt
└── README.md
```

## Technologies

Python, NumPy, Pandas, Biopython, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook.

Planned technologies: PyTorch, ESM-2 and FastAPI.

## Installation

```bash
pip install -r requirements.txt
```

The dataset is not included in this repository. Download the original FASTA file from the official DeepLoc website and place it in `data/raw/`.

Run the data exploration notebook to generate the processed dataset.

## Project Roadmap

- [x] Dataset selection
- [x] Exploratory data analysis
- [x] Data cleaning and preprocessing
- [x] Exact sequence overlap analysis
- [ ] Feature engineering
- [ ] Machine learning baseline
- [ ] Deep learning models
- [ ] Protein language models
- [ ] Model comparison and error analysis
- [ ] Prediction API
- [ ] Web application
- [ ] Final documentation

## Limitations

The project currently focuses on single-label protein localization. Class imbalance, sequence homology, and generalization to unseen proteins remain important considerations.

## Project Status

Under active development.

## References

- Almagro Armenteros et al. (2017). DeepLoc: prediction of protein subcellular localization using deep learning.
- Stärk et al. (2021). Light attention predicts protein location from the language of life.
- Lin et al. (2023). Evolutionary-scale prediction of atomic-level protein structure with a language model.