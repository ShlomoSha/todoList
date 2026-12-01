# syntax=docker/dockerfile:1

# ---------- build ----------
FROM node:22-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY index.html index.css vite.config.ts tsconfig*.json ./
COPY public ./public
COPY src ./src

# Vite inlines env vars at build time
ARG VITE_BASE_SERVER_URL=http://localhost:3542
ENV VITE_BASE_SERVER_URL=$VITE_BASE_SERVER_URL
RUN npm run build

# ---------- serve ----------
FROM nginx:1.27-alpine

# SPA fallback so react-router routes work on refresh
COPY <<'CONF' /etc/nginx/conf.d/default.conf
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
CONF

COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
