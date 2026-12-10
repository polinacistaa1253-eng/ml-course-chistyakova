# 🏠 Module 2 — House Prices: предобработка данных и регрессия

**Автор:** Чистякова П.Е., АСОиУбз-23-1  
**Дата:** 2026-12-11

## 📊 Результаты

| Модель | R² | RMSE (log) | MAE (log) | MAE ($) |
|--------|----|------------|-----------|---------|
| **Lasso** | **0.9080** | **0.1246** | **0.0831** | **$14,141** |
| ElasticNet | 0.9064 | 0.1256 | 0.0835 | — |
| Gradient Boosting (бонус) | 0.9038 | 0.1273 | 0.0866 | — |
| Ridge | 0.8936 | 0.1339 | 0.0884 | $15,302 |

## 🚀 Быстрый старт

```python
import joblib, requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/polinacistaa1253-eng/ml-course-chistyakova/main/module-2-house-prices"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
```

## 📁 Структура
- `notebook.ipynb` — полный отчёт (14 разделов)
- `data/` — датасет (`train.csv`, `test.csv`) и описание (`house_prices_info.md`)
- `models/` — обученные модели `.pkl`, `scaler.pkl`, `feature_cols.json`, `metrics.json`
- `examples/` — графики EDA, рассеяния и остатков
- `requirements.txt` — список зависимостей
