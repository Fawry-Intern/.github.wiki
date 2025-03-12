# Home

## Introduction
Our e-commerce platform is designed with a **single merchant model**, where a single vendor manages all products, inventory, and order fulfillment. This architecture ensures seamless **order processing, optimized inventory tracking, secure payment handling, and efficient customer interactions**. The **admin** holds full control over the system, allowing for centralized management and streamlined business operations.

To achieve high performance and scalability, our platform follows a **microservices architecture**, ensuring modularity and maintainability.

---

## Tech Stack
Our platform is built using modern technologies to ensure **scalability, efficiency, and maintainability**:

**Backend**: Spring Boot (Microservices Architecture)  
**Frontend**: Angular (Dynamic & Responsive UI)  
**Database**: PostgreSQL (Relational DB) + Liquibase (DB Versioning)  
**Containerization & Deployment**: Docker & Kubernetes  
**Messaging & Event Streaming**: RabbitMQ / Kafka  

---

## APIs Used
Our system is composed of multiple microservices, each handling specific functionalities:

- **Gateway API**: Manages request routing, authentication, and load balancing.
- **Store API**: Handles product listings, categories, and inventory updates.
- **Shipping API**: Manages shipping methods, tracking, and logistics.
- **Notification API**: Sends order updates, promotional messages, and alerts.
- **User API**: Handles user authentication, profiles, and permissions.
- **Product API**: Manages product details, availability, and pricing.
- **Bank API**: Handles payment processing and financial transactions.
- **Coupon API**: Manages discount codes and promotional offers.
- **Order API**: Processes orders, payments, and returns.
- **Eureka Server**: Service discovery for microservices communication.

---

## Documentation
- [[API Documentations](https://chatgpt.com/c/API-Documentations)](API-Documentations)
- [[Contribution Guide](https://chatgpt.com/c/Contribution-Guide)](Contribution-Guide)