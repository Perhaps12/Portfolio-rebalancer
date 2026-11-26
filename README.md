**Demo Video:** https://youtu.be/2qpBjZ-F7Nc?si=64ml-Fgc6n3h3FvC

# Stock Portfolio Rebalancer

A lightweight portfolio tool for reviewing allocations, testing target rebalances, and asking portfolio-related questions through a specialist agent workflow.

## Overview

Once a portfolio is loaded, the app shows two main pages:

- Rebalancing calculator: review current asset allocation and generate target-based trade suggestions.
- Portfolio advice: ask natural-language questions and receive a response assembled from multiple specialist agents.

The tool supports both manual entry and CSV upload. Portfolio data is stored by user ID in SQLite.

## Live demo

The app is currently deployed here:

[https://portfolio-rebalancer-c4vte4rvowmzlxxqmdhpvc.streamlit.app/](https://portfolio-rebalancer-c4vte4rvowmzlxxqmdhpvc.streamlit.app/)

> Note: the public Streamlit deployment may pause after a period of inactivity. If that happens, the app may take a short time to wake back up when it receives a new request. This appears to be a hosting behavior of Streamlit Cloud rather than an app-level issue, and a manual wake-up may be required from the hosting account once the deployment has been paused.

## Features

- Manual stock entry or CSV upload
- Asset-class allocation analysis
- Rebalancing suggestions across multiple strategies
- Natural-language portfolio Q&A routed through specialist agents
- Persistent storage by user ID

CSV files should include these headers:
- symbol
- quantity
- avg_cost
- sector
- asset_class

## How to use

Open the deployed Streamlit URL, enter a user ID, and begin adding or uploading portfolio data.

Once a portfolio exists, the app will show the main pages for allocation analysis and portfolio advice.

The database file at the project root, portfolio.db, already includes sample data for testing. Delete it to reset the database.

Sample CSV files are available under the sample_data/sample_data folder.

## Notes

- User ID 0 is intended for temporary testing and doesn't save any values beyond the current user session
- Other user IDs persist data across sessions.
- The advisor page uses a specialist-agent setup, with the supervisor routing questions to the most relevant agent.

## Local development setup (fallback)

If you want to run the project locally instead of using the deployed app, use the setup below. This is mainly a fallback or troubleshooting section for older or local-only runs.

AI advice uses Google Gemini through its OpenAI-compatible API. You need a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey). The Gemini free tier is sufficient for normal testing, subject to Google’s current usage limits.

### Initial setup

From the project root, create and activate a virtual environment if needed, then install the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create a `.env` file in the project root and add your Gemini API key. The repository already includes an empty `.env` template, and it is ignored by Git:

```dotenv
GEMINI_API_KEY=your-gemini-api-key
```

The app loads this file automatically when it starts. Do not commit the `.env` file or share its contents.

### Local startup

The current app is configured to use the hosted backend by default. If you want to run a fully local instance, you would need to change the backend base URL in [frontend/services/api.py](frontend/services/api.py) before starting a local FastAPI service and Streamlit app manually.

These local startup commands are included here as a fallback when you intentionally want to test a local setup:

```powershell
# Terminal 1
.\.venv\Scripts\python.exe -m uvicorn backend.backend:app --reload

# Terminal 2
.\.venv\Scripts\python.exe -m streamlit run frontend\frontend.py
```

You can also use the repo helper script:

```powershell
.\run.bat
```

This is not the default path for the current codebase, but it may help with older local setups.
