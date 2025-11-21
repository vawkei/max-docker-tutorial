FROM node:14
WORKDIR /app
COPY package.json /app
RUN npm install
COPY . /app
EXPOSE 80
ENV MONGODB_USERNAME=root
ENV MONGODB_PASSWORD=secret
CMD [ "node","app.js" ]


# docker run -p 80:80 -v /mnt/c/Users/Voke\ Sokoh/Documents/visual_testing/maximillian-docker/lesson5/backend:/app -v /app/node_modules -e MONGODB_USERNAME=root --network goals-net 94ff3111e9bf