FROM node:20.12-bookworm-slim

WORKDIR /var/nginx

EXPOSE 3000/tcp

RUN npm install -g serve

COPY www .

USER node

CMD ["serve", "-s", "-p", "3000", "."]

