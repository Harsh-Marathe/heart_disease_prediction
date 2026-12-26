# Heart Disease Prediction App

A simple [Streamlit](https://streamlit.io/) web app that estimates the risk of heart disease based on a few clinical inputs. It uses a pre-trained scikit-learn pipeline (a `StandardScaler` + `KNeighborsClassifier`) to make a prediction.

> **Disclaimer:** This project is for educational/demo purposes only. It is **not** a medical diagnostic tool and must not be used for clinical decision-making. Always consult a qualified healthcare professional.

## Features

- Interactive form for entering patient/clinical details
- Predicts **High Risk** or **Low Risk** of heart disease
- Lightweight, single-page Streamlit app

## Model & Inputs

The model was trained on 15 features (one-hot encoded categoricals) in this order:

`Age`, `RestingBP`, `Cholesterol`, `FastingBS`, `MaxHR`, `Oldpeak`, `Sex_M`, `ChestPainType_ATA`, `ChestPainType_NAP`, `ChestPainType_TA`, `RestingECG_Normal`, `RestingECG_ST`, `ExerciseAngina_Y`, `ST_Slope_Flat`, `ST_Slope_Up`

**User-provided inputs:**

| Input | Description |
|---|---|
| Age | Age in years |
| Sex | `M` / `F` |
| Chest Pain Type | `ATA`, `NAP`, `TA`, `ASY` |
| Resting BP | Resting blood pressure (mm Hg) |
| Cholesterol | Serum cholesterol (mg/dL) |
| Fasting BS | Fasting blood sugar > 120 mg/dL (`1` = true, `0` = false) |
| Resting ECG | `Normal`, `ST`, `LVH` |
| Max HR | Maximum heart rate achieved |
| Exercise Angina | Exercise-induced angina (`Y` / `N`) |
| Oldpeak | ST depression induced by exercise |
| ST Slope | Slope of the peak exercise ST segment (`Up`, `Flat`, `Down`) |

## Project Structure

```text
.
├── app.py                  # Streamlit application
├── knn_heart_model.pkl     # Trained KNeighborsClassifier
├── heart_scaler.pkl        # Fitted StandardScaler
├── heart_columns.pkl       # Expected feature column order
├── requirements.txt        # Python dependencies
└── .gitignore
```

## Run Locally

**Prerequisites:** Python 3.11+ and `pip`.

1. Clone the repository and enter the folder:
   ```bash
   git clone https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
   cd <YOUR_REPO>
   ```

2. (Recommended) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS/Linux
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Start the app:
   ```bash
   streamlit run app.py
   ```

Then open the URL shown in the terminal (usually `http://localhost:8501`).

## Deploy (Streamlit Community Cloud)

1. Push this repository to GitHub.
2. Sign in at [share.streamlit.io](https://share.streamlit.io) with GitHub.
3. Click **New app**, select the repo, branch (`main`), and main file (`app.py`).
4. In **Advanced settings**, pick a supported Python version (e.g. 3.12). Community Cloud does not read `runtime.txt` or `.python-version`.
5. Click **Deploy**. Dependencies are installed from `requirements.txt`.

## Notes

- The `.pkl` artifacts were saved with scikit-learn 1.6.1 and load cleanly on current scikit-learn releases. `scikit-learn` is intentionally unpinned so Community Cloud can install a wheel matching its Python version instead of compiling an old release from source.
- The model expects the exact feature columns listed above; keep `heart_columns.pkl`, `heart_scaler.pkl`, and `knn_heart_model.pkl` alongside `app.py`.

## License

Add a license of your choice (e.g. MIT) if you plan to share this project publicly.
