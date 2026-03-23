## Spring Boot REST API with JDBC Security (MySQL Database Authentication)
This Spring Boot project demonstrates a REST API secured using Spring Security with JDBC Authentication.
User credentials and roles are stored in a MySQL database, and Spring Security's JdbcUserDetailsManager handles authentication and authorization.

## Database Structure for Authentication
1. users table

| Column   | Type    | Description                      |
| -------- | ------- | -------------------------------- |

| username | VARCHAR | Primary key                      |

| password | VARCHAR | Encrypted or `{noop}` plain text |

| enabled  | TINYINT | 1 = active                       |

2. authorities table

| Column    | Type    | Description                     |
| --------- | ------- | ------------------------------- |

| username  | VARCHAR | Foreign key referencing `users` |

| authority | VARCHAR | Role name (e.g., ROLE_EMPLOYEE) |

## Role-Based Endpoint Access (RBAC)

| HTTP Method | Endpoint            | Required Role |
| ----------- | ------------------- | ------------- |

| GET         | `/api/employees`    | EMPLOYEE      |

| POST        | `/api/employees`    | MANAGER       |

| PUT         | `/api/employees/**` | MANAGER       |

| DELETE      | `/api/employees/**` | ADMIN         |

## How to Run the Project

Clone the Repository
Start MySQL & Create Tables
Run with Maven

## Test the Endpoints (Postman / Browser)

GET (for EMPLOYEE role)
GET http://localhost:8080/api/employees

POST request (MANAGER allowed)
POST http://localhost:8080/api/employees

DELETE (ADMIN only)
DELETE http://localhost:8080/api/employees/1

## Author

Lavanya Jalla

