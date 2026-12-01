# Hit Video Game Sales Classification Using Machine Learning

**Academic project | 2023 | Python · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn**

This project explores historical video-game sales data and classifies whether a game is a **hit**, using a threshold of **Global Sales ≥ 1 million units**. It includes exploratory analysis of games across platforms, genres, publishers and developers, followed by a comparison of Logistic Regression and Random Forest classifiers.

> **Project context:** This is a completed academic project from 2023. The results below are the values saved in the original notebook; they have not been re-run as part of this README update.

## Repository contents

The original project files are currently stored in the `Predicting hit video games with ml/` folder:

- [Jupyter notebook](Predicting%20hit%20video%20games%20with%20ml/project-1_predicting%20videogames%20hits%20with%20ML.ipynb)
- [Project report (DOCX)](Predicting%20hit%20video%20games%20with%20ml/Predicting%20Hit%20Video%20Games%20With%20ML%28report%29.docx)
- [Presentation (PPTX)](Predicting%20hit%20video%20games%20with%20ml/Predicting%20hit%20video%20games%20with%20ML%20by%20Mitul.pptx)

## Dataset

The notebook uses **Video Game Sales with Ratings**, originally published on Kaggle by Rush Kirubi. It contains historical video-game sales and review information, including platform, release year, genre, publisher, regional sales, global sales and critic scores.

- [Original Kaggle dataset page](https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings)

The Kaggle dataset page currently lists its license as **Unknown**. For that reason, this repository README links to the original source rather than granting or implying permission to redistribute the CSV. Please obtain the data from the original source and check its terms before reusing it. The CSV should not be included in this public repository unless redistribution permission is confirmed.

## Methodology

1. Load and inspect the dataset.
2. Explore distributions and relationships across platforms, genres, publishers, developers and critic scores.
3. Select records with complete values for the modelling fields used in the notebook.
4. Define the binary target `Hit`: `1` when `Global_Sales >= 1`, otherwise `0` (the source dataset reports sales in millions of units).
5. Encode categorical variables and split the data into training and test sets.
6. Train and compare Logistic Regression and Random Forest classifiers.

### Features used in the model

The notebook selects `Platform`, `Genre`, `Publisher`, `Year_of_Release` and `Critic_Score` as model inputs. Because critic scores are included, this should be understood as a historical classification exercise using review information—not as a strictly pre-release sales forecast.

## Results recorded in the original notebook

| Model | Recorded test accuracy |
|---|---:|
| Logistic Regression | 86.44% |
| Random Forest Classifier | 85.84% |

These are accuracy values saved in the original notebook. The Logistic Regression run also recorded a convergence warning, so the result should be interpreted as an academic baseline rather than a fully tuned or production-ready model. Accuracy alone does not describe performance on each class; precision, recall and F1-score would be useful additional metrics in a future improvement.

## Running the notebook

1. Download the dataset from the original Kaggle page after reviewing its terms.
2. Open the notebook in Jupyter Notebook, JupyterLab or Google Colab.
3. Update the CSV path in the data-loading cell to the location where you saved the file.
4. Install the libraries used in the notebook if they are not already available: `numpy`, `pandas`, `matplotlib`, `seaborn` and `scikit-learn`.
5. Run the notebook cells in order.

**Reproducibility note:** The original notebook currently contains a Windows-specific absolute file path. It must be changed to a local or relative path before the notebook will run on another machine.

## Notes

- This repository documents an academic project completed in 2023; it is not presented as a currently maintained prediction service.
- The notebook's original introductory cell includes a student roll number. Consider removing that identifier from the notebook before keeping the public copy.
- No license is provided for this project. Unless a license is added, the source code remains under the default copyright rules; public visibility does not automatically grant permission to reuse it.

---

**Author:** Mitul Patel  
**Project year:** 2023
