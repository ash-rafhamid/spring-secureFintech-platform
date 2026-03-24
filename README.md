# 🏦 Fintech Core: Security & Authentication API

This repository houses the foundational authentication and security layer for a scalable Fintech application. Built with Spring Boot 3 and Spring Security 6, it implements a stateless, token-driven architecture using JWTs and Role-Based Access Control (RBAC) backed by a Dockerized PostgreSQL database.

## 🚀 Tech Stack
* **Framework:** Spring Boot 3
* **Security:** Spring Security 6, JSON Web Tokens (JWT)
* **Database:** PostgreSQL (Dockerized)
* **ORM:** Spring Data JPA / Hibernate
* **Build Tool:** Maven

## ✨ Current Features (Phase 1: Auth Foundation)
* **Stateless Authentication:** Highly scalable, session-less JWT architecture.
* **Custom Security Filter Chain:** Intercepts and validates signatures before controller execution.
* **Role-Based Access Control (RBAC):** Tiered access management (`USER` vs `ADMIN` roles).
* **Password Cryptography:** BCrypt password hashing.
* **Secured Routing:** Public registration/login endpoints and heavily protected Admin lounges.

## 🗺️ Future Roadmap
* [ ] Integrate OAuth2 (Google Login)
* [ ] Implement Secure Token Blacklisting (Logout feature)
* [ ] Add User Wallets & Balance Tracking
* [ ] Build Transaction & Transfer Ledgers

## 🛠️ How to Run Locally

### 1. Start the Database
Ensure Docker is running, then spin up the PostgreSQL container:
\`\`\`bash
docker-compose up -d
\`\`\`

### 2. Build and Run the App
\`\`\`bash
mvn clean install
mvn spring-boot:run
\`\`\`

### 3. Test the Endpoints (via Postman)
1. **POST** `/api/v1/auth/register` - Create a new user.
2. **POST** `/api/v1/auth/login` - Authenticate and receive your JWT.
3. **GET** `/api/v1/admin/dashboard` - Pass the token as a `Bearer Token` to test RBAC.