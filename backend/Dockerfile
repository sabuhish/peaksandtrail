FROM python:3.11-slim

ENV APP_HOME=/usr/src/app \
    PYTHONDONTWRITEBYTECODE=1
WORKDIR $APP_HOME

# postgresql-client: entrypoint.sh waits for the DB with psql.
# gcc/build-essential are only needed to build Python packages and are
# removed again below, so they don't end up in the running container.
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install --no-install-recommends -y \
        gcc \
        build-essential \
        postgresql-client \
        ca-certificates \
    && update-ca-certificates \
    && pip3 install --no-cache-dir poetry

COPY pyproject.toml poetry.lock ./

RUN poetry config virtualenvs.create false && \
    poetry install --no-interaction --no-ansi --without dev --no-cache && \
    pip3 uninstall -y poetry && \
    apt-get purge -y --auto-remove gcc build-essential && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

COPY . .

# Run as an unprivileged user: a bug in the app must not give root in the container.
RUN chmod +x entrypoint.sh && \
    chmod -R a+rX,go-w $APP_HOME && \
    useradd --system --uid 10001 --no-create-home app
USER app

EXPOSE 8080

ENTRYPOINT ["./entrypoint.sh"]
