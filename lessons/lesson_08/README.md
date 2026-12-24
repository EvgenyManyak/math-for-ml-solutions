```markdown
# Урок 08 · Ключевые распределения и ЦПТ на симуляциях

![topic](https://img.shields.io/badge/topic-Distributions%20%2F%20CLT-blue)
![status](https://img.shields.io/badge/homework-8%2F8-success)
![stack](https://img.shields.io/badge/stack-NumPy%20%7C%20Matplotlib-orange)
![format](https://img.shields.io/badge/format-8%20notebooks-lightgrey)

> Распределение — это генеративный процесс. Его форму проверяют симуляцией (ЦПТ, Q-Q), параметры — оценкой (MoM/MLE), устойчивость — хвостами (Normal vs Cauchy). Байес замыкает цикл: prior · likelihood = posterior.

## Идея урока

```mermaid
flowchart LR
  D["PMF и PDF: 5 распределений"] --> SIM["симуляция: сумма Бернулли даёт Биномиальное"]
  SIM --> CLT["ЦПТ: среднее стремится к нормали, разброс убывает с ростом n"]
  CLT --> DIAG["Q-Q plot: диагностика формы распределения"]
  DIAG --> EST["оценка параметров: MoM совпадает с MLE для нормали"]
  EST --> MULTI["2D нормальное: ковариация, Cholesky, эллипсы"]
  MULTI --> TAILS["тяжёлые хвосты: Normal против Cauchy"]
  TAILS --> BAYES["байес: prior · likelihood = posterior"]
