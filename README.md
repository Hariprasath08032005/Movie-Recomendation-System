# 🎬 Movie Recommendation System

An NLP-based movie recommendation system built for **Streamora**, an OTT streaming platform. The project compares two embedding techniques — **Word2Vec** and **Sentence Transformers** — to recommend the next movie a user is likely to watch, based on their recent viewing history.

---

## 📌 Problem Statement

Streamora noticed that users were largely ignoring its existing recommendations and manually searching for content instead — signaling that the current recommendation logic wasn't capturing real user preferences. This project analyzes 11 months of historical viewing behavior to build and evaluate a better content-based recommendation system.

## 🎯 Objective

Build and compare two NLP embedding-based recommendation models — **Word2Vec** and **Sentence Transformers** — to identify which approach most accurately predicts the next movie a user will watch, based on their 7 most recently watched titles.

---

## 📂 Dataset

| File | Rows | Columns | Description |
|---|---|---|---|
| `movie_dataset_title.csv` | 4,803 | `title`, `genres`, `overview` | Movie metadata used to build the embedding space |
| `Evaluation_Data.csv` | 2,000 | `movie_1`–`movie_7`, `date`, `movie_watch`, `past_success` | User viewing history used to evaluate recommendation accuracy |

---

## 🛠️ Tech Stack

- **Python**, **Pandas**, **NumPy**
- **Gensim** — Word2Vec model training
- **Sentence-Transformers** (`all-MiniLM-L6-v2`) — pre-trained sentence embeddings
- **Scikit-learn** — cosine similarity
- **Matplotlib** — visualizations
- **Gradio** — interactive demo interface

---

## ⚙️ Project Workflow

1. **Business Understanding** — Define the problem and objective
2. **Data Loading & Preparation** — Load data, handle missing values, reset index
3. **Exploratory Data Analysis** — Establish baseline recommendation success rate
4. **Word2Vec Model** — Tokenize text, train embeddings, average per movie
5. **Sentence Transformer Model** — Generate contextual embeddings using `all-MiniLM-L6-v2`
6. **Evaluation** — Check if the actual next-watched movie appears in the top-10 recommendations
7. **Model Comparison** — Compare success rates across baseline, Word2Vec, and Sentence Transformer
8. **Deployment** — Build a Gradio interface for real-time recommendations

---

## 📊 Results

| Model | Avg. Success Rate | Monthly Range |
|---|---|---|
| Past/baseline model | ~13.85% | — |
| Word2Vec | ~22.7% | ~17%–27% |
| **Sentence Transformer** | **~64.75%** | ~62%–68% |

The **Sentence Transformer model** significantly outperformed both the baseline and Word2Vec, showing that contextual, sentence-level embeddings capture user intent and content similarity far better than static word-level embeddings.

---

## 🚀 How to Run

1. Clone the repository
   ```bash
   git clone <repo-url>
   cd <repo-name>
   ```

2. Install dependencies
   ```bash
   pip install numpy==1.26.4 scikit-learn==1.6.1 scipy==1.13.1 gensim==4.3.3 sentence-transformers==3.4.1 gradio==5.33.0 pandas==2.2.2
   ```

3. Open and run the notebook
   ```bash
   jupyter notebook Movie_Recommendation_system.ipynb
   ```

4. Launch the Gradio demo (included in the notebook) to get live recommendations by selecting 3 movies from a dropdown.

---

## 🖥️ Demo

The final Sentence Transformer model is deployed via a **Gradio** interface — users select 3 previously watched movies from dropdown menus and instantly receive 10 recommended movies.

---

## 📁 Repository Structure

```
├── Movie_Recommendation_system.ipynb   # Main notebook: EDA, modeling, evaluation, deployment
├── Dataset
|    ├── movie_dataset_title.csv             # Movie metadata (title, genres, overview)
|    ├── Evaluation_Data.csv                 # User viewing history for evaluation
└── README.md                           # Project documentation
```

---

## 🔮 Future Enhancements

- Incorporate additional user behavior signals (ratings, watch duration, skips)
- Add richer metadata (cast, director, release year)
- Fine-tune transformer architectures on domain-specific data
- Hybrid recommendation combining collaborative and content-based filtering

---

## 📄 License

This project is for educational/portfolio purposes.