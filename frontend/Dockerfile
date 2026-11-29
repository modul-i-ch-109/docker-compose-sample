# syntax=docker/dockerfile:1

# Frontend: React app served by the Vite dev server on port 3000.
# Base image pinned by version and digest: every build gets the same image.
FROM node:26.13.1-slim@sha256:abe7e5a82b61a8ef67b315b85497c9e65173387ccf2f4a029248184b8e020be5 AS development

# Run as the unprivileged user "node" of the official image, not as root.
USER node
WORKDIR /usr/src/app

# Dependencies first: this layer is rebuilt only when they change.
COPY --chown=node:node package.json package-lock.json ./
RUN npm ci

# Application code
COPY --chown=node:node . .

EXPOSE 3000

# Vite dev server (see vite.config.js: port 3000, proxy /api -> backend).
CMD ["npm", "start"]
