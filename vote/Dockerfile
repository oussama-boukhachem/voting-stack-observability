# Production image for the Flask voting app
FROM python:3.11-slim

WORKDIR /usr/local/app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

# Run as an unprivileged user
RUN useradd --system --uid 10001 appuser
USER appuser

EXPOSE 80
CMD ["gunicorn", "app:app", "-b", "0.0.0.0:80", "--log-file", "-", "--access-logfile", "-", "--workers", "4", "--keep-alive", "0"]
