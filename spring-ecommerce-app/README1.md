# Spring E-Commerce Application -- Docker Deployment

## Project Overview

This project demonstrates how to containerize and deploy a Java Spring
MVC E-Commerce application using Docker and Docker Compose.

The Spring application runs inside an Apache Tomcat 9 container, while
MySQL runs in a separate container. Both services communicate through a
shared Docker bridge network.

The project focuses on containerization, service communication, database
integration, and persistent storage.

## Architecture

``` text
             User Browser
                  |
                  | HTTP :8089
                  |
          Spring Application
           (Tomcat Container)
                  |
                  | JDBC :3306
                  |
            MySQL Container
                  |
                  |
             MySQL Volume
```

Both containers communicate through a shared Docker network using
Docker's internal DNS.

## Technologies Used

-   Java 17
-   Maven
-   Spring MVC
-   Hibernate ORM
-   Apache Tomcat 9
-   MySQL 8
-   Docker
-   Docker Compose
-   Docker Bridge Network
-   Docker Volumes

## Project Structure

``` text
spring-ecommerce-app/
│
├── database/
│   └── sql_script.sql
│
├── src/
│   └── main/
│
├── target/
│   └── spring-ecommerce-app.war
│
├── Dockerfile
├── .dockerignore
├── mysql-compose.yaml
├── app-compose.yaml
├── .env.app
├── .env.mysql
├── pom.xml
└── README.md
```

## 1. Build the Application

The application is packaged as a WAR file using Maven.

``` bash
mvn clean package
```

The generated WAR file is located at:

``` text
target/spring-ecommerce-app.war
```

## 2. Dockerfile

The application uses Apache Tomcat 9 with JDK 17.

``` dockerfile
FROM tomcat:9.0-jdk17-temurin

RUN rm -rf /usr/local/tomcat/webapps/*

COPY target/spring-ecommerce-app.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080

CMD ["catalina.sh", "run"]
```

### Dockerfile Explanation

-   `FROM`: Uses Tomcat 9 with JDK 17 as the base image.
-   `RUN`: Removes Tomcat's default web applications using the absolute path.
-   `COPY`: Copies the generated WAR file into Tomcat's `/usr/local/tomcat/webapps`
    directory as `ROOT.war`, using the absolute destination path.
-   `EXPOSE`: Documents the application port.
-   `CMD`: Starts Tomcat in the foreground.

## 3. Docker Ignore

The `.dockerignore` file excludes unnecessary files from the Docker
build context while allowing the required WAR file to be copied.

``` dockerignore
target/*
!target/
!target/spring-ecommerce-app.war
```

## 4. MySQL Configuration

MySQL runs in a separate container using `mysql-compose.yaml`.

Example MySQL environment variables:

``` dotenv
MYSQL_ROOT_PASSWORD=change_me
MYSQL_DATABASE=ProductDB
```

A named Docker volume is mounted to `/var/lib/mysql` to persist database
files outside the container's writable layer.

> Keep real passwords in local environment files and do not commit them
> to a public repository.

## 5. Application Database Configuration

The Spring application connects to MySQL using Hibernate and JDBC. The
application environment file contains the database connection settings.

``` dotenv
hibernate.connection.driver_class=com.mysql.cj.jdbc.Driver
hibernate.connection.url=jdbc:mysql://mysql:3306/ProductDB?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
hibernate.connection.username=root
hibernate.connection.password=change_me

hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
hibernate.show_sql=true
hibernate.hbm2ddl.auto=update
hibernate.current_session_context_class=org.springframework.orm.hibernate5.SpringSessionContext
```

**Important:** The hostname `mysql` refers to the MySQL container
through Docker's internal DNS resolution. Inside the application
container, `localhost` refers to the application container itself, not
the MySQL container.

## 6. Docker Networking

Both Compose files reference the same external Docker bridge network.
This allows the application to reach MySQL using its container/service
DNS name.

Example network declaration in both Compose files:

``` yaml
networks:
  mynet:
    external: true
    name: mynet
```

Create the external network once if it does not already exist:

``` bash
docker network create mynet
```

Each service must also be attached to this network in its respective
Compose file.

## 7. Run the Application

Start MySQL first:

``` bash
docker compose -f mysql-compose.yaml up -d
```

Then build and start the application:

``` bash
docker compose -f app-compose.yaml up -d --build
```

Check the running containers:

``` bash
docker ps
```

## 8. Access the Application

Open the following URL in your browser:

``` text
http://localhost:8089/products
```

