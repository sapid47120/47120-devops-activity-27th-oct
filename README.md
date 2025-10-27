# Online Bookstore - Microservices Architecture

A comprehensive online bookstore application built with microservices architecture, featuring independent services for user management and catalog operations.

## Architecture Overview

This project implements a microservices-based online bookstore with the following services:

### 1. User Service
- **Technology**: Node.js with Express
- **Database**: MySQL
- **Features**: User registration, authentication, profile management
- **Port**: 3001

### 2. Catalog Service
- **Technology**: Java Spring Boot
- **Database**: MongoDB
- **Features**: Book catalog management (CRUD operations)
- **Port**: 8080

## Project Structure

```
online-bookstore/
├── user-service/           # User management microservice
├── catalog-service/        # Book catalog microservice
├── docker-compose.yml      # Local development environment
├── .github/               # CI/CD pipeline configurations
└── docs/                  # Documentation
```

## Quick Start

### Prerequisites
- Docker and Docker Compose
- Node.js (for local development)
- Java 17+ (for local development)
- MySQL (for local development)
- MongoDB (for local development)

### Running with Docker Compose

1. Clone the repository
2. Run the entire stack:
   ```bash
   docker-compose up -d
   ```

3. Access the services:
   - User Service: http://localhost:3001
   - Catalog Service: http://localhost:8080

### API Documentation

#### User Service Endpoints
- `POST /api/users/register` - User registration
- `POST /api/users/login` - User login
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `POST /api/users/forgot-password` - Password reset

#### Catalog Service Endpoints
- `GET /api/books` - Get all books
- `GET /api/books/{id}` - Get book by ID
- `POST /api/books` - Create new book
- `PUT /api/books/{id}` - Update book
- `DELETE /api/books/{id}` - Delete book

## Development

Each microservice can be developed and deployed independently:

### User Service
```bash
cd user-service
npm install
npm run dev
```

### Catalog Service
```bash
cd catalog-service
./mvnw spring-boot:run
```

## CI/CD Pipeline

Each service has its own CI/CD pipeline that includes:
- Code build and testing
- Docker image creation
- Automated deployment
- Independent rollback capabilities

## Testing

Run tests for each service:
```bash
# User Service
cd user-service && npm test

# Catalog Service
cd catalog-service && ./mvnw test
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

MIT License
