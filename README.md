# 🔎 FindIt AI — Smart Lost & Found System

Report a lost or found item and the AI ranks the most likely matches, even when the descriptions use different words (e.g. "purse" vs "wallet").

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/muhammdkhayyam/findit-ai-smart-lost-found/blob/main/FindIt_AI_Colab.ipynb)

## Features
- Report lost / found items (optional photo)
- AI matching with a "why this match?" explanation
- Dashboard, browse and search, PIN-protected staff actions
- Masked contact details for privacy

## How it works
1. Clean text and map synonyms (purse → wallet, mobile → phone)
2. TF-IDF on words (1–2 grams) and on characters (3–5 grams)
3. Cosine similarity: `S = 0.72·S_word + 0.28·S_char` plus small category/location bonuses
4. Rank results and show shared keywords

A similarity score is a ranking signal, not proof of ownership. A person must verify before an item is returned.

## Run
Click the Colab badge, then **Runtime → Run all**. Open the public Gradio link at the bottom.

## Tech
Python · SQLite · scikit-learn · Gradio · Plotly

## Limitations and future work
Text-only matching, English-focused, small hand-made demo evaluation (not real-world accuracy). Next: Urdu support, sentence-transformers, image similarity, authentication, notifications.

All demo data is fictional.
