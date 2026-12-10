# Описание датасета House Prices (Ames Housing)

- **Источник:** https://www.kaggle.com/c/house-prices-advanced-regression-techniques
- **Обучающая выборка (`train.csv`):** 1460 строк, 81 столбец
- **Тестовая выборка (`test.csv`):** 1459 строк, 80 столбцов
- **Целевая переменная:** `SalePrice` (среднее $180,921, медиана $163,000, асимметрия +1.88)
- **Особенности:** смысловые пропуски (MNAR -> `None`/0), 2 выброса (`GrLivArea > 4000` при цене < $300k), логарифмирование `np.log1p(SalePrice)`
