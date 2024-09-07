# Project Setup

Follow these steps to set up the ABC Restaurant Management System on your local machine.

### Prerequisites:
1. **Java 11+**: Make sure you have JDK 11 or higher installed.
2. **Maven**: Required for building the project.
3. **MySQL**: Database for storing users, products, and reservations.

### Steps:
1. Clone the repository:
    ```bash
    git clone https://github.com/your-repo/abc-restaurant.git
    ```

2. Navigate to the project directory:
    ```bash
    cd abc-restaurant
    ```

3. Set up MySQL:
    - Create a new MySQL database named `abc_restaurant`.
    - Update the database configuration in `application.properties`:
      ```properties
      spring.datasource.url=jdbc:mysql://localhost:3306/abc_restaurant
      spring.datasource.username=your-username
      spring.datasource.password=your-password
      ```

4. Build and run the project:
    ```bash
    mvn clean install
    mvn spring-boot:run
    ```

5. Access the application:
    - User interface: `http://localhost:8080`
    - Admin interface: `http://localhost:8080/admin`
