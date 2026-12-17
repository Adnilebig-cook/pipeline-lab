FROM python:3.12-slim

# Обновляем пакеты Debian: закрываем HIGH/CRITICAL-находки Trivy,
# которые уже исправлены в репозиториях безопасности, но ещё не
# попали в базовый образ python:3.12-slim.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8000
CMD ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8000"]
