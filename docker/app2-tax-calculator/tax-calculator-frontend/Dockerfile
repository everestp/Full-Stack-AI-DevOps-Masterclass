# Build stage
FROM node:24-slim AS installer
WORKDIR /app
COPY package*.json ./
RUN npm install  
COPY . .
RUN npm run build

# Production stage
FROM nginx:latest AS deployer
COPY --from=installer /app/dist /usr/share/nginx/html
EXPOSE 80 
#NGINX run at port 80 bydefault