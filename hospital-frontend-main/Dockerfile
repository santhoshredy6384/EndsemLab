# Multi-stage Dockerfile for Vite + React frontend
# Build stage
FROM node:18-alpine AS build
WORKDIR /app

# install dependencies (use package-lock if present)
COPY package.json package-lock.json* ./
RUN npm ci --silent

# copy source and build
COPY . .
RUN npm run build

# Production stage
FROM nginx:stable-alpine
ARG PORT=80
ENV PORT ${PORT}
EXPOSE ${PORT}

# Remove default nginx content and copy built files
RUN rm -rf /usr/share/nginx/html/*
COPY --from=build /app/dist /usr/share/nginx/html

CMD ["nginx", "-g", "daemon off;"]
