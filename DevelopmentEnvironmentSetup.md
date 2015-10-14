## Backend Development
1. Install JRE and JDK 8

    Download from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
1. Install Maven
1. Install your favorite editor (preferably Eclipse)
1. Install PostgreSQL

    Download from http://www.postgresql.org/download/
1. Create the database schema by `psql -f schema.sql` in the backend directory
1. Compile the backend and install dependencies with `mvn package`
1. Run the server with the command `java -jar target/backend-1.0-SNAPSHOT.jar server conf.yml`
