FROM node:20.20.2-alpine3.23 AS builder
WORKDIR /app
COPY package.json .
COPY *.js .
RUN npm install


FROM node:20.20.2-alpine3.23
WORKDIR /app
EXPOSE 8080
COPY --from=builder /app /app
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue"
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
RUN chown -R roboshop:roboshop /app
USER roboshop
CMD ["server.js"]
ENTRYPOINT ["node"]












# FROM node:20
# WORKDIR /app
# COPY package.json .
# COPY *.js .
# RUN npm install
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]



# WORKDIR /app this will create the working directory in the container and all the files will be copied to this location.
# COPY package.json . this will copy the package.json file from the host machine to the container.
# COPY *.js . this will copy all the js files from the host machine to the container.
# RUN npm install this will install the dependencies mentioned in the package.json file. 
# ENV MONGO="true" this will set the environment variable MONGO to true.
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue" this will set the environment variable MONGO_URL to the mongodb connection string.

# CMD ["node", "server.js"] --> docker will run the command node server.js when the container is started. This will start the node application.

# we can't run systemctl service in docker. usually systemctl service is used to start the service in the background. but in docker we can't work with background services. 
# so we are giving direct execution command in CMD ["node", "server.js"] so that the service will run in the foreground and the container will not exit.
