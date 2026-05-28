# Customer Feedback Text Analysis

This repository contains a Jupyter Notebook project for analyzing customer feedback (Amazon product reviews) using Natural Language Processing (NLP) techniques. The notebook walks through loading the dataset, cleaning and preparing text, exploring patterns in reviews, and building insights from customer feedback.

## Repository Contents

- `Customer_Feedback_intelligence_system(F).ipynb` — The main notebook for end-to-end customer feedback analysis.

## Dataset

This project uses the Kaggle dataset:

- **Amazon Product Reviews**: [https://www.kaggle.com/datasets/arhamrumi/amazon-product-reviews](https://www.kaggle.com/datasets/arhamrumi/amazon-product-reviews)

### How to get the dataset
1. Open the dataset link on Kaggle.
2. Download the dataset files.
3. Place the dataset file(s) into a local folder (for example `data/`) and update the notebook’s dataset path accordingly.

> **Note:** Kaggle datasets may require you to be logged in and to accept dataset terms before downloading.

## What the Notebook Covers

The workflow typically includes:

- **Loading Amazon review data**
- **Basic Exploratory Data Analysis (EDA)**
  - Rating distribution
  - Review length patterns
  - Most common terms
- **Text Preprocessing**
  - Lowercasing and punctuation removal
  - Stopword removal
  - Tokenization, stemming, and lemmatization 
- **Feature Extraction**
  - Bag of Words / TF-IDF (common approaches)
- **Sentiment & Feedback Intelligence**
  - Overall sentiment trends
  - Key positive/negative terms
  - Simple classification modeling 

## Requirements

**Recommended environment:**
- Python 3.8+
- Jupyter Notebook / JupyterLab

**Typical libraries used for this analysis:**
- pandas
- numpy
- matplotlib / seaborn
- scikit-learn
- nltk and/or spaCy
- wordcloud (optional)

**Example installation:**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/LakshmiNarasimha28/Customer_Feedback_Text_Analysis.git
   cd Customer_Feedback_Text_Analysis
   ```

2. Download the dataset from Kaggle and place it locally (e.g., in a `data/` directory).

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open and run the notebook:

   - `Customer_Feedback_intelligence_system(F).ipynb`

## Results & Outputs

The notebook is intended to generate insights such as:

- Patterns in customer ratings and review text
- Frequent keywords and themes
- Optional sentiment or classification results

## Acknowledgements

- Dataset credit: Kaggle — Amazon Product Reviews dataset (linked above).
