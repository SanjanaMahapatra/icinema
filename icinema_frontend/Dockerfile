# using official node image as the base image
FROM node:24-alpine

# setting up the working directory
WORKDIR /app

COPY package*.json ./

# installing the dependencies
RUN npm install

# copying the whole application
COPY . .

# building the react application
RUN npm run build

# install serve globally to serve the build folder
RUN npm install -g serve

#Expose the port the app runs on
EXPOSE 3000

# starting the application
CMD ["npm", "serve", "-s", "build"]