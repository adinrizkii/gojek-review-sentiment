# Data

The dataset is **not stored in this repository**. Download it from Kaggle:

**[Gojek Playstore Reviews](https://www.kaggle.com/datasets/dewanakretarta/gojek-playstore-reviews)**

1. Download the file from the Kaggle page (you need a free Kaggle account).
2. Save it here as `data/gojek.xlsx`.

| Column | Used | Description |
|---|:---:|---|
| `reviewId` | ✓ | Unique review ID |
| `content` | ✓ | Review text (Indonesian) |
| `score` | ✓ | Star rating, 1–5 |
| `at` | ✓ | Review timestamp |
| `userName`, `userImage` | – | Same value ("Pengguna Google") for every row, so not informative |
| `thumbsUpCount`, `reviewCreatedVersion`, `replyContent`, `repliedAt`, `appVersion` | – | Not used |

The version used in the notebook has 65,535 reviews dated 10 May 2025 to 27 Oct 2026.
