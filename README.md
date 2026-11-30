
A student wellness project that estimates a mental health score from self-reported demographic, social media, study, sleep, activity, and stress information. It includes a FastAPI prediction service and a browser-based form.

> **Important:** This project is for educational and informational use only. Its output is a model estimate, not a clinical assessment, diagnosis, or substitute for professional care.

## Features

- Predicts a continuous mental health score using a saved scikit-learn pipeline.
- Validates prediction inputs with Pydantic.
- Provides a responsive HTML/CSS/JavaScript form with a light/dark theme, wellness tips, and prediction results.
- Includes the model-training notebook. The source dataset is kept local and excluded from the GitHub repository.

## Project files

| File | Description |
| --- | --- |
| `backend/main.py` | FastAPI application, health check, and `/predict` endpoint |
| `backend/Mental_Health_Model.pkl` | Serialized scikit-learn model pipeline loaded by the API |
| `backend/requirements.txt` | Python dependencies |
| `frontend/` | Static HTML, CSS, and JavaScript frontend |
| `render.yaml` | Render Blueprint for the API and frontend services |
| `ML_Project.ipynb` | Model exploration, training, and evaluation notebook |
| `Student Social Media And Mental Health Impact.csv` | Local-only dataset used by the notebook; not included in the repository |
| `ML Project.html` | Project workflow/blueprint |

## Requirements

- Python 3 and `pip`
- A modern web browser

The API loads the model from the backend directory relative to `main.py`, so it works whether started from the repository root or the backend folder.

## Run locally on Windows

Open PowerShell in the project directory and create a virtual environment:

```powershell
cd "C:\path\to\Mental-Health-Level"
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r backend\requirements.txt
```

If you already created the virtual environment before changing the dependencies, stop the running API with `Ctrl+C`, then run `python -m pip install -r backend\requirements.txt` in the activated environment before starting it again.

Start the API:

```powershell
python -m uvicorn backend.main:app --reload --host 127.0.0.1 --port 2200
```

The API is available at `http://127.0.0.1:2200`. Interactive API documentation is at `http://127.0.0.1:2200/docs`.

### Run the frontend

The frontend is in its own directory. Open a second PowerShell window and run:

```powershell
cd "C:\path\to\Mental-Health-Level\frontend"
python -m http.server 5500 --bind 127.0.0.1
```

Open `http://127.0.0.1:5500/index.html` in your browser. The frontend uses the local API on `localhost` and the configured Render API on other hosts.

## Deploy to Render

The root-level `render.yaml` defines two services so the static site publishes only frontend assets:

- `mental-health-level-api`: a Python web service built from `backend/`.
- `mental-health-level-frontend`: a static site published from `frontend/`.

Push the repository to the `main` branch, then in the [Render Dashboard](https://dashboard.render.com) choose **New → Blueprint**, connect this repository, and apply the Blueprint. The frontend calls `https://mental-health-level-api.onrender.com`; the API allows the configured frontend origin and the local development origins.

After deployment, check the frontend URL, the API's `/health` endpoint, and `/docs`. If Render assigns different `onrender.com` URLs, update `FRONTEND_ORIGIN` in `render.yaml` and the production API URL in `frontend/script.js`, then push the changes.

## API

### `GET /`

Returns a simple welcome response.

### `GET /health`

Returns `{"status": "ok"}` for Render's health check.

### `POST /predict`

Accepts a JSON object with these fields:

| Field | Type / accepted values |
| --- | --- |
| `age` | Integer from 10 to 100 |
| `gender` | `Male` or `Female` |
| `country` | Country name as a string |
| `academic_level` | `Undergraduate`, `Graduate`, or `High School` |
| `most_used_platform` | `Facebook`, `LinkedIn`, `Instagram`, `Snapchat`, `Twitter`, `YouTube`, `TikTok`, `LINE`, `KakaoTalk`, `VKontakte`, `WhatsApp`, or `WeChat` |
| `purpose_of_use` | `Networking`, `Education`, `Entertainment`, or `News` |
| `avg_daily_usage_hours` | Number from 0 to 24 |
| `daily_unlocks` | Non-negative integer |
| `study_hours` | Number from 0 to 24 |
| `physical_activity_hours` | Number from 0 to 24 |
| `sleep_hours_per_night` | Number from 0 to 24 |
| `stress_level` | `Low`, `Medium`, `High`, or `Very High` |

Successful requests return:

```json
{
  "predicted_mental_health_score": 6.42
}
```

The numeric value above is an example; the actual prediction depends on the submitted data and model.

## Model and configuration notes

- The API loads `backend/Mental_Health_Model.pkl` when `backend/main.py` starts. Keep the model beside `main.py`.
- The model is a serialized scikit-learn artifact. `backend/requirements.txt` pins scikit-learn to version `1.9.0`, matching the version recorded in the model. Keep this version aligned if the model is retrained.
- The API allows requests from the local development frontend and the Render frontend origin configured by `FRONTEND_ORIGIN`.
- The country grouping used by the API is defined in `main.py`. Keep it consistent with the categories used when training the saved model.

## Training notebook

`ML_Project.ipynb` contains the data analysis and model-training workflow. The notebook expects `Student Social Media And Mental Health Impact.csv` in the project directory; that dataset is not included in this repository. The API uses the existing serialized model file and does not need the CSV or notebook to make predictions. Saved notebook outputs are cleared in the repository copy.
