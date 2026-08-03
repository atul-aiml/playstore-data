# 📱 EDA & Feature Engineering — Google Play Store Dataset

Exploratory Data Analysis and Feature Engineering on the Google Play Store apps dataset (10,841 apps, 13 features).

## 📌 Problem Statement

Today, 1.85 million different apps are available for users to download across app stores, with 2.56 million available through the Google Play Store alone. These apps play a huge role in how we live our lives today. The objective of this project is to explore the dataset and answer questions like:

- What is the most popular app category?
- Which category has the largest number of installs?
- What are the top installed apps within each popular category?
- How many apps have a perfect 5.0 rating?

## 📂 Dataset

- **Source:** [Google Play Store Apps dataset](https://raw.githubusercontent.com/atul-aiml/playstore-data/main/googleplaystore.csv)
- **Size:** 10,841 rows × 13 columns
- **Features:** App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver

## 🛠️ Steps Followed

1. **Data Cleaning**
   - Converted `Reviews` to numeric
   - Standardized `Size` (handled `M`/`k` suffixes and "Varies with device")
   - Cleaned `Installs` and `Price` (stripped `+`, `,`, `$`)
   - Parsed `Last Updated` into Day/Month/Year
   - Removed duplicate app records
   - Handled missing values

2. **Exploratory Data Analysis (EDA)**
   - Univariate analysis of numeric and categorical features
   - Distribution & skewness checks
   - Category-wise popularity analysis
   - Install trends across categories

3. **Feature Engineering**
   - Extracted date components from `Last Updated`
   - Converted size/install units for consistent numeric analysis

## 🔍 Key Insights

- **FAMILY** (18%) and **GAME** (11%) are the most common app categories on the Play Store; **Beauty** has the fewest (<1%).
- **GAME** apps dominate installs — nearly **35 Billion** installs, more than any other category.
- Most popular apps per category: **Subway Surfers** (Games), **Hangouts** (Communication), **Google Drive** (Productivity), **Instagram** (Social).
- **271 apps** on the Play Store hold a perfect **5.0 rating** — top-rated app: *CT Brain Interpretation* (Family category).
- `Rating` and `Last Updated Year` are left-skewed; `Reviews`, `Size`, `Installs`, and `Price` are right-skewed.

## 📁 Repository Structure

```
├── EDA_Google_Playstore.ipynb   # Main analysis notebook
├── googleplaystore.csv          # Raw dataset
├── google_cleaned.csv           # Cleaned dataset (output of data cleaning step)
├── requirements.txt             # Python dependencies
└── README.md
```

## ⚙️ Setup & Usage

```bash
git clone https://github.com/atul-aiml/playstore-data.git
cd playstore-data
pip install -r requirements.txt
jupyter notebook EDA_Google_Playstore.ipynb
```

## 🧰 Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

## 📈 Sample Visualizations

The notebook includes:
- Category distribution (pie & bar charts)
- Most popular categories by install count
- Top 5 installed apps per category
- Content rating & app type breakdowns

---

⭐ If you find this project useful, feel free to star the repo!
