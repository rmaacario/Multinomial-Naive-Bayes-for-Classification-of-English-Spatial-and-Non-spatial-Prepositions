# Multinomial Naive Bayes for spatial and non-spatial prepositions

*In* means a place in "My classroom is in this building", but not in "We finished the research in the morning". This notebook trains a classifier to tell the two uses apart.

It has two versions of Multinomial Naive Bayes, one coded from scratch in Python and one from scikit-learn. They give the same answer for all 175 sentences.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rmaacario/Multinomial-Naive-Bayes-for-Classification-of-English-Spatial-and-Non-spatial-Prepositions/blob/main/A_Naive_Bayes_Classifier_of_Spatial_Prepositions.ipynb)

## Data

175 English sentences from grammar websites, labeled by hand: 86 spatial and 89 non-spatial. They are in the first cell of the notebook.

## Results

| | Accuracy |
|---|---|
| Naive Bayes | 0.74 |
| Always guessing the most common class | 0.51 |

These are averages over 100 splits (5-fold cross-validation, 20 times). The dataset is small, so one split alone is not reliable. In the one shown in the notebook, accuracy was 0.57 on 35 sentences.

The model only counts words, so it learns from the nouns and verbs around the preposition. Words such as *room*, *table* and *sat* point to a place. It does not know which object is where.

## Run it

Open the notebook in Colab, or install the packages and run it on your computer:

```bash
pip install nltk scikit-learn pandas matplotlib notebook
jupyter notebook A_Naive_Bayes_Classifier_of_Spatial_Prepositions.ipynb
```

## Background

I started this work during my master's at the University of São Paulo and presented it at ENAPOL 2023.

Rafael Macário Fernandes · [Portfolio](https://rmaacario.github.io/portfolio)
