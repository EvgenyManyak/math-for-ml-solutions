# 🧠 Мои решения заданий из курса «Математика для машинного обучения»

Репозиторий для хранения выполненных заданий по курсу. Цель — закрепить математические концепции через код на NumPy.

## 📚 Структура папок с уроками

Каждый урок — отдельная папка 📁 `lessons/lesson_XX`:

- 📄 `README.md` — карточка урока: идея, карта заданий, проверки, результаты.
- 📁 `solutions/` — решения: один ноутбук на задание (`01_name.ipynb` … `08_name.ipynb`).
- 📁 `theory/` — теория и формулы к каждому заданию (`01_name.md` … `08_name.md`).
- 📁 `assets/` — графики, сохранённые из ноутбуков.
- 📄 `requirements.txt` — зависимости этого урока.

Основное описание урока живёт в его `README.md`, подробности — в файлах `theory/`.

## 📚 Структура проекта

```text
├── data/                          # датасеты к урокам
├── lessons/                       # задания по урокам
│   └── lesson_XX/                 # структура одинакова у всех уроков (темы — в таблице ниже)
│       ├── README.md              # карточка урока
│       ├── solutions/             # 01_name.ipynb … 08_name.ipynb
│       ├── theory/                # 01_name.md … 08_name.md
│       └── assets/                # графики из ноутбуков    
├── .gitattributes                 # атрибуты Git: правила концов строк (eol)
├── .gitignore                     # что не коммитим: venv/, __pycache__/, .ipynb_checkpoints/ и пр.
├── README.md                      # этот файл: описание проекта, структура, темы уроков
└── requirements.txt               # зависимости этого урока
```

Зависимости — внутри каждого урока: `pip install -r lessons/lesson_XX/requirements.txt`

## 📚 Темы уроков

| № | Тема | Папка |
|---|------|-------|
| 01 | Векторы и операции | [lesson_01](lessons/lesson_01/) |
| 02 | Матрицы и линейные преобразования | [lesson_02](lessons/lesson_02/) |
| 03 | Собственные числа и SVD | [lesson_03](lessons/lesson_03/) |
| 04 | Производные и градиенты | [lesson_04](lessons/lesson_04/) |
| 05 | Цепное правило и backprop | [lesson_05](lessons/lesson_05/) |
| 06 | Матричное дифференцирование | [lesson_06](lessons/lesson_06/) |
| 07 | Вероятность с нуля | [lesson_07](lessons/lesson_07/) |
| 08 | Ключевые распределения | [lesson_08](lessons/lesson_08/) |
| 09 | MLE и MAP | [lesson_09](lessons/lesson_09/) |
| 10 | Оптимизация | [lesson_10](lessons/lesson_10/) |
| 11 | Теория информации | [lesson_11](lessons/lesson_11/) |
| 12 | Математика трансформеров | [lesson_12](lessons/lesson_12/) |

## 🛠️ Стек

`Jupyter Notebook, Git Bash, PowerShell, GitHub, Python (NumPy, Matplotlib, Scikit-learn, Pandas, PyTorch)`

## 🎯 Дополнительные материалы для закрепления курса

📺 Видеоматериалы:
- `3Blue1Brown` — Essence of Linear Algebra (Сущность линейной алгебры)
- `SelfEdu` — Векторы и преобразования, Теория вероятностей
- `Лекторий ФПМИ` — Вычислительная линейная алгебра

📖 Книги:
- `Mathematics for Machine Learning (Математика в машинном обучении)` — Deisenroth, Faisal, Ong.

🎓 Курсы:
- `Khan Academy` — Статистика и вероятность
