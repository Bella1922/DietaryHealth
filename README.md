# DietaryHealth
**AI & Data Science Final Project** — CS250

A personalized dietary recommendation web app powered by K-Means clustering on USDA nutritional data. Users complete a short health questionnaire (age, weight, height, activity level, goal) and receive food recommendations tailored to their daily calorie target and BMI.

---

## Jupyter Notebook

The analysis notebook walks through the full data science pipeline: data cleaning, EDA, clustering, and model evaluation.

**View the notebook (no install needed):**
[![nbviewer](https://raw.githubusercontent.com/jupyter/design/master/logos/Badges/nbviewer_badge.svg)](https://nbviewer.org/github/Bella1922/DietaryHealth/blob/main/final_project.ipynb)

---

## Dataset

**File:** `Food_from_Walmart_with_healthy_474.csv` — included in this repository (474 grocery products)

The dataset is already in the repo — no separate download needed. It contains 474 Walmart grocery items with nutritional attributes including calories, protein, fat, carbohydrates, fiber, sugar, and sodium, with a `Healthy` label derived from WHO nutritional guidelines.

**How the dataset was created:**
1. Referenced the [USDA FoodData Central](https://fdc.nal.usda.gov/) to establish nutritional structure and the [World Health Organization (WHO)](https://www.who.int/news-room/fact-sheets/detail/healthy-diet) for food reference standards used to determine the `Healthy` label.
2. Started with ChatGPT to generate an initial list of 100 Walmart grocery items, then expanded it using Claude to reach 474 items — carefully checking for duplicates throughout.
3. After reviewing the category distribution, identified an underrepresentation of meat products. Prompted Claude to generate an additional set of meat items to balance categories across the full dataset.

---

## Live Web App

**[Launch DietaryHealth →](https://Bella1922.github.io/DietaryHealth/)**

The web app requires a running Flask backend (see setup below) and is not fully functional as a static demo, the GitHub Pages link shows the landing page and UI only.

---

## Technologies Used

| Layer | Technology |
|-------|-----------|
| Data analysis | Python, Pandas, scikit-learn, Matplotlib, Seaborn |
| Web frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask, SQLite |
| Notebook | Jupyter Notebook |

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/Bella1922/DietaryHealth.git
cd DietaryHealth
```

### 2. Install required Python packages
```bash
pip install flask flask-cors pandas scikit-learn matplotlib seaborn jupyter
```

### 3. Confirm the dataset is present
`Food_from_Walmart_with_healthy_474.csv` is included in the repo so no download needed.

### 4. Run the Jupyter Notebook
```bash
jupyter notebook final_project.ipynb
```
- Run all cells in order (Kernel → Restart & Run All)
- Outputs are pre-saved and visible without re-running

### 5. Run the Flask web app
```bash
python app.py
```
Then open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

> **Note:** The notebook uses a fixed sample profile for demonstration purposes. The live web app collects real user data through the registration questionnaire.

---

## Individual Contributions

**Isabella La Face**
- Data cleaning and preprocessing (handling missing values, normalizing nutritional columns)
- Exploratory data analysis and visualizations
- K-Means clustering implementation and hyperparameter tuning
- Notebook write-up and Markdown documentation
- Frontend development (dashboard, recommendations UI)

**Rachel Thomas**
- Data gathering and dataset curation
- Data enriching and filtering (nutritional attributes, healthy labels)
- Data exploration and visualizations (bar charts and pie charts)
- Backend development (recommendation algorithm)

---

## AI-Use Disclosure

This project used AI tools (Claude by Anthropic and ChatGPT by OpenAI) to assist with:
- Dataset creation: generating an initial list of 100 Walmart grocery items (ChatGPT), then expanding and balancing the dataset to 474 items with duplicate checking (Claude)
- Debugging HTML/Python for the web app
- Suggesting code structure for the Flask backend

All AI-generated output was reviewed, tested, and understood by both team members before inclusion. The data analysis, modeling decisions, and conclusions are our own work.

---

## References

- USDA FoodData Central: https://fdc.nal.usda.gov/
- scikit-learn K-Means documentation: https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html
- Mifflin-St Jeor equation (BMR): Mifflin MD, et al. (1990). *A new predictive equation for resting energy expenditure in healthy individuals.* The American Journal of Clinical Nutrition.
- Silhouette score method: Rousseeuw, P.J. (1987). *Silhouettes: a graphical aid to the interpretation and validation of cluster analysis.*