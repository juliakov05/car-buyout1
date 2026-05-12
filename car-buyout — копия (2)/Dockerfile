FROM node:18-alpine

WORKDIR /app

# Копируем package.json и package-lock.json
COPY package*.json ./

RUN npm ci --only=production

# Копируем исходники
COPY . .

# Открываем порт
EXPOSE 3000

CMD ["node", "server.js"]