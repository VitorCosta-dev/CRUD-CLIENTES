# Customer Management API

> RESTful API for customer management built with Spring Boot 3, MySQL, and advanced filtering with pagination.

---

## Tech Stack

| Layer        | Technology                              |
|--------------|-----------------------------------------|
| Framework    | Spring Boot 3.2 + Java 21               |
| Persistence  | Spring Data JPA + Hibernate             |
| Database     | MySQL 8                                 |
| Migrations   | Flyway                                  |
| Mapping      | MapStruct                               |
| Validation   | Bean Validation (Jakarta)               |
| Docs         | SpringDoc OpenAPI (Swagger UI)          |
| Tests        | JUnit 5 + Mockito + MockMvc             |
| Build        | Maven                                   |

---

## Features

- ✅ Full CRUD (Create, Read, Update, Delete)
- ✅ Advanced filtering — name, email, city, state, status (via JPA Criteria API / Specification)
- ✅ Pagination and sorting on all list endpoints
- ✅ Bean Validation with detailed error messages
- ✅ RFC 9457 Problem Details for standardized error responses
- ✅ Swagger UI for interactive API documentation
- ✅ Flyway database migrations
- ✅ Unit tests (Service layer) and Integration tests (Controller layer)

---

## Getting Started

### Prerequisites

- Java 21+
- Maven 3.9+
- MySQL 8+

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/seu-usuario/customer-crud.git
   cd customer-crud
   ```

2. **Configure the database**

   Create a MySQL database (or let Flyway create it automatically):
   ```sql
   CREATE DATABASE customer_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

3. **Set environment variables** (or edit `application.yml`)
   ```bash
   export DB_USERNAME=root
   export DB_PASSWORD=yourpassword
   ```

4. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

5. **Access Swagger UI**
   ```
   http://localhost:8080/swagger-ui.html
   ```

---

## API Reference

### Base URL
```
http://localhost:8080/api/v1
```

### Endpoints

| Method   | Endpoint               | Description                        |
|----------|------------------------|------------------------------------|
| `GET`    | `/customers`           | List customers (paginated + filter) |
| `GET`    | `/customers/{id}`      | Get customer by ID                 |
| `POST`   | `/customers`           | Create a new customer              |
| `PUT`    | `/customers/{id}`      | Update an existing customer        |
| `DELETE` | `/customers/{id}`      | Delete a customer                  |

### Filtering & Pagination

```
GET /api/v1/customers?name=ana&status=ACTIVE&city=São Paulo&page=0&size=10&sort=name,asc
```

**Filter parameters:**

| Parameter | Type            | Description              |
|-----------|-----------------|--------------------------|
| `name`    | `string`        | Partial match (LIKE)     |
| `email`   | `string`        | Partial match (LIKE)     |
| `city`    | `string`        | Partial match (LIKE)     |
| `state`   | `string`        | Exact match (UF, 2 chars)|
| `status`  | `ACTIVE` \| `INACTIVE` \| `BLOCKED` | Exact match |

**Pagination parameters:**

| Parameter | Default | Description                     |
|-----------|---------|---------------------------------|
| `page`    | `0`     | Page number (zero-based)        |
| `size`    | `10`    | Page size                       |
| `sort`    | `name,asc` | Field and direction          |

### Request Examples

**Create customer:**
```json
POST /api/v1/customers
{
  "name": "Maria Oliveira",
  "email": "maria@email.com",
  "phone": "(11) 91234-5678",
  "document": "123.456.789-01",
  "city": "São Paulo",
  "state": "SP"
}
```

**Response `201 Created`:**
```json
{
  "id": 1,
  "name": "Maria Oliveira",
  "email": "maria@email.com",
  "phone": "(11) 91234-5678",
  "document": "123.456.789-01",
  "status": "ACTIVE",
  "city": "São Paulo",
  "state": "SP",
  "createdAt": "2024-04-17T10:30:00",
  "updatedAt": "2024-04-17T10:30:00"
}
```

### Error Responses (RFC 9457 Problem Details)

```json
{
  "type": "https://api.customer-crud.com/errors/not-found",
  "title": "Customer Not Found",
  "status": 404,
  "detail": "Customer not found with id: 99",
  "timestamp": "2024-04-17T10:30:00Z"
}
```

```json
{
  "type": "https://api.customer-crud.com/errors/validation",
  "title": "Validation Failed",
  "status": 422,
  "detail": "One or more fields are invalid",
  "fieldErrors": {
    "email": "Invalid email format",
    "document": "Document is required"
  },
  "timestamp": "2024-04-17T10:30:00Z"
}
```

---

## Project Structure

```
src/
├── main/
│   ├── java/com/portfolio/customers/
│   │   ├── controller/        # REST controllers
│   │   ├── service/           # Business logic
│   │   ├── repository/        # Spring Data JPA repositories
│   │   ├── model/             # JPA entities and enums
│   │   ├── dto/               # Request/Response DTOs
│   │   ├── mapper/            # MapStruct mappers
│   │   ├── specification/     # JPA Specifications (dynamic filters)
│   │   └── exception/         # Custom exceptions + GlobalExceptionHandler
│   └── resources/
│       ├── db/migration/      # Flyway SQL migrations
│       └── application.yml
└── test/
    └── java/com/portfolio/customers/
        ├── CustomerServiceTest.java    # Unit tests
        └── CustomerControllerTest.java # Integration tests (MockMvc)
```

---

## Running Tests

```bash
mvn test
```

---

## License

MIT
