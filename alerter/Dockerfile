FROM ghcr.io/astral-sh/uv:0.13.13-python3.15-trixie-slim@sha256:5adee0041109ab30b5afbcef1c48d0b6a833365289434e95a404668d4d0a60ff

WORKDIR /app

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

COPY alerter.py .

RUN mkdir -p /data

EXPOSE 8083

CMD ["uv", "run", "--no-dev", "python", "-u", "alerter.py"]
