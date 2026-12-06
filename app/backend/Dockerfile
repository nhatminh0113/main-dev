# syntax=docker/dockerfile:1

FROM python:3.12.15-slim-trixie AS build

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY requirements.txt /tmp/requirements.txt
RUN pip install --require-virtualenv -r /tmp/requirements.txt



FROM python:3.12.15-slim-trixie AS runtime

ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# Fixable HIGH CVEs in the base image: apt CVE-2026-109518 (3.0.4), zlib1g CVE-2026-85091 (deb13u1),
# libzstd1 CVE-2026-124851 (1.5.7+dfsg-1+deb13u1), openssl CVE-2026-107494 / CVE-2026-124709 (3.5.10-1~deb13u1).
# Remove the upgrade once the base image tag includes them.
RUN apt-get update \
 && apt-get install -y --no-install-recommends --only-upgrade \
    apt libapt-pkg7.0 zlib1g libzstd1 libssl3t64 openssl openssl-provider-legacy \
 && rm -rf /var/lib/apt/lists/*
RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app

WORKDIR /app
COPY --from=build /opt/venv /opt/venv
COPY alembic.ini ./
COPY alembic ./alembic
COPY app ./app
COPY --chmod=0755 docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh

USER 10001:10001
EXPOSE 8000

ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", \
     "--proxy-headers", "--forwarded-allow-ips", "*", "--no-server-header", "--no-access-log"]
