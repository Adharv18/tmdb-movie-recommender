# Movie Recommender System

A simple content-based movie recommendation system built with Python and Scikit-Learn. You give it a movie title, and it recommends 5 similar movies based on their plot, genre, keywords, cast, and director.

## Dataset

This project uses the **TMDB 5000 Movie Dataset** from Kaggle. Make sure you have both CSV files in the same folder as the notebook before running it:
* `tmdb_5000_movies.csv`
* `tmdb_5000_credits.csv`

## How It Works

1. **Data Cleaning:** Merges the movies and credits datasets on `title`, keeps only the useful columns (`movie_id`, `title`, `overview`, `genres`, `keywords`, `cast`, `crew`), and drops missing/duplicate rows.
2. **Feature Extraction:** Pulls out the genres, keywords, top 3 actors, and the director from the JSON columns.
3. **Text Preprocessing:** Removes spaces between names (so "Sam Worthington" becomes "SamWorthington" and doesn't get confused with other Sams), combines everything into a single `tags` column, and applies Porter Stemming using `nltk`.
4. **Vectorization & Similarity:** Converts the tags into word vectors using `CountVectorizer` (top 5,000 words) and calculates cosine similarity between all movies.

## Setup & Installation

Install the required libraries:

```bash
pip install pandas nltk scikit-learn jupyter
```

Then open `moviesReccomendationModel.ipynb` in Jupyter Notebook or VS Code and run all the cells.

## Example

```python
recommend("Avatar")
```

Output:
```text
Aliens vs Predator: Requiem
Aliens
Falcon Rising
Independence Day
Titan A.E.
```