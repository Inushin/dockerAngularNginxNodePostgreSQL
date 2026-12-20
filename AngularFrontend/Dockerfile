# Stage 1: Build frontend
FROM node:26-alpine AS build-stage
WORKDIR /app
COPY ./package*.json /app/
RUN npm ci
COPY ./ /app/

RUN npm run build -- --output-hashing=all

# Stage 2: Serve it using Nginx
FROM nginx:stable-alpine
COPY --from=build-stage /app/dist/angular-frontend/browser/ /usr/share/nginx/html
COPY ./nginx.conf /etc/nginx/conf.d/default.conf
    