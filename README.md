# GSU-Rideshare-App
GSU Rideshare is a ridesharing application designed for Georgia Southern University students. The project uses React for the frontend, Java Spring Boot for the backend, and MySQL for database storage.

**Before running the application, install:**
- Java 25 JDK (the version configured in `pom.xml`)
- Node.js and npm
- MySQL (XAMPP)

# Setting Up MySQL
 1. Start MySQL using XAMPP and create the database:
   ```sql
   CREATE DATABASE IF NOT EXISTS gsu_rideshare;
   ```

2. Configure the database connection in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/gsu_rideshare
   spring.datasource.username=root
   spring.datasource.password=${DB_PASSWORD:}
   server.port=8081
   ```
Set `DB_PASSWORD` if your MySQL account has a password. The backend uses a local-only JWT secret by default; set `JWT_SECRET` to a secure value for any non-development deployment.

3. Add sample drivers and rides:
   - Open `src/main/resources/sample-rides.sql`.
   - Connect to the gsu_rideshare database in your SQL editor.
   - Run the SQL script to add the sample drivers, vehicles, and rides.

Start the backend from the repository root:
```sh
sh ./mvnw spring-boot:run
```

Then start the frontend from the `frontend` directory:
```sh
npm install
npm run dev
```

The Vite development server proxies `/api` requests to Spring Boot on port `8081`.

**Note:** MySQL, Spring Boot (port `8081`), and React must all be running for the application to work.
