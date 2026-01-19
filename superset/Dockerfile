FROM apache/superset:latest

USER root

# (opsional tapi bagus) dependensi build untuk psycopg2
RUN apt-get update && \
    apt-get install -y --no-install-recommends build-essential libpq-dev && \
    rm -rf /var/lib/apt/lists/*

USER superset

# install psycopg2-binary ke virtualenv bawaan superset
RUN . /app/.venv/bin/activate && \
    pip install --no-cache-dir psycopg2-binary sqlalchemy-datatables
    # tambah lib lain kalau memang butuh

# (opsional) env lain
ENV SUPERSET_ENV=production \
    SUPERSET_LOAD_EXAMPLES=no
