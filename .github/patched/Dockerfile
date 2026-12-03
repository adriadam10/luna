# Image for the local-patches branch: the official jumpserver/web image with
# /opt/luna replaced by this branch's build. The build commands are the ones
# of the repository's own Dockerfile; lina and the rest stay as released. nginx
# only gains a Cache-Control header for /luna/ (see below).

ARG JMS_VERSION

FROM node:24-bookworm-slim AS build
WORKDIR /data
ENV ELECTRON_SKIP_BINARY_DOWNLOAD=1 \
    PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 \
    HUSKY=0
RUN npm install --global pnpm@11.28.5
COPY . .
RUN pnpm --filter jumpserver-web... install --frozen-lockfile --config.node-linker=isolated \
    && pnpm --config.node-linker=isolated --filter jumpserver-web web:generate

FROM jumpserver/web:${JMS_VERSION}-ce
RUN rm -rf /opt/luna
COPY --from=build /data/.output/public /opt/luna
# The release serves /luna/ without Cache-Control, so browsers may reuse a
# heuristically cached index.html and its chunks after an upgrade and keep
# running the previous luna against the new components (e.g. a removed chen
# endpoint answering 404). no-cache makes them revalidate every time; unchanged
# files still come back as 304.
RUN grep -q 'location /luna/ {' /etc/nginx/includes/common.conf \
    && sed -i 's#location /luna/ {#location /luna/ {\n        add_header Cache-Control "no-cache" always;#' \
       /etc/nginx/includes/common.conf \
    && grep -q 'Cache-Control "no-cache"' /etc/nginx/includes/common.conf
