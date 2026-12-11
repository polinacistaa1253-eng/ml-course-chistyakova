# 🚢 Module 1 — Titanic: EDA и бинарная классификация

**Автор:** Чистякова П.Е., АСОиУбз-23-1  
**Дата:** 2026-12-15

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|--------|----------|-----------|--------|----------|---------|
| **Logistic Regression** | 0.8045 | 0.7833 | 0.6812 | 0.7287 | **0.8486** |
| Decision Tree | 0.7821 | 0.7419 | 0.6667 | 0.7023 | 0.8132 |
| Random Forest (бонус) | 0.8045 | 0.8148 | 0.6377 | 0.7154 | 0.8474 |

## 🚀 Быстрый старт

```python
import joblib, requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/polinacistaa1253-eng/ml-course-chistyakova/main/module-1-titanic"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/lr_model.pkl").content))
```

## 📁 Структура
- `notebook.ipynb` — полный отчёт (14 разделов)
- `data/` — датасет (`train.csv`, `test.csv`) и описание (`titanic_info.md`)
- `models/` — обученные модели `.pkl`, `feature_cols.json`, `metrics.json`
- `examples/` — графики EDA, ROC-кривые, матрицы ошибок
- `requirements.txt` — список зависимостей
