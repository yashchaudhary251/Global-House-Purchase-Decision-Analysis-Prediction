# Global-House-Purchase-Decision-Analysis-Prediction

📌 Project Overview

This project analyzes a global dataset of 200,000 property purchase records across 20+ countries.
It explores the factors that influence whether buyers decide to purchase (1) or reject (0) a property.

We performed Exploratory Data Analysis (EDA) and built a Decision Tree Classifier to predict the purchase decision.

📂 Dataset Details

Rows: 200,000

Columns: 25

Coverage: 20+ countries and major cities

Target Variable: decision → 1 = Buy, 0 = Not Buy

🔑 Key Features

Property Details: size, price, rooms, bathrooms, garden, garage, etc.

Financial Info: salary, loan amount, EMI ratio, expenses, down payment.

Safety/Legal: crime cases reported, legal cases on property.

Subjective Ratings: satisfaction score, neighbourhood rating, connectivity.

📊 Exploratory Data Analysis (EDA)
🎯 Target Distribution

Buy: ~23% (≈46,000)

Not Buy: ~77% (≈154,000)

The dataset is imbalanced (more non-buyers).

💰 Financial Insights

Buyers earn higher average salary (~$51k) vs non-buyers (~$45k).

Buyers have much lower EMI-to-income ratios (~13%) vs non-buyers (~21%).

🏡 Property Insights

Buyers prefer slightly smaller, more affordable homes (~3027 sqft) compared to non-buyers (~3246 sqft).

Furnishing status has minimal impact.

Apartments & farmhouses have the highest purchase rates; independent houses & townhouses the lowest.

🌍 Country Insights

Highest purchase rates: Germany, Australia, China, Canada, UK (~25–26%).

Lower purchase rates: India, Singapore (~21%).

⚖️ Safety & Legal

No buyer purchased a property with legal disputes.

Buyers prefer safer areas with fewer crime cases.

😊 Subjective Ratings

Satisfaction score is the single strongest driver:

Buyers: avg ~8.5/10

Non-buyers: avg ~4.6/10

Neighbourhood & connectivity ratings show little difference.

🤖 Machine Learning Model
Model: Decision Tree Classifier

Train/Test split: 80/20

Max depth: 8

Result:

Accuracy: 100%

Precision/Recall/F1: 1.0 for both classes

Confusion Matrix: No misclassifications

Feature Importance

satisfaction_score → 45%

legal_cases_on_property → 25%

crime_cases_reported → 15.6%

emi_to_income_ratio → 14.8%

All other features → negligible

📌 Interpretation:
Buying decisions are fully determined by satisfaction, legal disputes, safety, and EMI affordability.
Other factors like property size, salary, furnishing, or location do not matter once these are known.

📈 Key Takeaways

Emotional + Financial + Safety = purchase decision.

Satisfaction score is the most critical emotional factor.

Legal disputes are a complete dealbreaker.

Safer neighborhoods increase purchase likelihood.

Buyers only proceed if EMI remains a manageable portion of income.

🛠️ Tech Stack

Python (Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn)

Jupyter Notebook
