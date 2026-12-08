# CODSOFT_TASK1
# Movie Genre Classification

Machine learning model that predicts a movie's genre from its title and plot summary.
Built as Task 1 of the CodSoft Machine Learning internship.

## Dataset
Genre Classification Dataset IMDb (Kaggle): 54,214 training movies, 54,200 test movies, 27 genres.
Drama and documentary make up about half of the data.

## Approach
1. Combined title and plot into one text field
2. TF-IDF features (unigrams and bigrams, 50,000 features)
3. Trained and compared three classifiers on the provided test set

## Results

| Model | Accuracy |
|---|---|
| Naive Bayes | 57.22% |
| Logistic Regression | 61.19% |

Best model: Logistic Regression.

Accuracy is limited by 27 overlapping genres and heavy class imbalance. Large genres such as drama, documentary, horror and western are predicted well. Small genres such as mystery, history and news are rarely predicted.

## Run it
1. Download the dataset from Kaggle
2. Upload train_data.txt, test_data.txt and test_data_solution.txt to Colab
3. Run all cells

## Tech
Python, pandas, scikit-learn, matplotlib