```

Читать урок в порядке: `theory/0N_….md` (вывод) → `solutions/0N_….ipynb` (код и проверки) → таблица ниже (что должно сойтись).

## Карта урока

| №|Модель|Что выведено|Якорь-самопроверка|Теория|
| ---| --- | --- | --- | --- |
| [1](solutions/01_key_distributions.ipynb)|Bernoulli, Binomial, Normal, Poisson, Exponential|PMF/PDF формулы; влияние параметров на форму|Σ P(X=k)=1; f(0)=1/(σ√2π)≈0.399; λ=10 → пик на k=10|[01](theory/01_key_distributions.md)|
| [2](solutions/02_bernoulli_to_binomial.ipynb)|S = Σᵢ Xᵢ, Xᵢ~Bern(p)|S ~ Bin(n,p); E=np, Var=np(1−p)|n=50,p=0.3: пик на 15; гистограмма ≡ PMF при density=True|[02](theory/02_bernoulli_to_binomial.md)|
| [3](solutions/03_clt_uniform.ipynb)|X̄ₙ = (1/n)Σ U(0,1)|X̄ₙ → N(0.5, 1/(12n)) при n→∞|n=1 прямоугольник h=1; n=2 треугольник; σ=√(1/(12n)) сужается|[03](theory/03_clt_uniform.md)|
| [4](solutions/04_qq_plot.ipynb)|Sorted data vs Φ⁻¹(i/(n+1))|Q-Q: линейность ⇒ Normal; выпуклость ⇒ правый хвост|Normal→прямая y=x; Exp(1)→дуга concave-down|[04](theory/04_qq_plot.md)|
| [5](solutions/05_parameter_estimation.ipynb)|X ~ N(μ,σ²), n=1000|MoM ≡ MLE для нормали: μ̂=X̄, σ̂²=(1/n)Σ(Xᵢ−X̄)²|σ̂_MLE < σ̂_unbiased (делёние на n vs n−1); оба ≈ 2.0|[05](theory/05_parameter_estimation.md)|
| [6](solutions/06_2d_normal.ipynb)|X ~ N(0,Σ), Σ=[[1,0.9],[0.9,1]]|Cholesky X=LZ; эллипсы под 45°; оси √(1±ρ)|emp corr ≈ 0.90; контуры D=1σ,2σ,3σ совпадают с точными эллипсами|[06](theory/06_2d_normal.md)|
| [7](solutions/07_heavy_tails.ipynb)|Normal(0,1) vs Cauchy(0,1), N=10⁶|P(\|X\|>5): экспоненциальный vs степенной хвост|freq_norm ≈ 0; freq_cauchy ≈ 0.127; Cauchy mean/std нестабильны|[07](theory/07_heavy_tails.md)|
| [8](solutions/08_beta_prior.ipynb)|Beta(α,β) prior + Binom(n,k)|Posterior = Beta(α+k, β+n−k); сопряжённость|Beta(2,2)+4/5 → Beta(6,3); mean=6/9≈0.667; пик < 0.8|[08](theory/08_beta_prior.md)|

## Воспроизводимость

- Восемь ноутбуков в `solutions/`, по одному на задание; импорты — в первой ячейке каждого.
- Seed: `42` (все генерации заданий 2–7; задания 1 и 8 детерминированы).
- Ключевые режимы: N_trials=10000/n=50/p=0.3 (2); N_sim=100000/n∈{1,2,5,10,30} (3); N=1000 (4); n=1000/μ=3/σ=2 (5); N=5000/ρ=0.9 (6); N=10⁶/threshold=5 (7); n=5/k=4/Beta(2,2) (8).
- Установка зависимостей: `pip install -r requirements.txt`
- Прогон всех ноутбуков (Git Bash):
  `jupyter nbconvert --to notebook --execute --inplace solutions/*.ipynb`
- PowerShell:
  `Get-ChildItem solutions\*.ipynb | ForEach-Object { jupyter nbconvert --to notebook --execute --inplace $_.FullName }`

<details>
<summary><b>Инструментарий проверок (что именно подтверждает корректность)</b></summary>

- аналитическая сумма PMF = 1 и численный интеграл PDF ≈ 1 по сетке (1);
- наложение теоретической PMF Bin(n,p) на нормированную гистограмму density=True (2);
- сужение σ_teор = √(1/(12n)) с ростом n; наложение N(0.5, σ_teор) на каждую панель (3);
- линейность Q-Q для нормали; выпуклость дуги для экспоненты; опорная линия y = mean + std·x (4);
- тождество MoM ≡ MLE для нормали; неравенство σ̂_MLE < σ̂_unbiased (5);
- эмпирическая корреляция corr(X₁,X₂) ≈ ρ; реконструкция Σ = LL^T; совпадение контуров с точными эллипсами по собственным осям (6);
- частота |X|>5: Normal ≈ 0 на 10⁶, Cauchy ≈ 0.127; демонстрация нестабильности выборочного среднего и дисперсии Коши (7);
- параметры posterior = (α+k, β+n−k) = (6,3); mean = 6/9; визуальное смещение пика вправо от 0.5, но левее 0.8 (8);
- фиксированный seed=42 во всех стохастических заданиях;
- защита от log(0) и 0⁰ через np.clip на краях сетки (1, 4, 6, 8).

</details>

<details>
<summary><b>Галерея результатов</b></summary>

| Задание|График|
| --- | --- |
| 1|![distributions](assets/task1_distributions.png)|
| 2|![bernoulli_binomial](assets/task2_bernoulli_binomial.png)|
| 3|![clt_uniform](assets/task3_clt_uniform.png)|
| 4|![qq_plots](assets/task4_qq_plots.png)|
| 6|![2d_normal](assets/task6_2d_normal.png)|
| 8|![beta_prior](assets/task8_beta_prior.png)|

Задания 5 и 7: результат — консольный вывод числовых таблиц (savefig не использовался).

</details>

<details>
<summary><b>Грабли → уроки (найденные и исправленные ошибки)</b></summary>

| Задание|Что было|Урок|
| --- | --- | --- |
| 1|Пуассон: `lam**2` вместо `lam**k` в числителе PMF; биномиальное: `ax.bar` с прозрачностью → наложение цветов|формулу PMF проверяй суммой = 1; дискретные распределения — только stem или bar без перекрытия|
| 6|Box-Muller: обе компоненты Z₁ и Z₂ вычислены через `cos(2πu₂)` → Z₁ ≡ Z₂, вырожденная корреляция 1.0|генератор верифицируй через независимость: corr(Z₁,Z₂) ≈ 0 до линейного преобразования|

Мета-урок: каждая формула должна иметь численного свидетеля (сумма, интеграл, корреляция), а каждый генератор случайных величин — пройти тест на независимость компонент до использования в модели.

</details>

## Куда дальше

1. MLE и MAP как основа функций потерь: MSE = гауссово правдоподобие, cross-entropy = бернуллиево, L2/L1 = гауссов/лапласов приор (Урок 09).
2. Многомерная нормаль в регрессии: вывод Ridge и Lasso из ковариационной структуры Σ и prior на веса.
3. Эмпирический Bayes: подбор параметров prior (τ, b, ν) по данным через maximization of marginal likelihood.
4. Непараметрическая оценка плотности: KDE как обобщение гистограммы без предположения о семействе.
5. Последовательное байесовское обновление: posterior сегодня = prior завтра (Beta-Bernoulli online learning).

## Источники (APA)

Bishop, C. M. (2006). *Pattern recognition and machine learning*. Springer.

Murphy, K. P. (2012). *Machine learning: A probabilistic perspective*. MIT Press.

Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013). *Bayesian data analysis* (3rd ed.). CRC Press.

Hastie, T., Tibshirani, R., & Friedman, J. (2009). *The elements of statistical learning* (2nd ed.). Springer.

Все выводы и код в ноутбуках — собственные; заимствованные формулировки снабжены ссылками.

## Структура урока

```text
lesson_08/
├── README.md              # этот файл
├── solutions/             # 01_key_distributions.ipynb … 08_beta_prior.ipynb
├── theory/                # 01_key_distributions.md … 08_beta_prior.md
└── assets/                # графики из savefig()
```
