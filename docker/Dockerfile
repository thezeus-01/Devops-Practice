# ---- Build stage ----
FROM node:18-alpine AS builder

WORKDIR /app

COPY app/package*.json ./
RUN npm install --only=production

COPY app/ .

# ---- Runtime stage ----
FROM node:18-alpine

WORKDIR /app

COPY --from=builder /app .

EXPOSE 3000

CMD ["npm", "start"]
