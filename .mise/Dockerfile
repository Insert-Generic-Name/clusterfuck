FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

ARG CI_WORKSPACE

ARG MISE_VERSION=v2026.12.9

# mise must be installed inside $PATH
RUN apk add --no-cache curl git && \
    curl -fsSL https://mise.run | \
    MISE_INSTALL_PATH="/usr/local/bin/mise" \
    MISE_VERSION=${MISE_VERSION} sh

WORKDIR /etc/mise

COPY config.ci.toml mise.ci.lock .mise/

# Configures mise to target CI environment
ENV MISE_ENV="ci"

RUN addgroup -S -g 1000 mise && \
    adduser -S -D -u 1000 -G mise mise && \
    chown -R mise:mise .

USER mise

# Prevents git refusing to operate due to dubious ownership
RUN mise trust && mise install --locked --verbose && \
    git config --global --add safe.directory ${CI_WORKSPACE}
