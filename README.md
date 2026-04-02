# 🏥 Hospital Management System (Spring Boot + JWT)

A simple and secure Hospital Management System API built using Spring Boot with JWT-based authentication and patient management.

---

## 🚀 Tech Stack

- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA
- MySQL / H2
- JWT (JSON Web Token)
- Maven
- Lombok

---

## 📁 Project Structure

com.example.hospital_management_system

├── controller  
│   ├── AuthController.java  
│   └── PatientController.java

├── entity  
│   ├── User.java  
│   ├── Patient.java  
│   └── Role.java

├── repository  
│   ├── UserRepository.java  
│   └── PatientRepository.java

├── service  
│   ├── UserService.java  
│   └── PatientService.java

├── config  
│   ├── SecurityConfig.java  
│   └── JwtFilter.java

├── utility  
│   └── JwtUtility.java

---

## 🔐 Features

- User Registration & Login
- JWT Authentication
- Stateless Security
- Protected APIs
- Patient CRUD Operations

---

## ⚙️ Setup & Run

### 1. Clone the project

git clone https://github.com/your-username/hospital-management-system.git  
cd hospital-management-system

---

### 2. Configure Database

Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/hospital_db  
spring.datasource.username=root  
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update  
spring.jpa.show-sql=true

---

### 3. Run the application

mvn spring-boot:run

---

## 🔑 API Endpoints

### Auth APIs

POST /auth/register

Request Body:
{
"email": "test@gmail.com",
"password": "1234"
}

---

POST /auth/login

Response:
JWT Token

---

### Patient APIs (Protected)

Add Header:
Authorization: Bearer <your_token>

POST /patients  
GET /patients  
GET /patients/{id}  
DELETE /patients/{id}

---

## 🔒 Security Flow

User Login → Generate JWT  
↓  
Client stores token  
↓  
Send token in Authorization header  
↓  
JwtFilter validates token  
↓  
Access granted

---

## 🧪 Testing

Use Postman or Thunder Client

---