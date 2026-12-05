# AI-Powered Learning Management System (AILMS)

AILMS is a backend application developed using **Java and Spring Boot** that provides REST APIs for managing users, courses, lessons, and student enrollments.

The application uses Spring Security and JWT for authentication and authorization, Spring Data JPA for database operations, and MySQL for data storage.

## Tech Stack

- Java 17
- Spring Boot
- Spring MVC
- Spring Data JPA
- Hibernate
- Spring Security
- JWT Authentication
- MySQL
- Maven
- Flyway Database Migration
- Swagger / OpenAPI
- Docker

## Features

### 1. Authentication and Authorization
- User registration and login
- JWT-based authentication
- Password encryption using BCrypt
- Role-based authorization
- Two roles: ADMIN and STUDENT

### 2. Course Management
- Create, update, and delete courses
- Retrieve all courses
- Retrieve course details by ID
- Search courses by title
- Pagination and sorting

### 3. Lesson Management
- Add lessons to courses
- Update and delete lessons
- Retrieve lessons by ID
- Retrieve all lessons
- Retrieve lessons course-wise
- Automatic lesson sequence numbering

### 4. Enrollment Management
- Students can enroll in courses
- Prevent duplicate enrollments
- View personal enrollments
- Admin can view all enrollments
- Update enrollment status
- Delete enrollments

## Project Structure

```text
src/main/java/com/org/ailms/
│
├── controller/
├── dto/
├── entity/
├── enums/
├── exception/
├── repository/
├── security/
└── service/
```

## Database Design

The application currently contains four main entities:

| Entity | Description |
|---|---|
| User | Stores user information and roles |
| Course | Stores course details |
| Lesson | Stores lessons belonging to courses |
| Enrollment | Stores student course enrollments |

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a student |
| POST | `/api/auth/login` | Login and generate JWT |

### Course

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/course/create` | Create course |
| GET | `/api/v1/course/getall` | Get all courses |
| GET | `/api/v1/course/get/{courseId}` | Get course by ID |
| PUT | `/api/v1/course/update/{courseId}` | Update course |
| DELETE | `/api/v1/course/delete/{courseId}` | Delete course |
| GET | `/api/v1/course/search` | Search courses |

### Lesson

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/lesson/addLessonToCourse/{courseId}` | Add lesson to course |
| GET | `/api/v1/lesson/getall` | Get all lessons |
| GET | `/api/v1/lesson/getall/{courseId}` | Get lessons by course |
| GET | `/api/v1/lesson/get/{lessonId}` | Get lesson by ID |
| PUT | `/api/v1/lesson/update/{lessonId}` | Update lesson |
| DELETE | `/api/v1/lesson/delete/{lessonId}` | Delete lesson |

### Enrollment

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/enrollment/create` | Enroll in a course |
| GET | `/api/v1/enrollment/all` | Get all enrollments |
| GET | `/api/v1/enrollment/user/my` | Get current user's enrollments |
| PUT | `/api/v1/enrollment/changestatus/{enrollmentId}` | Change enrollment status |
| DELETE | `/api/v1/enrollment/delete/{enrollmentId}` | Delete enrollment |

## Getting Started

### Prerequisites

Make sure you have installed:

- Java 17 or later
- Maven
- MySQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Configure Database

Create a MySQL database and configure your environment variables.

Example:

```properties
DB_HOST=localhost
DB_PORT=3306
DB_NAME=ailms
DB_USERNAME=your_username
DB_PASSWORD=your_password
JWT_SECRET=your_secure_secret
```

**Important:** Never commit actual database passwords, JWT secrets, or `.env` files to GitHub.

### 3. Run the Application

Using Maven:

```bash
mvn clean install
mvn spring-boot:run
```

The application will start at:

```text
http://localhost:8080
```

Flyway automatically manages database migrations when the application starts.

## Swagger API Documentation

After starting the application, access Swagger UI at:

```text
http://localhost:8080/swagger-ui/index.html
```

Use the login API to obtain a JWT token. Add the token using Swagger's **Authorize** option to access protected endpoints.

## Docker

Build the Docker image:

```bash
docker build -t ailms-backend .
```

Run the container:

```bash
docker run -p 8080:8080 ailms-backend
```

Configure the required database and JWT environment variables when running the container.

## Future Enhancements

- Quiz management system
- MCQ-based assessments
- Student quiz attempts and scoring
- AI-powered learning recommendations
- Performance analytics

## Author

Developed as a backend project using Java and Spring Boot.
