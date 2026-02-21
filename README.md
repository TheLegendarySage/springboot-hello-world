# Spring Boot Hello World REST API

A simple Spring Boot application with REST endpoints using Gradle.

## Project Structure

```
practice_sprintboot_hello_world/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/hello/
│       │       ├── HelloApplication.java
│       │       └── controller/
│       │           └── HelloController.java
│       └── resources/
│           └── application.properties
├── gradle/
│   └── wrapper/
├── build.gradle
├── gradlew
└── gradlew.bat
```

## Requirements

- Java 17 or higher
- Gradle (or use the included gradlew wrapper)

## Building the Project

### On Windows (Command Prompt or PowerShell):
```bash
gradlew.bat build
```

### On Mac/Linux:
```bash
./gradlew build
```

## Running the Application

### Using Gradle:
```bash
gradlew bootRun
```

### Or build and run the JAR:
```bash
gradlew build
java -jar build/libs/practice_sprintboot_hello_world-1.0.0.jar
```

The application will start on `http://localhost:8080`

## API Endpoints

### 1. Simple Hello World Endpoint
- **URL**: `GET http://localhost:8080/hello`
- **Response**: `Hello World!`

### 2. Parameterized Greeting Endpoint
- **URL**: `GET http://localhost:8080/greet`
- **Query Parameters**: 
  - `name` (optional, default: "World")
- **Examples**:
  - `GET http://localhost:8080/greet` → `Hello, World!`
  - `GET http://localhost:8080/greet?name=Alice` → `Hello, Alice!`

## Testing with Postman

### Step 1: Open Postman
1. Launch Postman application

### Step 2: Create a New Request

#### Test 1: Hello Endpoint
1. Click "New" → Select "HTTP Request"
2. Set method to **GET**
3. Enter URL: `http://localhost:8080/hello`
4. Click **Send**
5. You should see response: `Hello World!`

#### Test 2: Greet Endpoint (without parameter)
1. Click "New" → Select "HTTP Request"
2. Set method to **GET**
3. Enter URL: `http://localhost:8080/greet`
4. Click **Send**
5. You should see response: `Hello, World!`

#### Test 3: Greet Endpoint (with parameter)
1. Click "New" → Select "HTTP Request"
2. Set method to **GET**
3. Enter URL: `http://localhost:8080/greet?name=Spring`
4. Click **Send**
5. You should see response: `Hello, Spring!`

**Alternative**: Use the Params tab in Postman:
- URL: `http://localhost:8080/greet`
- Params section:
  - Key: `name`
  - Value: `Spring`

## Troubleshooting

**Port already in use?**
Change the port in `src/main/resources/application.properties`:
```properties
server.port=8081
```

**Java version error?**
Ensure you have Java 17+ installed:
```bash
java -version
```

**Gradle not working?**
If you don't have Gradle installed, use the wrapper scripts (gradlew.bat on Windows, ./gradlew on Mac/Linux).
