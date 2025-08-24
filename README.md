# TED Talks Recommendation System

This project is a content-based recommendation system for TED Talks, implemented in Python using Jupyter Notebook. It leverages natural language processing (NLP) techniques to recommend TED Talks based on user input or the content of other talks.

## Features

- Cleans and preprocesses TED Talk data (removes stopwords, punctuation, etc.)
- Visualizes word frequency using word clouds
- Uses TF-IDF vectorization and cosine similarity to recommend talks
- Supports recommendations based on user-provided topics or sample talk content

## Dataset

- **File:** `tedx_dataset.csv`
- Contains TED Talk metadata such as speaker, title, details, date posted, URL, and number of views.

## Main Notebook

- **File:** `Ted_Talks_recommender.ipynb`
- Loads and preprocesses the dataset
- Performs exploratory data analysis (EDA)
- Implements text cleaning and feature extraction
- Defines functions for similarity calculation and recommendations
- Provides example recommendations for sample topics

## Requirements

- Python 3.x
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- nltk
- wordcloud
- scikit-learn
- scipy

## Getting Started

1. Install the required Python packages:
   ```bash
   pip install pandas numpy matplotlib nltk wordcloud scikit-learn scipy
   ```
2. Download NLTK stopwords:
   ```python
   import nltk
   nltk.download('stopwords')
   ```
3. Open `Ted_Talks_recommender.ipynb` in Jupyter Notebook.
4. Run the cells to explore the data and generate recommendations.

## Usage Example

- To get recommendations, modify the `talk_content` variable in the notebook with your topic of interest and run the recommendation cells.

## License

This project is for educational purposes.
