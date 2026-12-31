
# =========================
# BASE
# =========================
FROM node:22.18.0-alpine AS base

WORKDIR /app

# Instalar pnpm directamente
# Ajustar a la versión compatible con el proyecto
RUN npm install -g pnpm@10.15.1

COPY package.json pnpm-lock.yaml ./

# =========================
# DEVELOPMENT
# =========================
FROM base AS development

RUN pnpm install --frozen-lockfile

COPY . .

EXPOSE 5173

CMD ["pnpm", "run", "dev", "--", "--host", "0.0.0.0"]


# =========================
# BUILDER
# =========================
FROM base AS builder

ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL

RUN pnpm install --frozen-lockfile

COPY . .

RUN pnpm run build


# =========================
# PRODUCTION
# =========================
FROM nginx:alpine AS production

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
