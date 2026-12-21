FROM node:24
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci --omit=dev || npm install --omit=dev
COPY . .
ENV DEBUG=express-app:*
CMD ["npm", "start"]
