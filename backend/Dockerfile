
FROM node:20-alpine

WORKDIR /app

# Update Alpine OS packages
RUN apk update && apk upgrade --no-cache

COPY package*.json ./

# Install production dependencies, then remove npm tooling
RUN npm ci --omit=dev \
    && rm -rf /usr/local/lib/node_modules/npm \
              /usr/local/bin/npm \
              /usr/local/bin/npx

COPY . .

EXPOSE 5000

# Start the application directly with Node.js
CMD ["node", "src/server.js"]
