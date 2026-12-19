FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

ARG CI_WORKSPACE

ARG MISE_VERSION=v2026.12.8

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
