# JWT Authentication API

A Spring Boot application implementing JWT (JSON Web Token) based authentication and authorization with PostgreSQL database integration.

## 📋 Description

This project provides a secure authentication system using JWT tokens for stateless authentication. It includes user registration, login, and protected resource access endpoints with Spring Security integration.

## ✨ Features

- **User Registration**: Secure user signup with password encryption
- **User Authentication**: Login with JWT token generation
- **Protected Resources**: Access control using JWT tokens
- **Password Security**: BCrypt password hashing
- **Database Integration**: PostgreSQL with Spring Data JPA
- **RESTful API**: Clean and simple REST endpoints

## 🛠️ Technologies

- **Java 17**
- **Spring Boot 3.5.4**
- **Spring Security**
- **Spring Data JPA**
- **JWT (io.jsonwebtoken 0.12.5)**
- **PostgreSQL**
- **Lombok**
- **Maven**

## 📁 Project Structure

```
jwtAuth/
├── src/
│   ├── main/
│   │   ├── java/com/devang/jwtAuth/
│   │   │   ├── JwtAuthApplication.java       # Main application entry point
│   │   │   ├── configs/
│   │   │   │   └── SecConfig.java            # Security configuration
│   │   │   ├── controllers/
│   │   │   │   └── HomeController.java       # REST API endpoints
│   │   │   ├── filters/
│   │   │   │   └── JwtFilter.java            # JWT authentication filter
│   │   │   ├── models/
│   │   │   │   └── AppUsers.java             # User entity
│   │   │   ├── repos/
│   │   │   │   └── MyUserRepository.java     # User repository
│   │   │   └── services/
│   │   │       ├── JwtService.java           # JWT token service
│   │   │       └── MyUserDetailsService.java # User details service
│   │   └── resources/
│   │       └── application.properties        # Application configuration
│   └── test/
│       └── java/com/devang/jwtAuth/
│           └── JwtAuthApplicationTests.java
└── pom.xml
```

## 🚀 Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.6+
- PostgreSQL database

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd jwtAuth
   ```

2. **Configure Database**
   
   Update `src/main/resources/application.properties` with your PostgreSQL credentials:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/your_database
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   ```

3. **Build the project**
   ```bash
   ./mvnw clean install
   ```

4. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```

   The application will start on `http://localhost:8080`

## 📡 API Endpoints

### Public Endpoints

#### Register a new user
```http
POST /signup
Content-Type: application/json

{
  "username": "your_username",
  "password": "your_password"
}
```

**Response:**
- `200 OK`: User registered successfully
- `400 Bad Request`: Username already taken

#### Login
```http
POST /login
Content-Type: application/json

{
  "username": "your_username",
  "password": "your_password"
}
```

**Response:**
- `200 OK`: Returns JWT token
- `401 Unauthorized`: Invalid credentials

### Protected Endpoints

#### Access Protected Resource
```http
GET /resource
Authorization: Bearer <your-jwt-token>
```

**Response:**
- `200 OK`: Returns protected resource data
- `403 Forbidden`: Invalid or missing token

## 🔐 Authentication Flow

1. **User Registration**: User signs up with username and password
2. **Password Hashing**: Password is encrypted using BCrypt before storage
3. **User Login**: User provides credentials to receive a JWT token
4. **Token Usage**: Client includes JWT token in Authorization header for protected endpoints
5. **Token Validation**: JwtFilter validates the token for each protected request

## 🧪 Testing

Run the tests using:
```bash
./mvnw test
```

## 🔧 Configuration

### JWT Configuration

The JWT secret key and token expiration can be configured in the `JwtService` class. Make sure to use a strong secret key in production.

### Database Configuration

Configure your database settings in `application.properties`:
- `spring.datasource.url`: Database connection URL
- `spring.datasource.username`: Database username
- `spring.datasource.password`: Database password
- `spring.jpa.hibernate.ddl-auto`: DDL auto-generation strategy

## 📝 Notes

- The application uses stateless authentication (no session management)
- JWT tokens are required for accessing protected resources
- Passwords are securely hashed using BCrypt
- Database schema is automatically created/updated based on JPA entities

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Devang Sharma

## 🙏 Acknowledgments

- Spring Boot team for the excellent framework
- JWT.io for JWT implementation
- Spring Security for authentication and authorization
