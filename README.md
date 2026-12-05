# 🎬 Movie Recommendation System

A Content-Based Movie Recommendation System built using Python, NLP techniques, and Machine Learning. The application recommends the top 5 similar movies based on the movie selected by the user.

The project uses movie metadata, text preprocessing, Porter Stemming, CountVectorizer, and Cosine Similarity to identify movies with similar content.

## 📌 Project Overview

This project implements a content-based recommendation system that suggests movies based on their content and metadata.

It analyzes movie genres, keywords, cast, director, and overview to find movies with similar characteristics.

The application is built using Streamlit, allowing users to select a movie and receive five recommendations.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Streamlit
- Pickle
- Git & GitHub

## 📂 Dataset

The project uses two datasets:

- `tmdb_5000_movies.csv`
- `tmdb_5000_credits.csv`

The datasets contain movie information such as titles, genres, keywords, cast, crew, and overviews.

## ⚙️ Project Workflow

### 1. Data Collection and Preprocessing

- Loaded movie and credits datasets using Pandas.
- Merged both datasets using the movie title.
- Selected relevant features: genres, keywords, overview, cast, and crew.
- Handled missing values.
- Extracted genre names and keywords.
- Extracted the top 3 cast members.
- Extracted the movie director.
- Removed spaces from names to maintain consistent text representation.

### 2. Feature Engineering

Combined the following features into a single `Tags` column:

- Genres
- Keywords
- Top 3 Cast Members
- Director
- Movie Overview

### 3. Natural Language Processing

Applied NLP preprocessing techniques:

- Converted text to lowercase.
- Used NLTK's Porter Stemmer to reduce words to their root forms.
- Used Scikit-learn's CountVectorizer with a maximum of 5,000 features and English stop-word removal.

### 4. Similarity Calculation

Used Cosine Similarity to calculate similarity between movie feature vectors.

The similarity matrix is used to identify the five most similar movies for a selected movie.

### 5. Model Saving

Saved the processed movie data and similarity matrix using Pickle:

- `movie_list.pkl`
- `similarity.pkl`

### 6. Streamlit Application

Developed an interactive web application where users can:

- Select a movie from a dropdown menu.
- Click the Recommend Movies button.
- Receive the top 5 similar movie recommendations.

## 📁 Project Structure

```text
Movie-Recommendation-System/
│
├── app.py
├── Movie_Recommendation.ipynb
├── requirements.txt
├── .gitignore
│
├── movie_list.pkl
├── similarity.pkl
│
├── tmdb_5000_movies.csv
└── tmdb_5000_credits.csv
```

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Rohitbhardwaj-DS/Movie-Recommendation-System.git
```

### 2. Navigate to the project directory

```bash
cd Movie-Recommendation-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Streamlit application

```bash
streamlit run app.py
```

The application will open locally in your browser.

## 📊 Key Concepts Demonstrated

- Data Cleaning and Preprocessing
- Feature Engineering
- Natural Language Processing
- Text Vectorization
- Porter Stemming
- CountVectorizer
- Cosine Similarity
- Content-Based Recommendation Systems
- Streamlit Application Development

## 🔮 Future Improvements

- Display movie posters.
- Integrate the TMDB API.
- Improve the user interface.
- Deploy the application using Streamlit Community Cloud.

## 👨‍💻 Author

**Rohit Bhardwaj**

GitHub: [Rohitbhardwaj-DS](https://github.com/Rohitbhardwaj-DS)
