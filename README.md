# E-Commerce Microservices Backend

This is a personal project built for learning Microservices architecture. It is not affiliated with any company or client.

## About The Project
A backend e-commerce application built using Java and Spring Boot with Microservices architecture. The project is divided into independent services for better scalability and maintainability.

## Tech Stack
- Java 17
- Spring Boot
- Spring Cloud Gateway
- Netflix Eureka Server
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Docker
- Postman
- Swagger

## Microservices
- **User Service** - Handles user registration and user management
- **Product Service** - Handles product catalog and product details
- **Admin Service** - Handles admin operations
- **Eureka Server** - Service registration and discovery
- **API Gateway** - Centralized routing for all microservices using Spring Cloud Gateway

## Features
- RESTful APIs with CRUD operations
- Service discovery using Netflix Eureka
- API routing using Spring Cloud Gateway
- Layered architecture (Controller, Service, Repository)
- Database integration with MySQL using Spring Data JPA
- API testing and documentation using Postman and Swagger
- Containerization using Docker

## How To Run
1. Clone the repository
2. Start MySQL and create the required databases
3. Update database configuration in application.properties
4. Start Eureka Server first
5. Start API Gateway
6. Start User, Product, and Admin services
7. Test APIs using Postman
   
## Author
Aditya Sonawane
Java Backend Developer