The `/products` endpoint is handled by the Spring MVC
`ProductController`.

## 9. Deployment Verification & Test Results

### A. Running Docker Containers

The following command was used to verify that both containers were
running:

``` bash
docker ps -a
```

**Observed output:**

``` text
CONTAINER ID   IMAGE                      COMMAND                  CREATED        STATUS        PORTS                                                    NAMES
3336aa450125   spring-ecommerce-app-app   "catalina.sh run"        12 hours ago   Up 12 hours   0.0.0.0:8089->8080/tcp, [::]:8089->8080/tcp              myapp
fab8f0d3898d   mysql:8                    "docker-entrypoint.s…"   12 hours ago   Up 12 hours   0.0.0.0:3306->3306/tcp, [::]:3306->3306/tcp, 33060/tcp   mysql
```

**Result:** Both the Spring application and MySQL containers were
running.

### B. Database Verification

After adding a product through the web application, MySQL was accessed
to verify that the product was stored successfully.

Select the database:

``` sql
USE ProductDB;
```

Show the available tables:

``` sql
SHOW TABLES;
```

**Observed output:**

``` text
+---------------------+
| Tables_in_ProductDB |
+---------------------+
| product             |
| product_details     |
+---------------------+
```

Retrieve the product:

``` sql
SELECT * FROM product;
```

**Observed output:**

``` text
+----+--------+--------------------+
| id | name   | product_details_id |
+----+--------+--------------------+
|  1 | orange |                  1 |
+----+--------+--------------------+
```

Retrieve the product details:

``` sql
SELECT * FROM product_details;
```

**Observed output:**

``` text
+----+----------------------------+-----------------+--------------+-------+-------+
| id | availability               | expiration_date | manufacturer | photo | price |
+----+----------------------------+-----------------+--------------+-------+-------+
|  1 | 0x01                       | 2028-08-05      | dsds         |       |    25 |
+----+----------------------------+-----------------+--------------+-------+-------+
```

The product and its details can also be retrieved together using a JOIN:

``` sql
SELECT
    p.id,
    p.name,
    pd.manufacturer,
    pd.price,
    pd.availability,
    pd.expiration_date
FROM product p
JOIN product_details pd
    ON p.product_details_id = pd.id;
```

**Result:** The product `orange`, added through the web application, was
successfully stored in MySQL and retrieved using SQL queries.

### C. Application Access

The application was successfully accessed through:

``` text
http://localhost:8089/products
```

Products could be added through the web interface and then verified
directly in the MySQL database.

## 10. Data Persistence

A named Docker volume is mounted to the MySQL data directory:

``` text
/var/lib/mysql
```

To stop the MySQL service without deleting its named volume:

``` bash
docker compose -f mysql-compose.yaml down
```

Start it again:

``` bash
docker compose -f mysql-compose.yaml up -d
```

Then verify the records again:

``` sql
USE ProductDB;
SELECT * FROM product;
```

**Note:** The named volume is intended to preserve database data when
the MySQL container is recreated. Do not use `docker compose down -v` if
you want to keep the named volume.

## 11. Useful Docker Commands

Check running containers:

``` bash
docker ps
```

View application logs:

``` bash
docker logs myapp --tail 100
```

View MySQL logs:

``` bash
docker logs mysql --tail 100
```

List Docker networks:

``` bash
docker network ls
```

Inspect container networks:

``` bash
docker inspect myapp
docker inspect mysql
```

Stop the application:

``` bash
docker compose -f app-compose.yaml down
```

Stop MySQL:

``` bash
docker compose -f mysql-compose.yaml down
```

## Project Results

-   Built a Docker image for the Spring MVC application.
-   Deployed the application using Apache Tomcat 9.
-   Deployed MySQL in a separate Docker container.
-   Used separate Docker Compose files for the application and database.
-   Connected both containers through a shared Docker network.
-   Configured Hibernate to communicate with MySQL.
-   Verified successful database schema creation.
-   Accessed the application through a web browser.
-   Added a product through the application and verified its storage in
    MySQL.
-   Configured a named Docker volume for database persistence.

## What I Learned

-   Docker image creation and containerization.
-   Dockerfile instructions and build context.
-   Docker Compose service orchestration.
-   Docker bridge networking and internal DNS.
-   Environment variable configuration.
-   Container-to-container communication.
-   Docker volumes and database persistence.
-   Troubleshooting application deployment and database connectivity.

------------------------------------------------------------------------

**Author:** Essam Mostafa\
**Project:** Spring E-Commerce Application -- Docker Deployment
