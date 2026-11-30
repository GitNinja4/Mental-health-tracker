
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
| `main.py` | FastAPI application, frontend routes, and `/predict` endpoint |
| `Mental_Health_Model.pkl` | Serialized scikit-learn model pipeline loaded by the API |
| `index.html`, `style.css`, `script.js` | Browser-based frontend |
| `requirements.txt` | Python dependencies |
| `ML_Project.ipynb` | Model exploration, training, and evaluation notebook |
| `Student Social Media And Mental Health Impact.csv` | Local-only dataset used by the notebook; not included in the repository |
| `ML Project.html` | Project workflow/blueprint |

## Requirements

- Python 3 and `pip`
- A modern web browser

The model file is loaded relative to `main.py`, so the API can start from any working directory.

## Run locally on Windows

Open PowerShell in the project directory and create a virtual environment:

```powershell
cd "C:\path\to\Mental-Health-Level"
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If you already created the virtual environment before changing `requirements.txt`, stop the running API with `Ctrl+C`, then run `python -m pip install -r requirements.txt` in the activated environment before starting it again.

Start the API:

```powershell
python -m uvicorn main:app --reload --host 127.0.0.1 --port 2200
```

The app is available at `http://127.0.0.1:2200`; the interactive API documentation is at `http://127.0.0.1:2200/docs`.

### Run the frontend

FastAPI serves the frontend at the same origin as the API. You can also serve the static files separately while developing. Open a second PowerShell window in the project directory and run:

```powershell
python -m http.server 5500 --bind 127.0.0.1
```

Open `http://127.0.0.1:5500/index.html` in your browser. The frontend automatically uses the local API on `localhost` or `127.0.0.1`.

## Deploy to Render

The repository includes a Render Blueprint in `render.yaml` for a single web service that serves both the frontend and API.

1. Push the project to the `main` branch on GitHub.
2. In the [Render Dashboard](https://dashboard.render.com), choose **New → Blueprint** and connect this repository.
3. Confirm the Blueprint settings and deploy the `mental-health-tracker` service.

The Blueprint uses Python 3.12, installs dependencies with `pip install -r requirements.txt`, and starts the app with Uvicorn on Render's assigned port. After deployment:

- Open the service URL for the frontend.
- Open `/docs` for the API documentation.
- Render checks `/health` to verify the service is ready.

The saved model is included in the repository. The CSV dataset is not needed to run predictions. Free Render web services can spin down when idle, so the first request after inactivity may take longer.

## API

### `GET /`

Serves the frontend application.

### `GET /health`

Returns `{"status": "ok"}` for service health checks.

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

- The API loads `Mental_Health_Model.pkl` when `main.py` starts. Keep the model file beside `main.py`.
- The model is a serialized scikit-learn artifact. `requirements.txt` pins scikit-learn to version `1.9.0`, matching the version recorded in the model. Keep this version aligned if the model is retrained.
- Cross-origin requests are allowed only from the local development frontend. The Render deployment serves the frontend and API from the same origin.
- The country grouping used by the API is defined in `main.py`. Keep it consistent with the categories used when training the saved model.

## Training notebook

`ML_Project.ipynb` contains the data analysis and model-training workflow. The notebook expects `Student Social Media And Mental Health Impact.csv` in the project directory; that dataset is not included in this repository. The API uses the existing serialized model file and does not need the CSV or notebook to make predictions. Saved notebook outputs are cleared in the repository copy.
