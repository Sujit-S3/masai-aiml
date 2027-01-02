# MASAI AI/ML — Capstone Projects

This repository contains my capstone project work for the **Certificate Program in Artificial Intelligence and Machine Learning (Telugu)** — Vishlesan I-Hub, IIT Patna, delivered with Masai. I completed all evaluation components; the certificate is awaited. The project showcases my ability to build end-to-end data and AI solutions from scratch.

## Projects

### [zepto-data-ai-platform](https://github.com/Sujit-S3/zepto-data-ai-platform)

I decided to build a full-stack AI/ML platform centered around a Zepto-themed use case. I broke the project down into three connected modules, which allowed me to demonstrate my skills across the entire ML lifecycle:

| Module | Description |
|--------|-------------|
| **data_pipeline** | For this module, I wrote a web scraper using `requests` and `BeautifulSoup`. I focused heavily on data cleaning and normalization before storing the data in a SQLite database. Finally, I crafted several SQL queries and verified them using `pandas` to ensure data integrity. |
| **analytics** | Here, I performed an extensive Exploratory Data Analysis (EDA) on the Titanic dataset. I trained and evaluated three classification models (Logistic Regression, Decision Tree, Random Forest). To tackle class imbalance, I implemented SMOTE. I also spent time tuning hyperparameters to squeeze out the best performance, and finished with a regression analysis. |
| **support_assistant** | I built a RAG-based support chatbot to demonstrate my GenAI skills. I used `sentence-transformers` for creating embeddings, which I then stored in a local `ChromaDB` vector store. For the agent's logic, I designed a state machine using `LangGraph`, and I wrapped the whole thing in a `FastAPI` REST API so it could be queried externally. |

**Technologies I Used:** Python, pandas, scikit-learn, sentence-transformers, ChromaDB, LangGraph, FastAPI, SQLite, BeautifulSoup, Jupyter.

→ See my detailed [project README](https://github.com/Sujit-S3/zepto-data-ai-platform/blob/main/README.md) for full setup instructions and an in-depth breakdown of my design decisions.

## Structure

```
masai-aiml/
├── .github/workflows/ci.yml  # Verifies the pinned capstone checkout
├── .gitignore
├── .gitmodules               # Submodule source for the capstone
├── README.md                 # This file
├── docs/media/               # Walkthrough screenshot
└── zepto-data-ai-platform/   ← My capstone project (included as a submodule)
    ├── data_pipeline/         Module 1 — My pipeline for scraping, cleaning, and querying via SQL
    ├── analytics/             Module 2 — My notebooks for EDA, modeling, and evaluation
    └── support_assistant/     Module 3 — My RAG pipeline (ingest, embed, retrieve, and API)
```

## Setup Instructions

If you'd like to run my code on your machine, here are the steps I use to set it up:

```bash
git clone --recurse-submodules https://github.com/Sujit-S3/masai-aiml.git
cd masai-aiml/zepto-data-ai-platform

# I recommend using a virtual environment to avoid dependency conflicts:
python -m venv .venv
source .venv/bin/activate      # Linux/macOS
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Windows Command Prompt: .venv\Scripts\activate.bat
# Windows Git Bash: source .venv/Scripts/activate

# Install all the packages I used for this project:
python -m pip install -r requirements.txt
```

The wrapper pins a verified commit of the capstone repository. After cloning, run `git submodule update --init --recursive` from the wrapper root if the project directory is empty. This preserves a reproducible checkout; it does not automatically follow upstream changes.

## Verified walkthrough

A fresh recursive clone was checked against the exact Git submodule pin and upstream reachability. This is a coursework wrapper, not a separate deployed application. The linked capstone contains the executable pipeline, analytics and assistant modules.

![Actual recursive-clone submodule verification output](docs/media/submodule-verification.jpg)
