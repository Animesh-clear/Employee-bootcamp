# Employee Management System

A RESTful API built with Spring Boot and MongoDB for managing employee data with analytics capabilities.

## Table of Contents

- [Overview](#overview)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [API Documentation](#api-documentation)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Features](#features)
- [Configuration](#configuration)
- [Development](#development)
- [Testing](#testing)
- [Contributing](#contributing)

## Overview

This Employee Management System is a Spring Boot application developed as part of BootCamp 2024 for Clear Technologies. It provides a complete REST API for employee CRUD operations along with analytics features such as calculating average employee experience and departmental statistics.

**Key Highlights:**
- Clean layered architecture
- MongoDB aggregation pipelines for efficient analytics
- Auto-generated unique employee IDs
- Experience calculation based on join dates
- Department-wise employee statistics

## Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Java | 17 | Programming Language |
| Spring Boot | 3.3.0 | Application Framework |
| Spring Data MongoDB | 3.3.0 | Database ORM |
| Spring Web | Latest | REST API Support |
| Spring Boot Actuator | Latest | Monitoring & Health Checks |
| MongoDB | - | NoSQL Database |
| Lombok | Latest | Boilerplate Reduction |
| Maven | 3.x | Build Tool |
| JUnit Jupiter | 5.11.0-M2 | Testing Framework |

## Architecture

The application follows a **layered architecture** pattern:

```
┌─────────────────────────────────────────┐
│         REST Controllers                │
│    (EmployeeController.java)            │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│         Service Layer                   │
│  (EmployeeService & Implementation)     │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│         Repository Layer                │
│  (EmployeeRepository & Custom Impl)     │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│         MongoDB Database                │
│    (onboardingEmployees)                │
└─────────────────────────────────────────┘
```

### Layers:

1. **Controller Layer**: Handles HTTP requests and responses
2. **Service Layer**: Contains business logic and data validation
3. **Repository Layer**: Manages data persistence and complex queries
4. **Model/DTO Layer**: Defines data structures and transfer objects

## Getting Started

### Prerequisites

- Java 17 or higher
- MongoDB 4.x or higher running on `localhost:27017`
- Maven 3.6+ (or use included Maven Wrapper)

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd Employee-bootcamp
   ```

2. **Start MongoDB:**
   ```bash
   # Ensure MongoDB is running on localhost:27017
   mongod
   ```

3. **Configure the application:**
   Edit `src/main/resources/application.yml` if needed:
   ```yaml
   spring:
     data:
       mongodb:
         uri: mongodb://localhost:27017/onboardingEmployees
   ```

4. **Build the project:**
   ```bash
   # Using Maven
   mvn clean install

   # Or using Maven Wrapper
   ./mvnw clean install
   ```

5. **Run the application:**
   ```bash
   # Using Maven
   mvn spring-boot:run

   # Or using Maven Wrapper
   ./mvnw spring-boot:run

   # Or run the JAR
   java -jar target/employee-bootcamp-0.0.1-SNAPSHOT.jar
   ```

6. **Verify the application:**
   The application will start on port **9090**:
   ```
   http://localhost:9090
   ```

## API Documentation

### Base URL
```
http://localhost:9090/api/employees
```

### Endpoints

#### 1. Create Employee

**POST** `/api/employees`

Creates a new employee with an auto-generated unique 7-digit userId.

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john.doe@example.com",
  "department": "Engineering",
  "designation": "Senior Developer",
  "joinDate": "2020-05-15"
}
```

**Response:** `201 Created`
```json
{
  "id": "1234567",
  "message": "Employee created successfully"
}
```

---

#### 2. Get Employee by ID

**GET** `/api/employees/{userId}`

Retrieves employee details along with calculated experience.

**Path Parameters:**
- `userId` (String): The unique employee ID

**Response:** `200 OK`
```json
{
  "userId": "1234567",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "department": "Engineering",
  "designation": "Senior Developer",
  "joinDate": "2020-05-15",
  "experience": "4 years 5 months"
}
```

---

#### 3. Update Employee

**PUT** `/api/employees/{userId}`

Updates employee information. Accepts a JSON string for dynamic field updates.

**Path Parameters:**
- `userId` (String): The unique employee ID

**Request Body:**
```json
"{\"name\":\"John Smith\",\"designation\":\"Lead Developer\"}"
```

**Response:** `200 OK`
```json
{
  "userId": "1234567",
  "name": "John Smith",
  "email": "john.doe@example.com",
  "department": "Engineering",
  "designation": "Lead Developer",
  "joinDate": "2020-05-15"
}
```

---

#### 4. Delete Employee

**DELETE** `/api/employees/{userId}`

Deletes an employee record.

**Path Parameters:**
- `userId` (String): The unique employee ID

**Response:** `200 OK`
```
Employee deleted successfully
```

---

#### 5. Get Average Experience

**GET** `/api/employees/average-experience`

Calculates the average years of experience across all employees using MongoDB aggregation.

**Response:** `200 OK`
```json
{
  "averageExperience": 3.5
}
```

---

#### 6. Get Department Statistics

**GET** `/api/employees/department-count`

Returns employee count grouped by department and designation.

**Response:** `200 OK`
```json
[
  {
    "department": "Engineering",
    "designation": "Senior Developer",
    "count": 5
  },
  {
    "department": "Engineering",
    "designation": "Lead Developer",
    "count": 2
  },
  {
    "department": "HR",
    "designation": "HR Manager",
    "count": 1
  }
]
```

## Project Structure

```
Employee-bootcamp/
├── src/
│   ├── main/
│   │   ├── java/in/clear/bootcamp/
│   │   │   ├── BootcampApplication.java           # Application entry point
│   │   │   ├── controllers/
│   │   │   │   └── EmployeeController.java        # REST endpoints
│   │   │   ├── service/
│   │   │   │   ├── EmployeeService.java           # Service interface
│   │   │   │   └── impl/
│   │   │   │       └── EmployeeServiceImpl.java   # Business logic
│   │   │   ├── repository/
│   │   │   │   ├── EmployeeRepository.java        # MongoDB repository
│   │   │   │   ├── EmployeeCustomRepository.java  # Custom query interface
│   │   │   │   └── EmployeeCustomRepositoryImpl.java # Custom implementations
│   │   │   ├── model/
│   │   │   │   └── EmployeeModel.java             # MongoDB document model
│   │   │   └── dto/
│   │   │       ├── Employee.java                  # Employee DTO
│   │   │       ├── Creation.java                  # Creation response DTO
│   │   │       ├── DepartmentCount.java           # Department stats DTO
│   │   │       ├── EmployeeSummaryDto.java        # Summary DTO
│   │   │       └── AverageDurationResult.java     # Aggregation result DTO
│   │   └── resources/
│   │       └── application.yml                    # Application configuration
│   └── test/
│       └── java/in/clear/bootcamp/
│           └── BootcampApplicationTests.java      # Basic tests
├── pom.xml                                         # Maven configuration
├── HELP.md                                         # Spring Boot reference
├── README.md                                       # This file
└── mvnw, mvnw.cmd                                 # Maven wrapper scripts
```

## Database Schema

### Collection: `employees`

**Document Structure:**
```javascript
{
  "_id": ObjectId("..."),
  "userId": "1234567",           // String - Auto-generated unique ID
  "name": "John Doe",            // String - Employee name
  "email": "john@example.com",   // String - Email address
  "department": "Engineering",   // String - Department name
  "designation": "Developer",    // String - Job title
  "joinDate": "2020-05-15"      // String - ISO date format
}
```

**Indexes:**
- `userId` - Unique index for fast lookups

## Features

### 1. Auto-Generated User IDs
- System generates unique 7-digit random user IDs
- Validates uniqueness before assignment
- Eliminates manual ID management

### 2. Experience Calculation
- Automatically calculates years of experience from `joinDate`
- Uses Java 8 Time API (LocalDate, Period)
- Returns formatted experience (e.g., "4 years 5 months")

### 3. Advanced Analytics

**Average Experience:**
- Computed directly in MongoDB using aggregation pipelines
- Efficient calculation: `(current_time - join_date) / 31,536,000,000 ms`
- Returns average years across all employees

**Department Statistics:**
- Groups employees by department and designation
- Provides count for each combination
- Uses MongoDB's `$group` aggregation stage

### 4. Dynamic Updates
- Supports partial updates via JSON payload
- No need to send entire employee object
- Updates only specified fields

### 5. Logging & Monitoring
- SLF4J logging throughout the application
- Debug level logging enabled
- Spring Boot Actuator for health checks

## Configuration

### Application Properties (`application.yml`)

```yaml
spring:
  application:
    name: bootcamp
  data:
    mongodb:
      uri: mongodb://localhost:27017/onboardingEmployees

server:
  port: 9090

logging:
  level:
    root: DEBUG
```

### Environment Variables

You can override configuration using environment variables:

```bash
# MongoDB URI
export SPRING_DATA_MONGODB_URI=mongodb://username:password@host:port/database

# Server Port
export SERVER_PORT=8080

# Logging Level
export LOGGING_LEVEL_ROOT=INFO
```

## Development

### Running in Development Mode

The project includes Spring Boot DevTools for live reload:

```bash
./mvnw spring-boot:run
```

Changes to Java files will trigger automatic restart.

### Building for Production

```bash
# Build JAR
./mvnw clean package -DskipTests

# Run JAR
java -jar target/employee-bootcamp-0.0.1-SNAPSHOT.jar
```

### Code Style

The project uses:
- **Lombok** annotations for cleaner code
- Standard Java naming conventions
- Spring Boot best practices

### Logging

Add logging to your code:

```java
import lombok.extern.slf4j.Slf4j;

@Slf4j
@Service
public class YourService {
    public void someMethod() {
        log.debug("Debug message");
        log.info("Info message");
        log.error("Error message", exception);
    }
}
```

## Testing

### Running Tests

```bash
# Run all tests
./mvnw test

# Run specific test
./mvnw test -Dtest=BootcampApplicationTests
```

### Test Coverage

Current test coverage is minimal. Future enhancements should include:
- Unit tests for service layer
- Integration tests for repository layer
- Controller tests with MockMvc
- End-to-end API tests

## Contributing

### Development Workflow

1. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes and commit:
   ```bash
   git add .
   git commit -m "Description of changes"
   ```

3. Push to the repository:
   ```bash
   git push origin feature/your-feature-name
   ```

4. Create a pull request

### Coding Guidelines

- Follow Java naming conventions
- Write unit tests for new features
- Update documentation for API changes
- Use meaningful commit messages
- Keep methods focused and single-purpose

## Known Issues

1. **Case Sensitivity Bug**: Line 57 in `EmployeeCustomRepositoryImpl.java` uses "userid" (lowercase) while the field is "userId" (camelCase)
2. **Minimal Test Coverage**: Only basic smoke test exists
3. **Generic Exception Handling**: Some methods throw generic `RuntimeException`
4. **Unused Dependency**: OpenCSV is imported but not used

## Future Enhancements

- [ ] Add comprehensive test coverage
- [ ] Implement global exception handling
- [ ] Add input validation with Bean Validation
- [ ] Implement pagination for list endpoints
- [ ] Add search and filter capabilities
- [ ] Create Swagger/OpenAPI documentation
- [ ] Add authentication and authorization
- [ ] Implement audit logging
- [ ] Add Docker support
- [ ] Create CI/CD pipeline

## License

This project is developed as part of BootCamp 2024 for Clear Technologies.

## Contact

For questions or support, please contact the development team.

---

**Version:** 0.0.1-SNAPSHOT
**Last Updated:** 2024
**Author:** Animesh-clear
