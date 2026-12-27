FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --no-audit --no-fund || npm install --no-audit --no-fund
COPY . .
RUN npm run build -- --configuration production

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
RUN mkdir -p /usr/share/nginx/html
COPY --from=build /app/dist /tmp/dist
RUN set -e; \
    if [ -d /tmp/dist/frontend/browser ]; then \
      cp -r /tmp/dist/frontend/browser/* /usr/share/nginx/html/; \
    elif [ -d /tmp/dist/*/browser ]; then \
      cp -r /tmp/dist/*/browser/* /usr/share/nginx/html/; \
    else \
      DIR=$(find /tmp/dist -maxdepth 3 -name "index.html" -exec dirname {} \; | head -n 1); \
      cp -r "$DIR"/* /usr/share/nginx/html/; \
    fi; \
    rm -rf /tmp/dist
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
