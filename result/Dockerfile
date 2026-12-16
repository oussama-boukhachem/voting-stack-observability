# Production image for the Node.js results app
FROM node:18-slim

WORKDIR /usr/local/app
COPY package*.json ./
RUN npm ci && npm cache clean --force
COPY . .

# Run as the unprivileged node user
USER node

ENV PORT=80
EXPOSE 80
CMD ["node", "server.js"]
