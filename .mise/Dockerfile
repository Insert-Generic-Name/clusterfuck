FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

ARG CI_WORKSPACE
ARG MISE_VERSION=v2026.12.10

# mise must be installed inside $PATH
RUN apk add --no-cache curl git && \
    curl -fsSL https://mise.run | \
    MISE_INSTALL_PATH="/usr/local/bin/mise" \
    MISE_VERSION=${MISE_VERSION} sh

WORKDIR /etc/mise

COPY --chown=1000:1000 config.ci.toml mise.ci.lock .

RUN addgroup -S -g 1000 mise && \
    adduser -S -D -u 1000 -G mise mise

USER mise

# Mise must ignore every config file in the source code when running CI jobs
ENV MISE_IGNORED_CONFIG_PATHS=/woodpecker/src \
    MISE_ENV="ci"

# Prevents git refusing to operate due to dubious ownership
RUN git config --global --add safe.directory ${CI_WORKSPACE} && \
    mise trust && mise install --locked --verbose
