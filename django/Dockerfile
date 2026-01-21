FROM python:3.9-slim

WORKDIR /app

RUN apt-get update && apt-get install -y libpq-dev gcc && rm -rf /var/lib/apt/lists/*

# Копіюємо requirements з папки django/
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Копіюємо весь вміст папки django/ в /app
COPY . .

# Переходимо безпосередньо в папку з manage.py для запуску
WORKDIR /app/my_best_ever_site

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "my_best_ever_site.wsgi:application"]