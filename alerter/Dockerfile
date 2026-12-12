FROM ghcr.io/astral-sh/uv:0.13.14-python3.15-trixie-slim@sha256:682cab3e3566d89f7b5cd2a68866091549f7c314207a44f478b565f9871cfa5b

WORKDIR /app

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

COPY alerter.py .

RUN mkdir -p /data

EXPOSE 8083

CMD ["uv", "run", "--no-dev", "python", "-u", "alerter.py"]
