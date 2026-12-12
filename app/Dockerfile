# Свежий поддерживаемый базовый образ (занятие 1, шаг 4): python:3.8 снят
# с поддержки и даёт CRITICAL-находки в Trivy.
FROM python:3.12-slim

# task03: подтягиваем исправления ОС-пакетов, которые вышли после сборки
# базового образа, и обновляем pip/setuptools (у них бывают HIGH-находки).
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir --upgrade pip setuptools wheel

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8000
CMD ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]
