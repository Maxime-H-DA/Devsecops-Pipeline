FROM dhi.io/python:3.15.3-debian13-dev@sha256:40b5194d765b7b66a1cd67ba4e5cae5809fe93f79a0f20a7af30a0d3e6bf377c AS construction

WORKDIR /app
COPY rpg-api/requirements.txt .
RUN python3 -m venv venv \
    && venv/bin/pip install --no-cache-dir --require-hashes -r requirements.txt \
    && venv/bin/pip uninstall -y pip \
    && rm requirements.txt

COPY rpg-api/app.py rpg-api/gunicorn.conf.py ./
COPY rpg-api/templates/ templates/
COPY rpg-api/static/ static/
COPY rpg-source/monsters.csv .

FROM dhi.io/python:3.15.3-debian13@sha256:a16afd4de484fae29fbe9aa4f36631fcde437375cc893d29d9d6276a011634fe

USER 0:0
RUN ["python3", "-m", "pip", "uninstall", "-y", "pip"]

COPY --from=construction --chown=10001:10001 /app /app

ENV PYTHONUTF8=1
ENV PATH="/app/venv/bin:${PATH}"

WORKDIR /app

ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION

USER 10001:10001

EXPOSE 5000

CMD ["gunicorn", "-c", "gunicorn.conf.py", "app:app"]
