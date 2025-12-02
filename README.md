# Obesity Disease Risk Prediction — Flask Application

A machine learning web application to predict obesity risk based on personal and lifestyle factors using LightGBM and Flask.

## Project Structure

```
prediction_model/
├── app.py                           # Flask application (MAIN FILE)
├── templates/
│   └── index.html                   # Web interface
├── train.csv                        # Training data
├── test.csv                         # Test data
├── trained_model                    # Saved ML model (joblib)
├── label_encoder                    # Saved label encoder (joblib)
├── requirements.txt                 # Python dependencies
├── retrain_and_save_model.py       # Model retraining script
└── Obesity disease risk prediction using machine Learning..ipynb  # Jupyter notebook
```

## Quick Start (One Command)

```powershell
cd "C:\Users\ga\OneDrive\Desktop\3\prediction_model"; python -m pip install -r requirements.txt; python app.py
```

**Access the app at:** http://localhost:5000

## Installation & Running (Step by Step)

**Install dependencies:**
```powershell
cd "C:\Users\ga\OneDrive\Desktop\3\prediction_model"
python -m pip install -r requirements.txt
```

**Start the application:**
```powershell
cd "C:\Users\ga\OneDrive\Desktop\3\prediction_model"
python app.py
```

## Model Information

- **Algorithm:** LightGBM Classifier
- **Training Accuracy:** 95.57%
- **Features:** 16 (8 numerical + 8 categorical)
- **Classes:** 7 obesity levels
  - Insufficient_Weight
  - Normal_Weight
  - Overweight_Level_I
  - Overweight_Level_II
  - Obesity_Type_I
  - Obesity_Type_II
  - Obesity_Type_III

## Input Features

### Personal Information
- **Gender:** Male / Female
- **Age:** Years (5-120)
- **Height:** Meters (0.5-2.5)
- **Weight:** kg (10-500)

### Family & Health History
- **Family history with overweight:** Yes / No
- **Smoke:** Yes / No

### Lifestyle Habits
- **High caloric food consumption (FAVC):** Yes / No
- **Vegetable consumption (FCVC):** 0-3
- **Number of main meals (NCP):** 1-5
- **Food consumption between meals (CAEC):** No / Sometimes / Frequently / Always

### Beverages & Activity
- **Water consumption (CH2O):** 0-10 liters
- **Physical activity frequency (FAF):** 0-10 days/week
- **Caloric intake monitoring (SCC):** Yes / No
- **Screen time (TUE):** 0-24 hours/day
- **Alcohol consumption (CALC):** No / Sometimes / Frequently / Always
- **Primary transportation (MTRANS):** Various options

## Retraining the Model

To retrain the model with your training data:

```powershell
cd "C:\Users\ga\OneDrive\Desktop\3\prediction_model"
python retrain_and_save_model.py
```

## API Endpoints (Flask)

- **GET** `/` — Main page
- **GET** `/health` — Health check
- **POST** `/api/predict` — Make predictions

### Example Request

```bash
curl -X POST http://localhost:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{
    "Gender": "Male",
    "Age": 25,
    "Height": 1.75,
    "Weight": 70,
    "family_history_with_overweight": "no",
    "FAVC": "no",
    "FCVC": 2,
    "NCP": 3,
    "CAEC": "Sometimes",
    "SMOKE": "no",
    "CH2O": 2,
    "SCC": "no",
    "FAF": 1,
    "TUE": 2,
    "CALC": "no",
    "MTRANS": "Public_Transportation"
  }'
```

## Notes

- The model requires preprocessing (StandardScaler for numerical, OneHotEncoder for categorical)
- Automatic preprocessing is included in the Flask app
- Model files (`trained_model`, `label_encoder`) must be in the project root
- Ensure all dependencies are installed before running

## Troubleshooting

**Model not found error:**
- Ensure `trained_model` and `label_encoder` files are in the project directory
- Run `python retrain_and_save_model.py` to regenerate them

**Import errors:**
- Reinstall requirements: `python -m pip install -r requirements.txt --force-reinstall`

**Port already in use:**
- Modify `port=5001` in `app.py` line: `app.run(debug=True, host='0.0.0.0', port=5000)`
