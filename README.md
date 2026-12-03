# E-Commerce Microservices Platform

An e-commerce application built as separate Spring Boot services with a React frontend.
Customers and retailers can sign up, verify their email and phone, sign in, reset their password and view their profile.
Products can be created, listed and searched.

## Structure

| Folder | What it is |
|---|---|
| `user/` | User service: sign up with email/phone verification codes, sign in, password reset, sign out, customer and retailer profiles. JWT tokens in HTTP-only cookies, BCrypt password hashing |
| `product/` | Product service: create products (single and batch), list products, get by id, search titles. Categories, projections, Flyway migrations |
| `order/` | Order service: scaffold, started from the product service structure (in progress) |
| `frontend/` | React app: sign up, sign in, password reset, customer and retailer pages |

## Tech stack

- Java 17, Spring Boot 3, Spring Data JPA (Hibernate), Spring Security (BCrypt)
- MySQL with Flyway migrations
- JWT (jjwt) for sign up, sign in and reset flows
- JavaMail for email codes; Twilio integration for SMS (optional)
- React 18, React Router, Axios

## Configuration

No secrets are stored in this repository. Each service reads its settings from environment variables.
See `.env.example` for the full list and set them in your shell or IDE run configuration.

## Running locally

Prerequisites: Java 17, Maven (or the included `mvnw`), MySQL 8, Node.js 18+.

1. Create a MySQL database for each service and set the environment variables from `.env.example`.
2. Start a service:
   ```
   cd user
   ./mvnw spring-boot:run
   ```
   All services default to port 8080. To run them side by side, start the others on different ports, for example
   `./mvnw spring-boot:run -Dspring-boot.run.arguments=--server.port=8081`.
3. Start the frontend (it calls the user service on http://localhost:8080):
   ```
   cd frontend
   npm install
   npm start
   ```

## Main API endpoints

User service
- `POST /signUp`, `POST /signUp/sendVerificationCode`, `POST /signUp/verifyCode`, `POST /signUp/register`
- `POST /signIn`, `POST /signIn/passwordreset`, `POST /signIn/sendCode`, `POST /signIn/verifycode`, `POST /signIn/changePassword`
- `GET /customer/profile`, `GET /retailer/profile`, `POST /customer/signout`, `POST /retailer/signout`

Product service
- `GET /products`, `GET /products/{id}`, `GET /products/title`
- `POST /products`, `POST /products/batch`
