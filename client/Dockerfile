# syntax=docker/dockerfile:1
# Build context = thư mục gốc repo (vì client/package.json phụ thuộc "file:..").
#   docker build -f client/Dockerfile .

FROM node:26-alpine AS build
WORKDIR /app
COPY package.json ./package.json
COPY client/package.json client/package-lock.json ./client/
WORKDIR /app/client
RUN npm ci --no-audit --no-fund
COPY client/ ./
RUN npm run build

# ─── Dev (docker-compose.yml): Vite dev server, source mount từ máy host.
# Stage prod (nginx) phải luôn nằm CUỐI file — xem server/Dockerfile.
FROM node:26-alpine AS dev
WORKDIR /app
COPY package.json ./package.json
COPY client/package.json client/package-lock.json ./client/
WORKDIR /app/client
RUN npm ci --no-audit --no-fund && npm cache clean --force
EXPOSE 5173
CMD ["node", "node_modules/vite/bin/vite.js", "--host", "0.0.0.0"]

# nginx chạy bằng user thường, nghe cổng 80 (Docker cho phép user thường bind cổng <1024: ip_unprivileged_port_start=0)
FROM ghcr.io/nginx/nginx-unprivileged:1.31.9-alpine AS prod
COPY client/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/client/dist /usr/share/nginx/html
# Sinh danh sách proxy tin cậy từ TRUSTED_PROXIES lúc khởi động (entrypoint của
# image nginx tự chạy mọi /docker-entrypoint.d/*.sh). sed bỏ CR phòng khi file
# bị checkout CRLF trên Windows. Image chạy user 101 → cần root để ghi vào đây.
COPY client/docker/40-trusted-proxies.sh /docker-entrypoint.d/40-trusted-proxies.sh
USER root
RUN apk upgrade --no-cache \
    && test "$(nginx -v 2>&1)" = 'nginx version: nginx/1.31.9' \
    && sed -i 's/\r$//' /docker-entrypoint.d/40-trusted-proxies.sh \
    && chmod 755 /docker-entrypoint.d/40-trusted-proxies.sh
USER 101
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:80/ || exit 1
