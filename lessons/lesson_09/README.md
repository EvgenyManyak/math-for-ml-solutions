# Урок 09 · MLE и MAP: откуда берутся MSE и cross-entropy

![topic](https://img.shields.io/badge/topic-MLE%20%2F%20MAP-blue)
![status](https://img.shields.io/badge/homework-8%2F8-success)
![stack](https://img.shields.io/badge/stack-NumPy%20%7C%20SciPy%20%7C%20scikit--learn-orange)
![format](https://img.shields.io/badge/format-8%20notebooks-lightgrey)

> Одна идея в восьми проекциях: **функция потерь и регуляризатор — это логарифмы
> правдоподобия и приора**, а не инженерные эвристики.
> MSE = гауссово правдоподобие, cross-entropy = бернуллиево, L2/L1 = гауссов/лапласов приор.

## Идея урока

```mermaid
flowchart LR
  D["данные"] --> L["правдоподобие L(θ)"]
  L --> LL["log ℓ(θ)"]
  LL --> MLE["argmax = MLE"]
  P["приор π(θ)"] --> POST["постериор ∝ L·π"]
  L --> POST
  POST --> MAP["argmax = MAP"]
  LL --> LOSS["−ℓ = loss"]
  P --> REG["−log π = регуляризатор"]
```

Читать урок в порядке: `theory/0N_….md` (вывод) → `solutions/0N_….ipynb` (код и проверки) → таблица ниже (что должно сойтись).

## Карта урока

| № | Модель | Что выведено | Якорь-самопроверка | Теория |
|---|--------|--------------|--------------------|--------|
| [1](solutions/01_bernoulli_mle.ipynb) | Bernoulli(p) | MLE = доля успехов | p̂ = k/n; ℓ вогнута; `[1,0,1,1,0] → 0.6` | [01](theory/01_bernoulli_mle.md) |
| [2](solutions/02_poisson_mle.ipynb) | Poisson(λ) | MLE = среднее | λ̂ = x̄; в правдоподобии `e^{−nλ}`, не `e^{−λ}`; `[3,5,4,8] → 5` | [02](theory/02_poisson_mle.md) |
| [3](solutions/03_mse_equals_mle.ipynb) | y = Xw + N(0,σ²) | MSE ≡ MLE | ℓ = const − (n/2σ²)·MSE; `lr_B = 2σ²·lr_A/n` | [03](theory/03_mse_equals_mle.md) |
| [4](solutions/04_cross_entropy.ipynb) | Bernoulli(σ(wᵀx)) | cross-entropy ≡ −ℓ/n | ∇L = (1/n)Xᵀ(σ−y); `L(0) = ln 2` | [04](theory/04_cross_entropy.md) |
| [5](solutions/05_ridge_map.ipynb) | + prior N(0,τ²I) | Ridge = MAP | α = σ²/τ²; bias не штрафуется: `D[0,0]=0` | [05](theory/05_ridge_map.md) |
| [6](solutions/06_lasso_map.ipynb) | + prior Laplace(0,b) | Lasso = MAP | soft-threshold; CV-α ≠ support-α | [06](theory/06_lasso_map.md) |
| [7](solutions/07_priors.ipynb) | формы приоров | prior → штраф | log π: −w²/2, −\|w\|, −log(1+w²/ν); хвосты t > L > N | [07](theory/07_priors.md) |
| [8](solutions/08_bayes_vs_mle.ipynb) | + prior Beta(2,2) | MAP стягивает p̂ | MAP = 5/7 vs MLE 0.8; границы 1/7 и 6/7 | [08](theory/08_bayes_vs_mle.md) |

## Воспроизводимость

- Восемь ноутбуков в `solutions/`, по одному на задание; импорты — в первой ячейке каждого.
- Seeds: `42` (основные генерации), `43` (кросс-проверка Кнута), `seed+1` (фолды CV).
- Ключевые режимы: n=100 (1), n=1000 (2), n=300 (3), Iris 0-vs-1 n=100 (4),
  n=200/d=8/ρ=0.9 (5), n=150/d=60/k=6 (6), n=5/k=4 (8).
- Установка зависимостей: `pip install -r requirements.txt`
- Прогон всех ноутбуков (Git Bash):
  `jupyter nbconvert --to notebook --execute --inplace solutions/*.ipynb`
- PowerShell:
  `Get-ChildItem solutions\*.ipynb | ForEach-Object { jupyter nbconvert --to notebook --execute --inplace $_.FullName }`

<details>
<summary><b>Инструментарий проверок (что именно подтверждает корректность)</b></summary>

- аналитическая оценка vs численный argmax (1, 2, 8);
- аффинное тождество ℓ ↔ MSE и поточечное наложение кривых (3);
- finite-difference градиента, отн. ошибка ~1e-6 (4);
- независимые алгоритмы: CD vs ISTA vs sklearn; замкнутая форма vs GD (5, 6);
- ортогональность остатков и нормы градиентов как тест сходимости (3);
- нормировка плотностей интегралом ≈ 1 и высоты в нуле (7);
- граничные случаи k=0/n, n=0, λ→0, p→0/1 (1, 2, 8);
- Monte-Carlo против теоретических SE/MSE; фиксированные seed и фолды (2, 5, 6, 8);
- стандартизация только по train, без утечки в test (5, 6).
</details>

<details>
<summary><b>Галерея результатов</b></summary>

| Задание | График |
|---|---|
| 1 | ![bernoulli](assets/01_bernoulli_mle.png) |
| 2 | ![poisson](assets/02_poisson_mle.png) |
| 3 | ![mse=mle](assets/03_mse_equals_mle.png) |
| 4 | ![cross-entropy](assets/04_cross_entropy.png) |
| 5 | ![ridge=map](assets/05_ridge_map.png) |
| 6 | ![lasso=map](assets/06_lasso_map.png) |
| 6 | ![traj](assets/06_lasso_traj.png) |
| 7 | ![priors](assets/07_priors.png) |
| 7 | ![priors-log](assets/07_priors_log.png) |
| 8 | ![bayes](assets/08_bayes_vs_mle.png) |
</details>

<details>
<summary><b>Грабли → уроки (найденные и исправленные ошибки)</b></summary>

| Задание | Что было | Урок |
|---|---|---|
| 2 | кросс-проверка Кнута сгенерирована, но не использована | проверка, не производящая числа, — не проверка |
| 3 | перевёрнутая подсказка lr_B; верная формула выведена самостоятельно | подсказку проверяй выводом, не копируй |
| 4 | функции игнорировали аргумент (глобальная w); граница в чужих осях | проверка должна тестировать то, что заявляет |
| 5 | слишком лёгкий режим (cond≈36); спектр с bias-столбцом | эффект демонстрируй в режиме, где он существует |
| 6 | CV-α оставляет 25 ложных признаков | «лучший для прогноза» ≠ «лучший для отбора» |
| 8 | print вне цикла; ненормированный приор; проценты вручную | выводимые числа печатай из кода, не вписывай руками |

Мета-урок: каждое заявленное утверждение должно иметь численного свидетеля,
а каждый свидетель — быть прослеживаемым до кода.
</details>

## Куда дальше

1. Полный Bayes: постериорные предиктивы и credible intervals вместо точечных MAP.
2. Последовательное обновление: постериор сегодня = приор завтра (Beta-Bernoulli онлайн).
3. Многоклассовый GLM: softmax + categorical cross-entropy.
4. Ньютон/IRLS для логистической регрессии; байесовская регрессия с предиктивной дисперсией.
5. Nested CV для выбора α; эмпирический Bayes (оценка τ, b по данным).

## Источники (APA)

- Bishop, C. M. (2006). *Pattern recognition and machine learning*. Springer.
- Murphy, K. P. (2012). *Machine learning: A probabilistic perspective*. MIT Press.
- Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013). *Bayesian data analysis* (3rd ed.). CRC Press.
- Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The elements of statistical learning* (2nd ed.). Springer.

Все выводы и код в ноутбуках — собственные; заимствованные формулировки снабжены ссылками.

## Структура урока

```text
lesson_09/
├── README.md              # этот файл
├── solutions/             # 01_bernoulli_mle.ipynb … 08_bayes_vs_mle.ipynb
├── theory/                # 01_bernoulli_mle.md … 08_bayes_vs_mle.md
└── assets/                # графики из ноутбуков
└── requirements.txt       # numpy, scipy, scikit-learn, matplotlib
```