# FROM node:18-alpine

# WORKDIR /app
# COPY package*.json ./
# RUN npm install

# COPY . .

# EXPOSE 3002
# CMD ["npm", "start"]


# ---- Base Stage ----
# Use an official Node.js runtime as a parent image
FROM node:18-alpine AS base
WORKDIR /app

# ---- Dependencies Stage ----
FROM base AS dependencies
# Copy package.json and package-lock.json
COPY package*.json ./
# Install app dependencies
RUN npm install

# ---- Production Stage ----
FROM base AS production
# Copy installed dependencies from the 'dependencies' stage
COPY --from=dependencies /app/node_modules ./node_modules
# Copy application source
COPY . .

# Expose the port the app runs on
# IMPORTANT: Your server.js has a typo. The port is 3001 but your comment and frontend expect 3002.
# Let's use 3002 to match the frontend.
EXPOSE 3002

# Define the command to run the application
CMD [ "node", "server.js" ]