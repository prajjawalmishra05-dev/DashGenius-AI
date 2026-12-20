# DashGenius AI 2.0

AI-assisted data analytics built with Python, Streamlit, Pandas, Plotly and the OpenAI API.

## Features
- CSV and Excel uploads
- Dataset overview, data types, missing values, duplicates and numeric statistics
- Automatic chart recommendations and interactive Plotly dashboards
- Sidebar filters and natural-language chart suggestions
- Dataset-aware AI Copilot and AI-generated business insights
- Previewable cleaning: duplicate removal, text trimming, median/mode imputation
- CSV, JSON, Power BI JSON and PDF exports

## Run locally (Windows PowerShell)
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
Copy-Item .streamlit\secrets.toml.example .streamlit\secrets.toml
```
Open `.streamlit/secrets.toml`, replace the placeholder with your OpenAI API key, then run:
```powershell
python -m streamlit run app.py
```

If you do not configure an API key, upload, profiling, charts, cleaning and exports still work; AI features remain disabled.

## Deploy on Streamlit Community Cloud
1. Upload the project files to your GitHub repository (exclude `.streamlit/secrets.toml`, `.env`, `.venv` and `__pycache__`).
2. In Streamlit Community Cloud, create an app from that repository.
3. Set branch to `main` and main file path to `app.py`.
4. In app Settings → Secrets, add:
   ```toml
   OPENAI_API_KEY = "your_real_api_key"
   ```
5. Deploy. Streamlit installs dependencies from `requirements.txt`.

## Data privacy
AI actions send a compact profile of the uploaded dataset, full-data numeric summaries and top category counts, plus up to 25 sample rows, to OpenAI. Do not upload confidential or personal data unless you have authorization. AI responses are generated from the supplied profile and sample and may not answer questions requiring unseen row-level detail. Verify important findings against the underlying data.

## Notes
- The original uploaded dataframe is not modified by cleaning. Cleaning creates a separate session copy that can be restored.
- `gpt-6-luna` is the default API model in `ai_features.py`; change `DEFAULT_MODEL` there if your API project uses another available model.
