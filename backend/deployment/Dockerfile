FROM node:20-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY tsconfig.json ./
COPY src ./src
RUN npm run build && npm prune --omit=dev && npm cache clean --force

ENV NODE_ENV=production
USER node
EXPOSE 4001

CMD ["node", "build/index.js"]
