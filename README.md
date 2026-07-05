<<<<<<< HEAD
# BingeSense
=======
# Movie Recommender

A full-stack movie recommendation project built with FastAPI and Streamlit. The app combines live TMDb data with a local TF-IDF recommendation model to show movie search results, detailed movie pages, and similar movie suggestions.

## What This Project Does

- Shows a home feed of trending, popular, top-rated, now playing, and upcoming movies
- Supports movie title keyword search with dropdown suggestions
- Opens a dedicated details view for a selected movie
- Displays poster, backdrop, overview, release date, and genres
- Recommends similar movies using a local TF-IDF model
- Recommends more movies from the same genre using TMDb discover APIs
- Falls back to genre-only recommendations if TF-IDF matching fails

## Tech Stack

- Backend: FastAPI
- Frontend: Streamlit
- Data processing: pandas, NumPy, SciPy, scikit-learn
- External movie data: TMDb API
- Local recommendation assets: pickle files generated from the notebook

## Project Structure

```text
movie-rec/
├── app.py                # Streamlit frontend
├── main.py               # FastAPI backend
├── requirements.txt      # Python dependencies
├── runtime.txt           # Python runtime version for deployment
├── movies.ipynb          # Notebook used to prepare the recommendation data
├── movies_metadata.csv   # Source dataset used for preprocessing/modeling
├── df.pkl                # Processed dataframe
├── indices.pkl           # Title-to-index mapping asset
├── tfidf.pkl             # Saved TF-IDF vectorizer
├── tfidf_matrix.pkl      # Saved TF-IDF sparse matrix
├── .env                  # Local environment variables
└── .gitignore
```

## How The App Works

### 1. Home feed

When the app loads, the Streamlit frontend calls the backend `/home` endpoint and shows a poster grid. The sidebar lets the user switch between:

- `trending`
- `popular`
- `top_rated`
- `now_playing`
- `upcoming`

### 2. Search flow

When a user types a movie title keyword:

- Streamlit sends the query to `/tmdb/search`
- The backend forwards the search to TMDb
- Streamlit parses the results into:
  - dropdown suggestions
  - a visual poster grid

The search UI does a contains-style title filter in the frontend so users see close word matches first.

### 3. Movie details page

When a user selects a movie:

- Streamlit stores the selected TMDb ID in session state
- the page switches from `home` to `details`
- the backend `/movie/id/{tmdb_id}` endpoint fetches the full movie details from TMDb

The details page shows:

- movie title
- poster
- backdrop image
- overview
- release date
- genres

### 4. Recommendation flow

The details page then requests `/movie/search` using the selected movie title.

That endpoint:

- finds the best TMDb match for the title
- fetches the movie details
- tries to compute TF-IDF recommendations from local assets
- enriches TF-IDF recommendations with posters from TMDb
- fetches genre-based recommendations from TMDb

If TF-IDF-based recommendations are unavailable, the UI falls back to `/recommend/genre`.

## Recommendation Logic

### TF-IDF recommendations

The local model uses precomputed pickle files:

- `df.pkl`
- `indices.pkl`
- `tfidf.pkl`
- `tfidf_matrix.pkl`

At FastAPI startup, these files are loaded into memory. For a given movie title:

- the title is normalized to lowercase
- the title is matched to a local dataframe row
- the TF-IDF vector for that movie is selected
- similarity scores are computed against the full matrix
- the top matching titles are returned

### Genre recommendations

Genre recommendations come from TMDb:

- fetch selected movie details
- take the first genre
- call TMDb discover for that genre
- return popular titles excluding the original movie

## Backend API

### `GET /health`

Simple health check.

Response:

```json
{"status":"ok"}
```

### `GET /home`

Returns home feed cards for the selected category.

Query parameters:

- `category`: `trending`, `popular`, `top_rated`, `upcoming`, `now_playing`
- `limit`: number of results, `1-50`

### `GET /tmdb/search`

Returns raw TMDb movie search results for a keyword query.

Query parameters:

- `query`: movie search keyword
- `page`: TMDb result page, `1-10`

### `GET /movie/id/{tmdb_id}`

Returns detailed information for a specific TMDb movie ID.

### `GET /recommend/genre`

Returns genre-based movie recommendations.

