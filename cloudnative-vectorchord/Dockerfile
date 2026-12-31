# PostgreSQL 17 + VectorChord for CloudNativePG (arm64), the upstream image with the available security updates applied.
# Why: the upstream image is rebuilt rarely and carries Debian and Python packages that already have fixes
# (Perl, Python 3.11, libexpat, libc, openssl, PyJWT, certifi, ...). Nothing else is changed: same Postgres, same VectorChord.
# The CI workflow rebuilds this weekly and refuses to publish while Trivy still finds fixable CRITICAL or HIGH issues.
ARG BASE=ghcr.io/tensorchord/cloudnative-vectorchord:17
FROM ${BASE}

LABEL org.opencontainers.image.source="https://github.com/messmedia-portfolio/images"
LABEL org.opencontainers.image.description="tensorchord/cloudnative-vectorchord with security updates applied"

USER root

# Debian: apply the security updates of the release the image is built on
RUN set -eux; \
    export DEBIAN_FRONTEND=noninteractive; \
    apt-get update; \
    apt-get -y -o Dpkg::Options::=--force-confold upgrade; \
    apt-get -y autoremove --purge; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*

# Python packages that came with the CloudNativePG base image (pip, not apt). Skipped when pip is not there;
# the Trivy check in CI shows if anything is left.
RUN set -eux; \
    if python3 -m pip --version >/dev/null 2>&1; then \
      python3 -m pip install --no-cache-dir --upgrade --break-system-packages PyJWT certifi pyasn1 urllib3; \
    fi

# CloudNativePG runs Postgres as user 26 (postgres)
USER 26
