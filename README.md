# Enhancing Ambiguity Detection in Software Requirements Through Linguistic Feature Integration

**CSI5187 · Applications of NLP and ML in Software Engineering · University of Ottawa**  
Xiangrong Feng and Hanley Han

This project compares six models for detecting ambiguity in English software requirements. It tests whether WordNet features and syntactic dependencies improve classification across six labels: Lexical, Syntactic, Semantic, Syntax, Pragmatic and Clean.

## How to run

1. Install the required dependencies using `pip install -r requirements.txt`.
2. Download and extract the repository. Upload the project folder to Google Drive as `My Drive/CSI5187_Final_Project`.
3. Open the [notebooks](notebooks/) in Google Colab. Run the setup cells to mount Drive and load dependencies. Update `PROJECT_ROOT` if you use a different folder.
4. Run notebooks 01–02 for preprocessing, 03 for annotation analysis, 04–09 for the models and 10 for comparison. To compare saved predictions without retraining, go directly to notebook 10.

## Results

| Model | Representation | Accuracy | Macro-F1 | Weighted-F1 |
|---|---|---:|---:|---:|
| M1 | TF-IDF and linear SVM | 0.697 | **0.569** | 0.692 |
| M2 | GloVe-BiLSTM | 0.700 | 0.566 ± 0.011 | 0.692 |
| M3 | M2 with static WordNet sense counts | 0.686 | 0.558 ± 0.013 | 0.686 |
| M4 | M3 with seven part-of-speech and dependency ratios | 0.695 | 0.548 ± 0.018 | 0.687 |
| M3+ | M3 with context-aware sense uncertainty | 0.691 | 0.547 ± 0.011 | 0.684 |
| M4+ | M4 with a dependency graph over BiLSTM states | 0.692 | 0.557 ± 0.016 | 0.687 |

M1 achieved the highest test Macro-F1. Neural scores are averages over three seeds. The ± values show the standard deviation. M3+ refers to the full configuration with all static and contextual features, and M4+ refers to the dependency-graph variant. M3+ and M4+ were trained in different computational environments from M1–M4 and should be compared with their own controls, which are reported in notebook 10.

## Files
- [requirements.txt](requirements.txt) — Python dependencies required to run the notebooks.
- [data/](data/) — Dataset, annotations, splits and linguistic features.
- [notebooks/](notebooks/) — Colab notebooks for preprocessing, training and evaluation.
- [resources/](resources/) — Cached GloVe embeddings.
- [results/](results/) — Predictions, metrics and figures.

## References

- [Fault-Prone SRS Dataset](https://www.kaggle.com/datasets/corpus4panwo/fault-prone-srs-dataset)
- Muhamad et al. (2023). [Fault-Prone Software Requirements Specification Detection Using Ensemble Learning for Edge/Cloud Applications](https://doi.org/10.3390/app13148368).
- Abdeahad et al. (2026). [Accurate and Robust Ambiguity Detection in Software Requirements Documents Using a GloVe-BiLSTM Deep Learning Framework with Data Augmentation](https://doi.org/10.1038/s41598-026-48700-2).
- [spaCy English Language Models](https://spacy.io/models/en)
- Zhang et al. (2018). [Graph Convolution over Pruned Dependency Trees Improves Relation Extraction](https://aclanthology.org/D18-1244/).
