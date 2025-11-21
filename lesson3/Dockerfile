FROM node:14
# went with node ver 14, so as not to have issues with other dependencies
WORKDIR /app


COPY package.json /app

RUN npm install

COPY . /app

ENV PORT 80
# EXPOSE 80

EXPOSE $PORT
# VOLUME [ "/data" ]
# CMD [ "node","server.js" ]
CMD [ "npm","start" ]  


# there are two different ports, a port mismatch, which is wrong. The port here is 80 and the one in the .env file is 8000. They ought to be using the same number. However, it's the one in the .env file, the environment variable provided during the docker run command , specifically via the --env-file flag that is given utmost priority and will override any variable in the Dockerfile using the ENV instruction
