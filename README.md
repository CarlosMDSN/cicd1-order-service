
## Lab 7 – Dockerising Catalog and Order

### 1. Why must Maven package run before docker build?

Maven package compiles the Java application and creates the JAR file inside the target folder. Docker then copies this JAR file into the image.

### 2. What is the difference between an image and a running container?

An image is a reusable package containing the application and its dependencies. A container is a running instance of that image.

### 3. What does 8082:8082 mean? Does EXPOSE 8082 alone make the application accessible from Windows?

The first 8082 is the host port, and the second 8082 is the container port. EXPOSE only documents the container port and does not publish it to the host.

### 4. Why might a Feign request to localhost:8081 fail when Order is running in its own container?

Localhost refers to the Order container itself, not the Catalog container.

### 5. Why did the Catalog Product survive after docker compose down and up -d?

The H2 database was stored in a named volume, which retained the data after the container was removed. An in-memory H2 database would lose its data when the application stopped.

### Docker Images

![Catalog and Order Docker images](images/docker-images.png)


### Database Persistence Evidence


![Catalog and Order Docker images](images/docker_lab.png)


Product ID: 1

Product Name: Laptop

Product Price: 999.99

The product was successfully retrieved after running docker compose down followed by docker compose up -d.

## SQL & Normalisation Lab
final db<>fiddle session: https://dbfiddle.uk/gCaPxy_7
