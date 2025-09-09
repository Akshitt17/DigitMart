# DigiMart - Secure and Scalable Digital Marketplace

DigiMart is a modern **digital product marketplace** built using a **microservices architecture** with **Spring Boot** (Java 17) for the backend and **React** for the frontend. The platform offers seamless product browsing, ordering, and payment functionalities, secured with JWT authentication and service discovery using **Eureka** and centralized request routing via an **API Gateway**.

---

## Features

- Distributed microservices backend built with Spring Boot and Java 17
- Frontend developed in React with responsive design
- RESTful APIs for communication between frontend and backend
- Service discovery and registration with Netflix Eureka
- API Gateway with Spring Cloud Gateway for routing, load balancing, and security
- JWT-based authentication and authorization
- Scalable architecture for product, order, payment, customer, and user management
- MySQL databases for persistent storage per microservice

---

## Architecture Overview


- Frontend runs on port `5173`
- Backend microservices run independently, register with Eureka server
- API Gateway acts as a single entry point to route requests to respective microservices
- Authentication handled centrally with JWT tokens

---

## Technology Stack

| Layer             | Technology                 |
|-------------------|----------------------------|
| Backend Framework | Spring Boot (Java 17)      |
| Frontend Framework| React.js                   |
| API Gateway       | Spring Cloud Gateway       |
| Service Discovery | Netflix Eureka             |
| Database          | MySQL                      |
| Authentication    | JWT (JSON Web Tokens)      |
| Build Tool        | Maven                      |
| Version Control   | Git / GitHub               |

---

## Getting Started

### Prerequisites

- Java 17 JDK
- Node.js (v14 or later) and npm/yarn
- MySQL Server (configured per microservice)
- Maven 3.x+

### Backend Setup

1. Clone the repository:

2. Configure each microservice’s `application.properties` or `application.yml` for MySQL database connection.

3. Run the Eureka Server:

4. Run API Gateway:

5. Start individual microservices (e.g., product, order, payment):


### Frontend Setup

1. Navigate to the frontend directory:

2. Install dependencies:

3. Start the React development server:

4. Access the app at `http://localhost:5173`

---

## Usage

- Register/login to access features
- Browse digital products and add to cart
- Place orders with secure payment handling
- View order history and profile management

---