Query parameters:

- `tmdb_id`: selected movie ID
- `limit`: number of results, `1-50`

### `GET /recommend/tfidf`

Returns TF-IDF recommendations from the local model.

Query parameters:

- `title`: movie title
- `top_n`: number of recommendations, `1-50`

### `GET /movie/search`

Returns the combined response used by the details page:

- selected movie details
- TF-IDF recommendations
- genre recommendations

Query parameters:

- `query`: selected movie title
- `tfidf_top_n`: TF-IDF result count, `1-30`
- `genre_limit`: genre result count, `1-30`

## Setup

### Requirements

- Python 3.11
- A TMDb API key

`runtime.txt` currently targets:

```text
python-3.11.9
```

### 1. Create and activate a virtual environment

```powershell
cd C:\Users\krish\OneDrive\Desktop\nlp\movie-rec
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
pip install -r requirements.txt
```

### 3. Create a `.env` file

Add this in `movie-rec/.env`:

```env
TMDB_API_KEY=your_tmdb_api_key_here
```

You can get the key from your TMDb account dashboard after requesting API access.

## Running The Project

Open two terminals inside `movie-rec`.

### Terminal 1: start FastAPI

```powershell
.venv\Scripts\Activate.ps1
uvicorn main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

### Terminal 2: start Streamlit

```powershell
.venv\Scripts\Activate.ps1
streamlit run app.py
```

Frontend URL:

```text
http://localhost:8501
```

## Important Local Development Note

In `app.py`, `API_BASE` is currently written as:

```python
API_BASE = "https://movie-rec-466x.onrender.com" or "http://127.0.0.1:8000"
```

This always resolves to the deployed Render URL because non-empty strings are truthy in Python.

For local development, change it to:

```python
API_BASE = "http://127.0.0.1:8000"
```

If you want both local and deployed support, a better approach is to load the backend URL from an environment variable.

## Frontend Functionality

The Streamlit app includes:

- session-state based page routing between `home` and `details`
- query parameter support for sharable detail links
- cached API requests for search suggestions with a 30-second TTL
- adjustable grid column count from the sidebar
- a clean poster-card layout for browsing movies

## Backend Functionality

The FastAPI app includes:

- startup loading of local pickle assets
- safe TMDb requests with structured error handling
- CORS enabled for local frontend access
- typed Pydantic response models for movie cards, details, and bundled recommendations

## Data Assets

This project depends on local precomputed files:

- `df.pkl`
- `indices.pkl`
- `tfidf.pkl`
- `tfidf_matrix.pkl`

These are required for TF-IDF recommendations. If they are missing or corrupted:

- the app may fail on backend startup
- TF-IDF recommendation routes will not work

The raw dataset source file is:

- `movies_metadata.csv`

The notebook used to generate the saved assets is:

- `movies.ipynb`

## Error Handling And Fallbacks

- If `TMDB_API_KEY` is missing, the backend raises an error at startup
- If TMDb is unavailable, the backend returns `502` errors for upstream request failures
- If a title is not found in the local TF-IDF dataset, the bundled recommendation route falls back gracefully
- If TF-IDF recommendations cannot be built, the frontend shows genre recommendations only
- If posters are missing, the UI shows a text placeholder instead

## Known Limitations

- Search is powered by TMDb title search, so results depend on TMDb naming and availability
- TF-IDF recommendations only work for titles present in the local dataset
- Genre recommendations use only the first genre of a movie
- `app.py` currently hardcodes the deployed backend URL unless manually changed
- Some emoji text in the UI appears encoded incorrectly in the source file and could be cleaned up later

## Future Improvements

- Move `API_BASE` to environment configuration
- Add Docker support
- Add tests for API routes and recommendation helpers
- Add loading states and better error messages in Streamlit
- Add filtering by year, rating, and genre
- Improve recommendation quality with hybrid ranking

## Demo Flow

1. Start the FastAPI backend
2. Start the Streamlit frontend
3. Browse the home feed or type a movie keyword
4. Select a suggestion or open a movie card
5. View details, overview, and posters
6. Explore TF-IDF and genre-based recommendations

## License

No license file is currently included in this repository.
>>>>>>> 8a6e6bf (Initial commit)
