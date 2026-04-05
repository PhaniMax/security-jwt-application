# Spring Security Authentication & JWT Authorization Demo

A complete **Spring Boot + Spring Security** project that demonstrates the evolution of authentication mechanisms from **default form login** to **JWT-based stateless authentication**.

This project was built step-by-step to understand how authentication and authorization work internally in Spring Security.

---

## Features Implemented

### 1) Default Spring Security Login Form

* Implemented Spring Security's **default HTML login page**
* Protected endpoints using authentication
* Understood how Spring automatically redirects unauthenticated users to login

---

### 2) Custom Unauthorized Response & Alerts

Added custom authentication handling with proper unauthorized responses using `AuthEntryPointJwt`.

Example response:

```json
{
  "status": 401,
  "error": "Unauthorized",
  "message": "Full authentication is required to access this resource"
}
```

---

### 3) In-Memory Authentication

Started with **in-memory authentication** to understand the basics.

Example users:

* `user1 / password1`
* `admin / adminPass`

Used:

* `UserDetails`
* `BCryptPasswordEncoder`

---

### 4) JDBC Authentication using JdbcUserDetailsManager

Migrated authentication from in-memory to **database-based authentication** using:

```java
JdbcUserDetailsManager
```

This allows Spring Security to validate users directly from database tables.

Used:

* `DataSource`
* `JdbcUserDetailsManager`
* `UserDetailsService`

---

### 5) Database Schema using Spring Security Official Schema

Used the **official Spring Security JDBC schema (`users.ddl`)** as reference.

Tables used:

```sql
create table users(username varchar_ignorecase(50) not null primary key,password varchar_ignorecase(500) not null,enabled boolean not null);
create table authorities (username varchar_ignorecase(50) not null,authority varchar_ignorecase(50) not null,constraint fk_authorities_users foreign key(username) references users(username));
create unique index ix_auth_username on authorities (username,authority);
```

Schema source:
Spring Security official `users.ddl`

---

### 6) JWT Token-Based Authentication

Implemented **JWT-based stateless authentication and authorization**.

Flow:

1. User sends `username` and `password`
2. Server validates credentials
3. JWT token is generated
4. Token is returned to user
5. User sends token in future requests
6. Server validates token and grants access

---

## Authentication Flow

```text
User Login Request
   ↓
Username + Password Validation
   ↓
JWT Token Generation
   ↓
Token Sent to Client
   ↓
Client sends token in Authorization Header
   ↓
Token Validation by AuthTokenFilter
   ↓
Access Granted
```

---

## API Flow

### Login Request

```json
{
  "username": "user1",
  "password": "password1"
}
```

### Login Response

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

### Protected API Request

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

---

## Technologies Used

* Java
* Spring Boot
* Spring Security
* JWT (JJWT)
* H2 / JDBC
* Maven
* Jackson Databind
* BCrypt Password Encoder

---

## Important Dependencies

### JWT Dependency

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt</artifactId>
    <version>0.9.1</version>
</dependency>
```

---

### Jackson Databind

```xml
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
</dependency>
```

This is important for:

* JSON request parsing
* response serialization
* token response mapping

---

## Project Structure

```text
src/main/java/com.phanimax.securitydemo
│
├── jwt
│   ├── AuthEntryPointJwt
│   ├── AuthTokenFilter
│   ├── JwtUtils
│   ├── LoginRequest
│   └── LoginResponse
│
├── GreetingsController
├── SecurityConfig
└── SecuritydemoApplication
```

---

## Learning Outcome

This project helped in understanding:

* Spring Security internals
* authentication vs authorization
* in-memory vs JDBC authentication
* stateless JWT authentication
* filter chain working
* password encoding
* token-based login flow

---

## Future Enhancements

* Role-based authorization
* refresh tokens
* user registration endpoint
* token expiration handling
* MySQL/PostgreSQL integration
* React frontend integration

---

## Author

**Phanindra Mekala**
