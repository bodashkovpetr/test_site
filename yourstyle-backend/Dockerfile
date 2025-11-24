FROM node:18-alpine

WORKDIR /app

# Копируем package.json и ставим зависимости
COPY package*.json ./
RUN npm install --production

# Копируем остальной код
COPY . .

# Порт, на котором слушает сервер (в server.js, скорее всего 3000)
EXPOSE 3000

# Команда запуска (как в package.json → "start": "node server.js")
CMD ["npm", "start"]