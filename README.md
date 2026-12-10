# Hi, I'm Shrujana Dudala 

**Entry-level Python / Backend / AI-ML developer** · B.Tech CSE (AI & ML), SVIT Hyderabad (2026)
I build Python services and ML pipelines with an emphasis on correctness: validated inputs, leakage-free evaluation, and explicit documentation of limitations.

📍 Hyderabad, India · Open to remote, hybrid, and flexible-hours roles
🎯 Looking for: Python Developer · Backend Engineer · AI/ML Engineer · Data/ML Engineer · GenAI Engineer

## What I've built

| Project | What it does | Engineering decisions worth a look |
|---|---|---|
| [**Startup Idea Advisor**](https://github.com/DudalaShrujana/startup-idea-advisor) · [Live demo](https://startup-idea-advisor.streamlit.app/) | Multi-turn Gemini app for startup ideation, risk analysis, and roadmaps | Regex masking of emails and phone numbers **before** prompts are sent · prompt templates · on-demand AI fact-check and personal-data scan · conversation export · optional Firestore storage |
| [**Tomato Plant Disease Detection**](https://github.com/DudalaShrujana/tomato-disease-detection)  · [Live demo] . | Classifies tomato leaf images into 11 classes (10 diseases + healthy) with top-3 probabilities and a confidence threshold | Found and fixed a **silent class-count mismatch** between the trained model and label list · runtime output-shape validation · cached model loading · Docker support |
| [**Dynamic Pricing Optimization**](https://github.com/DudalaShrujana/Dynamic_Pricing_Optimization) | Price/demand modeling, price optimization, forecasting, and product clustering on 50,000 retail records | Chronological train/test split · train-only preprocessing · **target-leakage removal** · permutation importance · SARIMAX forecasts · KMeans clustering |
| [**Student CRUD API**](https://github.com/DudalaShrujana/student-crud-api) | REST API for student records (FastAPI, Pydantic, SQLite) | Pydantic validation (`EmailStr`, `Field`) · 409 on duplicate email · 404 on missing record · interactive `/docs` · limitations documented (no auth, no pagination, no automated tests yet) |

**Post-leakage benchmark (Dynamic Pricing, unit price):** Random Forest R² = 0.9992, RMSE = 1.70 · XGBoost R² = 0.9989, RMSE = 1.97 · Demand RF R² = 0.9962

## Tech stack

| Area | Tools |
|---|---|
| Languages | Python, SQL |
| Backend | FastAPI, Pydantic, SQLite, REST design |
| ML / Data | scikit-learn, XGBoost, TensorFlow/Keras, statsmodels, pandas, NumPy |
| GenAI | Gemini API, prompt templates, PII masking |
| Apps & Tooling | Streamlit, Docker, Git, Git LFS |

## How I work
- I treat evaluation as an engineering problem: split by time, fit preprocessing on training data only, and remove leaky features before reporting metrics.
- I validate at the boundaries: request schemas in APIs, output-shape checks on models.
- I write down what my projects *don't* do yet.

## Currently working on
- Adding automated tests (pytest) to my FastAPI project
- Strengthening my backend and GenAI fundamentals

📫 Reach me on [LinkedIn](www.linkedin.com/in/dudala-shrujana) · ✉️ shrujana25@gmail.com
