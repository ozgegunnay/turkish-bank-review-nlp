# Turkish Bank Review NLP: Complaint Detection & Routing

Senior thesis and multidisciplinary design project at Yıldız Technical University, Department of Mathematical Engineering (advisor: Prof. Dr. Fatma Aydın Akgün). Built by Özge Günay and Muhammed Hasan Karaaslan.

**Live demo:** https://sikayet-paneli.vercel.app/

## What it does

The platform collects customer reviews of Turkish banks, detects complaints with a fine-tuned BERTurk model, routes each complaint to the right bank department and ranks it by urgency, so bank staff see the most critical complaints first.

## Results

| | |
|---|---|
| Dataset | 104,966 reviews from 10 Turkish banks (Google Play, App Store, X) |
| Sentiment (3-class, BERTurk) | 0.80 macro-F1 (TF-IDF + Logistic Regression baseline: 0.78) |
| Complaint recall | 95.6% |
| Unseen banks | 91.4% accuracy on 29,390 reviews from banks not seen in training |
| Department routing | 12 departments, hybrid BERTurk + multilingual-e5 model |
| Urgency | 4 levels, TF-IDF + Ridge regression |
| Fraud detection | 15 sub-types, rule-based patterns |

## Pipeline

1. **Data collection:** Google Play and App Store scrapers, running daily
2. **Cleaning and labeling:** sentiment, department and urgency labels
3. **Modeling:** BERTurk fine-tuning, compared with TF-IDF baselines
4. **Routing and urgency scoring**
5. **Serving:** Dockerized FastAPI service on Hugging Face Spaces, data in Supabase (PostgreSQL)
6. **Dashboard:** React app on Vercel with complaint queues sorted by urgency

## Tech stack

Python, pandas, scikit-learn, PyTorch, Hugging Face Transformers, FastAPI, Docker, Supabase (PostgreSQL), React, Vercel

## This repository

This repository contains the data collection step (`src/scrape_playstore.py`). The rest of the platform (model training, API and dashboard) lives in the team's project repository.

### Setup

```bash
pip install -r requirements.txt
python src/scrape_playstore.py --count 2000
```

Output is saved to `data/raw/<bank>_playstore.csv` (columns: banka, kaynak, reviewId, tarih, puan, yorum, thumbsUpCount). Raw data is not committed.

### Project structure

```
src/          data collection and model code
data/raw/     raw data (not committed)
notebooks/    analysis notebooks
```
