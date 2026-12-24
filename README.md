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
│   ├── lesson_01/                 # Векторы и операции
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_02/                 # Матрицы и линейные преобразования
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_03/                 # Собственные числа и SVD
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_04/                 # Производные и градиенты
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_05/                 # Цепное правило и backprop
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_06/                 # Матричное дифференцирование
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_07/                 # Вероятность с нуля
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_08/                 # Ключевые распределения
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_09/                 # MLE и MAP
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_10/                 # Оптимизация
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   ├── lesson_11/                 # Теория информации
│   │   ├── README.md
│   │   ├── solutions/
│   │   ├── theory/
│   │   ├── assets/
│   │   └── requirements.txt
│   └── lesson_12/                 # Математика трансформеров
│       ├── README.md
│       ├── solutions/
│       ├── theory/
│       ├── assets/
│       └── requirements.txt
└── venv/                          # виртуальное окружение (локально, в .gitignore)
```

Зависимости — внутри каждого урока: `pip install -r lessons/lesson_XX/requirements.txt`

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
