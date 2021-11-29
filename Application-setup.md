# Setup the application

Before building/running the application, some steps should be implemented:
1. Install PostgreSQL and create a new database
2. Install Maven
3. In `**application.properties**` files, set source, username, and password corresponding to your database

### Build the application
`mvn clean install`

### Build and skip tests
`mvn clean install -DskipTests`

### Run the application
`mvn spring-boot:run`

## Application is running on **http://localhost:8080**. You can start access your endpoints.