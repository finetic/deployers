# syntax=docker/dockerfile:1

# Shared PHP runtime; also used to validate Composer platform requirements.
ARG PHP_RUNTIME_IMAGE=docker.finetic.dev/finetic/runtime/frankenphp:frankenphp-php8.5

ARG NODE_IMAGE=node:26
ARG FRONTEND_SOURCE=frontend_standard
ARG APP_SOURCE=app_code
ARG ENTRYPOINT_SOURCE=project_entrypoint

FROM ${PHP_RUNTIME_IMAGE} AS base
WORKDIR /app

RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"
RUN --mount=type=bind,source=docker,target=/tmp/statamic-config \
    install-statamic-php-config /tmp/statamic-config/php.ini

# Only system installation needs root. Application builds and runtime use UID 33.
RUN mkdir -p /data/caddy /config/caddy \
    && chown www-data:www-data /app /data/caddy /config/caddy
USER www-data

# Install dependencies only when their manifests or local addons change.
FROM base AS composer
ARG COMPOSER_GIT=0
USER root
RUN if [ "$COMPOSER_GIT" = 1 ]; then \
        apt-get update && apt-get install -y --no-install-recommends git \
        && rm -rf /var/lib/apt/lists/*; \
    fi
USER www-data
COPY --chown=www-data:www-data composer.json composer.lock ./
COPY --chown=www-data:www-data addons/ ./addons/
RUN --mount=type=bind,from=composer:2,source=/usr/bin/composer,target=/usr/local/bin/composer \
    --mount=type=secret,id=composer_auth,target=/app/auth.json,uid=33,gid=33,required=true \
    --mount=type=cache,id=composer-www-data,sharing=locked,target=/tmp/composer-cache,uid=33,gid=33 \
    COMPOSER_CACHE_DIR=/tmp/composer-cache composer install \
        --no-dev \
        --prefer-dist \
        --no-interaction \
        --no-progress \
        --no-scripts \
        --no-autoloader

FROM ${NODE_IMAGE} AS node_dependencies
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --prefer-offline --no-audit --no-fund

FROM node_dependencies AS frontend_standard
COPY . .

FROM node_dependencies AS frontend_lvo
COPY vite.config.* postcss.config.* ./
COPY resources/ ./resources/
COPY public/ ./public/

FROM ${FRONTEND_SOURCE} AS node_builder
ARG THEME
RUN npm run build

FROM composer AS app_code
COPY --chown=www-data:www-data . .

FROM app_code AS app_standard

FROM composer AS app_waimo
COPY --parents --chown=www-data:www-data \
    app/ bootstrap/ config/ database/ lang/ public/ resources/ routes/ artisan please ./
RUN mkdir -p public/images public/files

FROM ${APP_SOURCE} AS app_builder
RUN mkdir -p \
        storage/framework/cache/data \
        storage/framework/sessions \
        storage/framework/testing \
        storage/framework/views \
        storage/app/public \
        storage/app/private \
        storage/debugbar \
        storage/logs \
        storage/statamic \
        bootstrap/cache
RUN --mount=type=bind,from=composer:2,source=/usr/bin/composer,target=/usr/local/bin/composer \
    composer dump-autoload --no-dev --optimize --no-scripts --no-interaction \
    && composer check-platform-reqs --no-dev \
    && php artisan package:discover --ansi \
    && php artisan statamic:install --ansi \
    && rm -f bootstrap/cache/config.php public/hot

FROM base AS project_entrypoint
COPY --chmod=755 docker/prod/docker-php-entrypoint /usr/local/bin/docker-php-entrypoint

FROM project_entrypoint AS project_entrypoint_no_healthcheck
HEALTHCHECK NONE

# Composer and Node stay in the build stages.
FROM ${ENTRYPOINT_SOURCE} AS prod
COPY docker/Caddyfile /etc/frankenphp/Caddyfile
COPY --from=app_builder --chown=www-data:www-data /app/ /app/
COPY --from=node_builder --chown=www-data:www-data /app/public/build/ /app/public/build/
