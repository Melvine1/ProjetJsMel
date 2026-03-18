FROM node:latest
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
EXPOSE 8081
CMD ["npx", "json-server", "--host", "0.0.0.0", "--port", "8081", "--no-cors", "db.json"]