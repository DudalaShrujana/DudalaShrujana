# Shrujana Dudala

Python developer building GenAI applications, machine learning systems and backend APIs.

B.Tech in Computer Science (AI & ML), Swami Vivekananda Institute of Technology, Hyderabad (2026). Based in Hyderabad, India. Open to entry-level roles and remote opportunities in Python, backend and GenAI engineering.

## Projects

| Project | What it does | Engineering notes | Stack |
|---|---|---|---|
| [Startup Idea Advisor](https://github.com/DudalaShrujana/startup-idea-advisor) ([live demo](https://startup-idea-advisor.streamlit.app/)) | Multi-turn Gemini app for startup ideation, risk analysis and roadmaps | Prompt templates, regex masking of emails and phone numbers before prompts are sent, on-demand AI fact-check and personal-data scan, conversation export, optional Firestore storage | Python, Streamlit, Gemini API, Firestore |
| [Tomato Plant Disease Detection](https://github.com/DudalaShrujana/tomato-disease-detection) | Classifies tomato leaf images into 11 classes (10 diseases and healthy), showing top-3 probabilities with a confidence threshold | Found and fixed a silent class-count mismatch between the trained model and the label list, added runtime output-shape validation, cached model loading, Docker | Python, TensorFlow/Keras, Streamlit, Docker, Git LFS |
| [Dynamic Pricing Optimization](https://github.com/DudalaShrujana/Dynamic_Pricing_Optimization) | Price and demand modelling, price optimization, forecasting and product clustering on 50,000 retail records | Chronological train/test split, training-only preprocessing, leakage removal; post-leakage unit-price RF (R² = 0.9992, RMSE = 1.70) and XGBoost (R² = 0.9989, RMSE = 1.97), demand RF (R² = 0.9962), SARIMAX forecasts, KMeans segments, permutation importance | Python, pandas, scikit-learn, XGBoost, statsmodels |
| [Student CRUD API](https://github.com/DudalaShrujana/student-crud-api) | REST API for managing student records | Input validation, duplicate-email protection, error responses for missing records, persistent SQLite storage, interactive API docs | FastAPI, Pydantic, SQLite |

## How I work

- **Validate assumptions in code.** In the tomato classifier, a model and label list that disagreed on the number of classes failed silently. I traced it to the dataset folders and added a runtime shape check.
- **Prevent leakage by design.** In the pricing project I split data by time, fit preprocessing on training data only, excluded target-derived columns from the features and checked post-leakage metrics.
- **Handle user data deliberately.** The Advisor masks emails and phone numbers before sending prompts, and its README states what that masking does not catch.
- **Document limitations.** Each project README says what the project does not do yet.

## Core stack

- **Languages:** Python, SQL
- **Machine learning:** TensorFlow/Keras, scikit-learn, XGBoost, statsmodels, pandas, NumPy
- **GenAI:** Gemini API, prompt design, multi-turn conversation handling
- **Backend:** FastAPI, Pydantic, SQLite
- **Tools:** Streamlit, Docker, Git and Git LFS

## Contact

[LinkedIn](https://www.linkedin.com/in/dudala-shrujana) | shrujana25@gmail.com
