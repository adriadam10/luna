# Image for the local-patches branch: the official jumpserver/web image with
# /opt/luna replaced by this branch's build. The build commands are the ones
# of the repository's own Dockerfile; nginx, lina and the rest stay as released.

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
