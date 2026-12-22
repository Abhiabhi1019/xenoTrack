FROM node:22-alpine
WORKDIR /app
# copy dependency files
COPY package*.json ./
# install production dependencies
RUN npm ci --omit=dev
# copy application source
COPY . .
# application port
EXPOSE 5000
# start backend
CMD ["npm","start"]


























