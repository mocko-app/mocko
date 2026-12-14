FROM node:24.24.0-alpine AS builder

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install --no-audit --no-fund
COPY . .
RUN npm run build


FROM node:24.24.0-alpine

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install --omit=dev --no-audit --no-fund && \
    adduser -D -u 10001 mocko && \
    mkdir -p /var/mocks && \
    chown -R mocko:mocko /app /var/mocks

COPY --from=builder /app/dist ./dist
COPY default.env .

USER mocko
EXPOSE 8080
VOLUME ["/var/mocks"]
CMD ["node", "--expose-gc", "dist/main"]
