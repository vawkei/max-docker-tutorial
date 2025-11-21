FROM node 
# This sets the base image.
# It tells Docker: “Start from the official Node.js image.”
# This alows us to build our image from a base image

WORKDIR /app
# Sets the working directory inside the container.
# Think of it like doing cd /app in Linux.
# Every command after this will run inside /app.
# If /app doesn’t exist, Docker will create it automatically.

# COPY . .
COPY package.json /app

RUN npm install
# Runs the command inside the container during build.
# Installs all your Node.js dependencies from package.json.
# This happens only once when building the image.

COPY . /app
# Copies everything (the current folder on your computer) into /app in the container except package.json.
# . = your current directory on your system.
# /app = target directory inside the container.
# So, all your project files (like server.js, etc.) will now be inside the container.


EXPOSE 80
# Tells Docker that this app will listen on port 80 inside the container.

CMD [ "node","server.js" ]

