# COVID-19 Spark Analytics

Итоговый проект по дисциплине «Инфраструктура Big Data»: анализ метаданных рентгеновских снимков из датасета COVID-19 Chest X-Ray на PySpark.

Автор: Еременко Артем Михайлович

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/deepmindme/covid19-spark-analytics/blob/main/analysis.ipynb)

## Файлы

- `analysis.ipynb` — ноутбук с решением (код, результаты, выводы)
- `presentation.pdf` — презентация, 3 слайда
- `figures/` — графики из ноутбука
- `requirements.txt` — зависимости

При запуске ноутбук создаёт папки `data/` (датасет) и `output/` (Parquet), в репозиторий они не входят.

## Что сделано

1. Spark-сессия в режиме `local[*]`, загрузка `metadata.csv` через частичный git-клон датасета (~1 МБ вместо ~650 МБ).
2. Проверка качества: пропуски, аномальные значения, 9 форматов дат, дубликаты (в том числе по хешу содержимого снимка).
3. Предобработка: UDF для группировки диагнозов (25 меток → 8 групп) и для возрастных групп, заполнение пропусков возраста и пола, разбор дат.
4. Пять запросов Spark SQL: статистика по диагнозам, пол × диагноз, топ-3 по возрасту (`DENSE_RANK`), тренды по годам и месяцам, проекции × диагнозы.
5. Фильтрация и запись в Parquet с партиционированием по диагнозу.
6. Графики: круговая диаграмма диагнозов, возрастные группы, тренды по времени, heatmap проекций.

## Запуск

Проще всего открыть ноутбук в Colab по кнопке выше и выполнить Runtime → Run all.

Локально нужны Java 17 или 21 и Python 3.10–3.12:

```bash
git clone https://github.com/deepmindme/covid19-spark-analytics.git
cd covid19-spark-analytics
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab analysis.ipynb
```

Датасет ноутбук скачивает сам в `data/` и переключается на коммит [`7854329`](https://github.com/ieee8023/covid-chestxray-dataset/commit/78543292f8b01d5e0ed1d0e15dce71949f0657bb) от 22.03.2021, на нём получены все результаты.

Если UDF падают с `PYTHON_VERSION_MISMATCH`, значит Spark запускает воркеры другим Python. В ноутбуке для этого задаётся `PYSPARK_PYTHON = sys.executable`, поэтому запускать его надо из того же окружения, где стоит PySpark.

Проверял на Spark 3.5.10, Python 3.11, OpenJDK 21, macOS.

## Результаты

![Диагнозы](figures/01_diagnosis_pie.png)

- 68% пациентов (321 из 472) — COVID-19. Здоровых пациентов почти нет: снимки `No Finding` в основном контрольные у пациентов с другим диагнозом.
- Пациенты с COVID-19 старше: медиана 58 лет против 50, больше всего пациентов 70–79 лет.
- Среди пациентов с COVID-19 мужчин примерно в 2 раза больше, чем женщин.
- 83% датированных снимков — 2020 год. Рост к марту 2020 связан с публикациями случаев, сезонность по этим данным не оценить.
- Боковая проекция чаще встречается при туберкулёзе, КТ и AP-снимки — при COVID-19.

| Возраст | Проекции × диагнозы |
|---|---|
| ![Возраст](figures/02_age_groups.png) | ![Heatmap](figures/04_view_heatmap.png) |

![Тренды](figures/03_time_trends.png)

Главные проблемы данных: у 30% снимков нет даты, у 25% нет возраста, 9% снимков не размечены. Полный список проблем — в разделе 3.4 ноутбука.

## Данные

[ieee8023/covid-chestxray-dataset](https://github.com/ieee8023/covid-chestxray-dataset), статья: Cohen et al., *COVID-19 Image Data Collection*, arXiv:2006.11988, 2020.
