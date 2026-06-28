# 🎬 Movie Recommendation System Using Python

A simple **Movie Recommendation System** built with Python that recommends movies based on user preferences. The project uses the **MovieLens dataset** and applies **collaborative filtering** by finding correlations between movie ratings to generate personalized recommendations.

## Features

* Recommends movies based on a selected movie
* Uses collaborative filtering with Pearson correlation
* Simple text-based user input
* Displays the **Top 4** most similar movie recommendations
* Built using Python and Pandas

## Dataset

This project uses a subset of the **MovieLens Dataset**, which contains movie ratings provided by users. The dataset is used to calculate similarities between movies and generate recommendations.

## Technologies Used

* Python
* Pandas
* NumPy
* Jupyter Notebook

## How It Works

1. Load and preprocess the MovieLens dataset.
2. Create a user–movie ratings matrix.
3. Compute correlations between movies based on user ratings.
4. Accept a movie title as input.
5. Recommend the **Top 4** most similar movies.

## Sample Output

Enter a movie title in the input box, and the system returns the four most relevant movie recommendations based on rating similarity.

## Future Improvements

* Add content-based filtering using genres.
* Combine collaborative and content-based filtering (hybrid model).
* Build a web interface using Flask or Streamlit.
* Improve recommendations with deep learning models.


