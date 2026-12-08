# syntax=docker/dockerfile:1
# WebRank Explorer — Web Crawler & PageRank antarwebsite (Streamlit)
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    MPLBACKEND=Agg

WORKDIR /app

# Pasang dependensi lebih dulu agar layer ini ter-cache saat kode berubah
COPY requirements.txt .
RUN pip install -r requirements.txt

# Salin kode aplikasi
COPY . .

# Jalankan sebagai user non-root
RUN useradd --create-home --uid 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8501

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
    CMD python -c "import os, urllib.request as u; b=os.environ.get('STREAMLIT_SERVER_BASE_URL_PATH','').strip('/'); p=f'/{b}' if b else ''; u.urlopen(f'http://localhost:8501{p}/_stcore/health', timeout=3)"

CMD ["streamlit", "run", "app.py", \
     "--server.address=0.0.0.0", \
     "--server.port=8501", \
     "--server.headless=true", \
     "--browser.gatherUsageStats=false"]
