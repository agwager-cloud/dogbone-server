# Game server for the home server (replaces Render). This repo is the server on its own.
FROM node:22-alpine AS build
# One of the packages is fetched with git, which the slim image doesn't include.
RUN apk add --no-cache git
WORKDIR /app
COPY package.json ./
RUN npm install --no-audit --no-fund
COPY tsconfig.json ./
COPY src src
RUN npm run build && npm prune --omit=dev

FROM node:22-alpine
ENV NODE_ENV=production PORT=3000
WORKDIR /app
COPY package.json ./
COPY --from=build /app/node_modules node_modules
COPY --from=build /app/dist dist
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
