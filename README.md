# Gojek App Review Sentiment Analysis

Sentiment classification (negative / neutral / positive) of **65,535 Indonesian Google Play reviews** of the Gojek app. The labels come from a domain-adjusted lexicon, and two models learn them: a fast **TF-IDF + Linear SVM** baseline and a fine-tuned **IndoBERTweet** transformer.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-LinearSVC-F7931E?logo=scikitlearn&logoColor=white)
![Transformers](https://img.shields.io/badge/HuggingFace-IndoBERTweet-FFD21E?logo=huggingface&logoColor=black)
![Status](https://img.shields.io/badge/status-manual%20label%20audit%20in%20progress-blue)

## Key results

| Model | Accuracy | Macro-F1 | Neutral F1 | Training time |
|---|---:|---:|---:|---:|
| TF-IDF + Linear SVM | 0.864 | 0.833 | 0.734 | 0.5 s (CPU) |
| **IndoBERTweet (fine-tuned)** | **0.881** | **0.858** | **0.780** | 8.8 min (T4 GPU) |

*Test set of 4,322 reviews, scored against the lexicon labels.*

- **Fixing the lexicon helped a lot.** Domain adjustment raised agreement with user star ratings from 61.5% to 68.3%. Cohen's κ went from 0.32 (weak) to 0.46 (moderate).
- **IndoBERTweet scored best overall**, and its biggest gain was on the hard neutral class (+4.6 F1 points).
- **The transformer picks up context the lexicon misses.** IndoBERTweet disagreed with the lexicon label on 513 test reviews. In 51.9% of those, its prediction matched the user's own star rating.

![Confusion matrices](reports/figures/model_confusion_matrix.png)

## Business question

App reviews arrive faster than a team can read them. This project asks three questions. Can sentiment be labelled automatically without manual annotation? How far can those labels be trusted, compared with the star rating the user gave? Is a transformer worth its extra cost over a classic baseline?

## Data

- **Source:** [Gojek Playstore Reviews on Kaggle](https://www.kaggle.com/datasets/dewanakretarta/gojek-playstore-reviews)
- **Coverage:** 65,535 reviews, May 2025 to Oct 2026
- **Columns used:** `reviewId`, `content`, `score` (1–5 stars), `at` (timestamp)
- After cleaning, 632 empty texts and 21,691 duplicate texts were removed, which left **43,212 unique reviews**.

The dataset is not included in this repo. See [`data/README.md`](data/README.md) for download steps.

## Method

```
Raw reviews ─► Cleaning & slang normalisation ─► Lexicon labelling (InSet + domain fixes)
                                                         │
                         ┌───────────────────────────────┴──────────────┐
                         ▼                                               ▼
              Validate vs star rating                    Stratified 80/10/10 split
              (agreement, Cohen's κ)                                     │
                                                    ┌────────────────────┴────────────┐
                                                    ▼                                 ▼
                                          TF-IDF (1–2 gram) + LinearSVC      IndoBERTweet fine-tuning
                                          C tuned on validation              3 epochs, fp16, best epoch on validation
                                                    └──────────────► Macro-F1, confusion matrix, error analysis
```

1. **Preprocessing:** HTML unescaping, Unicode NFKC, lowercasing, URL removal, collapsing repeated letters (`mantappp` → `mantap`), and slang normalisation with the *Colloquial Indonesian Lexicon* (4,331 entries, e.g. `gk` → `enggak`). No stopword removal or stemming, because negations like *tidak* and affixes carry sentiment.
2. **Lexicon labelling:** I used the [InSet](https://github.com/fajri91/InSet) lexicon. The raw version weights function words (e.g. `yang` −5) and domain words (`aplikasi` −4), and it lacks common review words such as `kecewa`. I fixed this in three ways: neutral word lists, a two-word negation window, and weight corrections. All fixes are based on word meaning, not tuned to match ratings.
3. **Label validation:** Star ratings were used only as an independent check (1–2 = negative, 3 = neutral, 4–5 = positive), never as training targets.
4. **Modelling:** A stratified 80/10/10 split (34,568 / 4,322 / 4,322), with TF-IDF fitted on the training set only. Both models choose hyperparameters on validation, and the test set is used once.
5. **Evaluation:** The main metric is macro-F1, so the smaller neutral class (13.7%) counts equally.

| Lexicon version | Agreement with rating | Cohen's κ |
|---|---:|---:|
| InSet (raw) | 61.5% | 0.325 |
| InSet + domain adjustment | **68.3%** | **0.458** |

![Lexicon label by star rating](reports/figures/lexicon_label_by_rating.png)

## Limitations

- The labels are automatic, not human annotations. The models learn the lexicon's view of sentiment, which favours word-based TF-IDF.
- Users are inconsistent. Some 5-star reviews are complaints and some 1-star reviews are praise, so agreement with ratings has a ceiling. Neutral is the hardest class.
- The data covers Google Play only.
- **Next step:** a blind manual audit of 150 stratified test reviews by two annotators, to measure inter-rater κ and evaluate both models against human labels.

## Repository structure

```
gojek-review-sentiment/
├── notebooks/
│   └── gojek_sentiment_analysis.ipynb   # full pipeline with outputs (in Bahasa Indonesia)
├── reports/figures/                     # charts exported from the notebook
├── data/README.md                       # how to get the dataset
├── requirements.txt
└── README.md
```

## How to run

**Google Colab (recommended, needs a GPU for IndoBERTweet)**
1. Open the notebook in Colab and set *Runtime → Change runtime type → T4 GPU*.
2. Put the dataset at `My Drive/Text Mining/gojek.xlsx`, or edit `FOLDER_DRIVE`.
3. Run all cells.

**Locally**
```bash
pip install -r requirements.txt
# place the dataset at data/gojek.xlsx, then:
cd notebooks && jupyter notebook gojek_sentiment_analysis.ipynb
```
For a CPU-only run, set `PTM_SKIP_TRANSFORMER=1` to train only the SVM, or `PTM_SMOKE=1` for a quick 3,000-row check.

## References

- Koto, F. & Rahmaningtyas, G. Y. (2017). *InSet Lexicon: Evaluation of a Word List for Indonesian Sentiment Analysis in Microblogs.* IALP.
- Koto, F., Lau, J. H. & Baldwin, T. (2021). *IndoBERTweet: A Pretrained Language Model for Indonesian Twitter.* EMNLP.
- Salsabila, N. A. et al. (2018). *Colloquial Indonesian Lexicon.* IALP.
- Landis, J. R. & Koch, G. G. (1977). *The Measurement of Observer Agreement for Categorical Data.* Biometrics.

## Author

**Adin Wahyu Rizki**, Statistics, Universitas Sebelas Maret
[LinkedIn](https://linkedin.com/in/adinrizki) · adinwahyurizki14@gmail.com
