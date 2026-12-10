# 📉 Module 3 — Customer Churn: ансамблевые методы

**Автор:** Чистякова П.Е., АСОиУбз-23-1  
**Дата:** 2026-12-11

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC |
|--------|----------|-----------|--------|----|---------|
| Random Forest | 0.7729 | 0.5584 | 0.6898 | 0.6172 | 0.8392 |
| XGBoost | 0.7679 | 0.5487 | 0.7086 | 0.6184 | 0.8314 |
| LightGBM (Baseline) | 0.7594 | 0.5332 | 0.7513 | 0.6238 | 0.8377 |
| CatBoost | 0.7488 | 0.5187 | 0.7433 | 0.6110 | 0.8409 |
| **LightGBM (Optuna)** | 0.7424 | 0.5093 | **0.8021** | 0.6231 | **0.8461** |
| **Stacking (бонус)** | **0.8006** | **0.6396** | 0.5695 | 0.6025 | **0.8465** |

## 🚀 Быстрый старт

```python
import joblib, requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/polinacistaa1253-eng/ml-course-chistyakova/main/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
```

## 📁 Структура
- `notebook.ipynb` — полный отчёт (14 разделов)
- `data/` — датасет (`telco_churn.csv`) и описание (`churn_info.md`)
- `models/` — обученные ансамбли `.pkl`, `scaler.pkl`, `label_encoders.pkl`, `feature_cols.json`, `metrics.json`
- `examples/` — графики EDA, ROC, Feature Importance и SHAP
- `requirements.txt` — список зависимостей
