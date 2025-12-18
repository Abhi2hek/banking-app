# Banking Application

A simple *Spring Boot Banking Application* that provides REST APIs for managing bank accounts.  
This project follows a *layered architecture* using Controller, Service, Repository, DTO, Entity, and Mapper.

---

##  Features

- Create a new bank account
- Fetch account details by account number
- Deposit money into an account
- Withdraw money from an account
- RESTful APIs using Spring Boot
- Clean architecture with DTO and Mapper

---

##  Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- REST API
- Maven
- MySQL (or H2 – if used)
- IntelliJ IDEA

---

---

## API Endpoints

| Method | Endpoint                    | Description         |
|--------|-----------------------------|---------------------|
| POST   | /api/accounts               | Create new account  |
| GET    | /api/accounts/{id}          | Get account details |
| PUT    | /api/accounts/{id}/deposit  | Deposit money       |
| PUT    | /api/accounts/{id}/withdraw | Withdraw money      |



