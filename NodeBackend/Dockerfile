FROM node:26-alpine

WORKDIR /home/node/app
RUN chown node:node /home/node/app

COPY --chown=node:node package*.json ./
USER node
ENV NODE_ENV=production
RUN npm ci --omit=dev
COPY --chown=node:node . .

CMD ["npm", "start"]
