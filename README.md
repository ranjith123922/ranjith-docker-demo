## ranjith-docker-demo - developing with Docker

This app shows a simple user profile app set up using
- index.html with pure js and css styles
- nodejs backend with express module
- mongodb for data storage
- mongo-express as a web UI for mongodb

All components are docker-based.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose (`docker compose`)


### Configuration

The app reads the MongoDB connection string from the `MONGO_URL` environment variable.
docker-compose sets it to point at the `mongodb` container.

Data is stored in database `my-db`, collection `users`. Both are created automatically on the first save, so there is no need to create them by hand.

---

### Option 1 (recommended): run everything with Docker Compose

Step 1: build and start all containers (app, mongodb, mongo-express)

    docker compose up -d --build

Step 2: open the app in the browser

    http://localhost:3000

Step 3 (optional): open mongo-express to inspect the data

    http://localhost:8080

_mongo-express opens without a login (disabled with `ME_CONFIG_BASICAUTH=false` in docker-compose.yaml)._

Useful commands:

    docker compose ps              # show running containers
    docker compose logs -f my-app  # follow app logs
    docker compose down            # stop and remove containers (data is kept in the mongo-data volume)
    docker compose down -v         # also delete the stored data

After changing code in `app/`, rebuild with `docker compose up -d --build`.

---

### Option 2: plain `docker run` commands (without Compose)

Step 1: create a docker network

    docker network create mongo-network

Step 2: start mongodb

    docker run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=password --name mongodb --net mongo-network mongo

Step 3: start mongo-express

    docker run -d -p 8081:8081 -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin -e ME_CONFIG_MONGODB_ADMINPASSWORD=password -e ME_CONFIG_MONGODB_SERVER=mongodb --net mongo-network --name mongo-express mongo-express

Step 4: build and start the app

    docker build -t my-app:1.0 .
    docker run -d -p 3000:3000 -e MONGO_URL="mongodb://admin:password@mongodb:27017" --net mongo-network --name my-app my-app:1.0

Step 5: open the app at http://localhost:3000 and mongo-express at http://localhost:8081

---

### To build a docker image from the application

    docker build -t my-app:1.0 .

The dot "." at the end of the command denotes location of the Dockerfile.
