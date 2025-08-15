# 🎬 Video Streaming Microservice Platform

A **scalable video streaming system** built using **Java Spring Boot microservices architecture**, designed to handle high concurrent users with dynamic routing, centralized configuration, and efficient inter-service communication.

---

## 🚀 Features

- **Microservices Architecture** – Modular services for catalog, streaming, API Gateway, configuration, and service registry.
- **Service Discovery & Load Balancing** – Powered by **Netflix Eureka** and `@LoadBalanced RestTemplate` for dynamic routing between services.
- **API Gateway** – Routes and secures all incoming requests.
- **Centralized Configuration** – **Spring Cloud Config Server** for externalized, centralized configuration management.
- **Database Integration** – **MySQL** stores and retrieves video metadata.
- **RESTful Communication** – Efficient inter-service communication for catalog and streaming.
- **Scalability** – Designed to handle high traffic and concurrent users.

---

## 🛠️ Tech Stack

| Layer                | Technologies                |
|----------------------|-----------------------------|
| **Backend**          | Java, Spring Boot, Spring Cloud |
| **Service Discovery**| Netflix Eureka               |
| **API Gateway**      | Spring Cloud Gateway         |
| **Config Management**| Spring Cloud Config          |
| **Database**         | MySQL                        |
| **Frontend**         | HTML, JavaScript             |

---

## 📂 Microservices Structure

- **`api-gateway/`** – Entry point for all client requests, routing to backend services.
- **`config-server/`** – Centralized configuration service.
- **`service-registry/`** – Eureka-based service discovery.
- **`movie-catalog-service/`** – Stores and retrieves metadata for videos.
- **`movie-streaming-service/`** – Handles video streaming functionality.
- **`Config-Properties/`** – Centralized configuration files.

---

## ⚙️ Setup & Installation

### Prerequisites
- Java 17+ (or your project version)
- Maven
- MySQL (running locally or remotely)

### Steps
```bash
# 1️⃣ Clone the repository
git clone https://github.com/anuragkrishna4/video-streaming-webapp.git
cd video-streaming-webapp

# 2️⃣ Configure MySQL
# Create a database and update credentials in the Config-Properties

# 3️⃣ Start Config Server
cd config-server
mvn spring-boot:run

# 4️⃣ Start Service Registry (Eureka)
cd service-registry
mvn spring-boot:run

# 5️⃣ Start API Gateway
cd api-gateway
mvn spring-boot:run

# 6️⃣ Start Catalog Service
cd movie-catalog-service
mvn spring-boot:run

# 7️⃣ Start Streaming Service
cd movie-streaming-service
mvn spring-boot:run

# 8️⃣ Open frontend
# Open webapp.html in your browser
