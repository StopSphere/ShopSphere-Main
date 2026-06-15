
<div align="center">

# 🛒 ShopSphere
### Production-Style Distributed E-Commerce Microservices Platform

[![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.6-brightgreen?logo=springboot)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Eureka-6DB33F?logo=spring)](https://spring.io/projects/spring-cloud)
[![Kafka](https://img.shields.io/badge/Apache%20Kafka-Event%20Driven-231F20?logo=apachekafka)](https://kafka.apache.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

A microservices-based e-commerce backend demonstrating real-world distributed systems engineering — service discovery, event-driven communication, distributed transactions (Saga pattern), concurrency control, JWT security, and containerized deployment.

</div>

---

## 📦 Repositories

This organization is split into independently deployable services. Each service has its own repo, README, and database.

| Service | Repo | Description |
|---|---|---|
| 🔍 Discovery Server | [discovery-server](https://github.com/StopSphere/discovery-service) | Eureka service registry |
| 🚪 API Gateway | [api-gateway](https://github.com/StopSphere/api-gateway) | Centralized routing & entry point |
| 👤 User Service | [user-service](https://github.com/StopSphere/user-services) | Auth, JWT, RBAC, **+ shared docker-compose.yml** |
| 📦 Product Service | [product-service](https://github.com/StopSphere/product_service) | Product catalog, search, pagination |
| 🏷️ Inventory Service | [inventory-service](https://github.com/StopSphere/Inventory-service) | Stock reservation, pessimistic locking, idempotency |
| 🧾 Order Service | [order-service](https://github.com/StopSphere/order_services) | Order lifecycle, Saga orchestration |
| 💳 Payment Service | [payment-service](https://github.com/StopSphere/Payment_Service) | Payment simulation, Kafka events |

> ⚙️ **Run everything together:** clone the [`user-service`](#) repo — it contains the org-level `docker-compose.yml` that spins up MySQL, Kafka, Eureka, and all 7 microservices on the shared `shopsphere-network` (need to clone all service but for docker compose just run the dockercompose that are present in user service alone .(just u need to ccreat  a jar file).
>
> ```bash
> docker compose up -d
> ```

---

## 🚀 Project Overview

ShopSphere implements a complete e-commerce order flow across multiple Spring Boot microservices that communicate via REST (sync) and Kafka (async), coordinated through a **Choreography-based Saga pattern**.

**Core concepts demonstrated:**[MY Learnings]
- Service discovery & centralized API gateway
- JWT authentication + Role-Based Access Control (RBAC)
- Event-driven communication with Apache Kafka
- Distributed transactions via Saga + compensation flows
- Inventory concurrency control (pessimistic locking)
- Idempotent Kafka consumers + Dead Letter Topics
- Dockerized multi-service deployment
- Swagger/OpenAPI docs across all services
- Load & concurrency testing with Apache JMeter

---

## 🏗️ Architecture Diagram

![Architecture Diagram](doc/architecture-diagram.png)

---

## 🌐 Eureka Service Discovery

All services register here on startup.

![Eureka Dashboard](doc/eureka-dashboard.png)

---

## 🧩 Microservices Breakdown

| Service | Responsibility | Port |
|---|---|---|
| Discovery Server | Service registry (Eureka) | 8761 |
| API Gateway | Request routing, single entry point | 8083 |
| User Service | User mgmt, JWT issuance, RBAC | 8080 |
| Product Service | Product catalog CRUD & search | 8081 |
| Order Service | Order lifecycle, Saga orchestration | 8082 |
| Inventory Service | Stock reservation & concurrency control | 8084 |
| Payment Service | Payment simulation & event publishing | 8085 |

---

## 🔄 Order Saga — Event-Driven Workflow

**Happy Path:**
```
Client → API Gateway → Order Service
   → Kafka [order-created] → Inventory Service
   → Kafka [inventory-reserved] → Payment Service
   → Kafka [payment-success] → Order Service
   → Order CONFIRMED 
```

**Compensation Paths:**
```
Inventory check fails → Kafka [inventory-failed] → Order CANCELLED ❌

Payment fails → Kafka [payment-failed] + [inventory-release]
              → Stock restored → Order CANCELLED ❌
```

---

## 🔐 Authentication Flow

1. User logs in via `user-service` → receives JWT
2. Client sends JWT as `Authorization: Bearer <token>`
3. API Gateway routes the request downstream
4. Each protected endpoint validates the JWT before processing

---

## 📖 Swagger Documentation

| Service | Swagger UI |
|---|---|
| User Service | `http://localhost:8080/swagger-ui/index.html` |
| Product Service | `http://localhost:8081/swagger-ui/index.html` |
| Order Service | `http://localhost:8082/swagger-ui/index.html` |
| Inventory Service | `http://localhost:8084/swagger-ui/index.html` |

### User Service
![User Service Swagger](doc/swagger-user-service.png)

### Product Service
![Product Service Swagger](doc/swagger-product-service.png)

### Order Service
![Order Service Swagger](doc/swagger-order-service.png)

### Inventory Service
![Inventory Service Swagger](doc/swagger-inventory-service.png)

---

## ⚙️ Tech Stack

| Layer | Technologies |
|---|---|
| **Language / Framework** | Java 21, Spring Boot, Spring Cloud Gateway, Eureka |
| **Persistence** | Spring Data JPA, MySQL 8 |
| **Messaging** | Apache Kafka |
| **Security** | Spring Security, JWT, RBAC, BCrypt |
| **Docs** | Springdoc OpenAPI (Swagger) |
| **Testing** | JUnit 5, Mockito, Apache JMeter |
| **DevOps** | Docker, Docker Compose |
| **Mapping** | MapStruct |

---

## 🧪 Testing & Validation

Load & concurrency testing performed with **Apache JMeter** to validate the full Saga flow under concurrent load:

- ✅ 0% error rate under concurrent order creation
- ✅ No inventory overselling — pessimistic locking holds under load
- ✅ No negative stock generated
- ✅ Saga compensation flow (payment failure → stock restore → order cancel) verified end-to-end
![jmeter testing](doc/jmeterresult.png)
---



## Author

**Monu Dhakad**
Backend Developer  | Java · Spring Boot · Microservices · Distributed Systems

[GitHub](https://github.com/monudhakad1)
