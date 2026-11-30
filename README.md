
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
| `main.py` | FastAPI application and `/predict` endpoint |
| `Mental_Health_Model.pkl` | Serialized scikit-learn model pipeline loaded by the API |
| `index.html`, `style.css`, `script.js` | Browser-based frontend |
| `requirements.txt` | Python dependencies |
| `ML_Project.ipynb` | Model exploration, training, and evaluation notebook |
| `Student Social Media And Mental Health Impact.csv` | Local-only dataset used by the notebook; not included in the repository |
| `ML Project.html` | Project workflow/blueprint |

## Requirements

- Python 3 and `pip`
- A modern web browser

The model file is loaded using a path relative to the project directory. Run the backend from that directory.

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

The API is available at `http://127.0.0.1:2200`. Interactive API documentation is at `http://127.0.0.1:2200/docs`.

### Run the frontend

The frontend is static and is served separately from the API. Open a second PowerShell window in the project directory and run:

```powershell
python -m http.server 5500 --bind 127.0.0.1
```

Open `http://127.0.0.1:5500/index.html` in your browser. The frontend automatically uses the local API when opened from `localhost` or `127.0.0.1`; on other hosts, it uses the configured Render API.

## API

### `GET /`

Returns a simple welcome response.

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

- The API loads `Mental_Health_Model.pkl` when `main.py` starts. Keep the model file in the project directory.
- The model is a serialized scikit-learn artifact. `requirements.txt` pins scikit-learn to version `1.9.0`, matching the version recorded in the model. Keep this version aligned if the model is retrained.
- The API currently allows cross-origin requests from any origin for convenience. Restrict this to the frontend's origin before using the service in production.
- The country grouping used by the API is defined in `main.py`. Keep it consistent with the categories used when training the saved model.

## Training notebook

`ML_Project.ipynb` contains the data analysis and model-training workflow. The notebook expects `Student Social Media And Mental Health Impact.csv` in the project directory; that dataset is not included in this repository. The API uses the existing serialized model file and does not need the CSV or notebook to make predictions. Saved notebook outputs are cleared in the repository copy.
