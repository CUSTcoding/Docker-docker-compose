# II. node
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# Build TypeScript se existir
RUN if [ -f tsconfig.json ]; then npm run build; fi

EXPOSE 3000
CMD ["npm", "start"]
