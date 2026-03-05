FROM python:3.11-slim

WORKDIR /app

RUN apt-get update && \
    apt-get install -y gcc libpq-dev nginx && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt uwsgi

COPY . .

COPY nginx.conf /etc/nginx/nginx.conf

# чтоб все в логах было сразу
ENV PYTHONUNBUFFERED=1

CMD service nginx start && uwsgi --ini uwsgi.ini