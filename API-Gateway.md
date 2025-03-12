# API Gateway

## Overview
The **API Gateway** acts as a central entry point for all client requests, routing them to appropriate microservices. It enhances security, performance, and scalability by managing authentication, load balancing, and caching.

## Features
- **Authentication & Authorization**: Ensures secure access to protected APIs.
- **Request Routing**: Routes client requests to the respective microservices.
- **Load Balancing**: Distributes traffic evenly to prevent server overload.
- **Caching**: Improves response time by storing frequently accessed data.
- **API Versioning**: Manages different API versions efficiently.
- **Request/Response Transformation**: Formats data as required by clients.
- **Rate Limiting**: Prevents abuse by limiting requests per user/IP.

## API Connections
The API Gateway connects with multiple microservices, including:
- **User API**: Manages user authentication and profile details.
- **Bank API**: Handles banking transactions and user accounts.
- **Order API**: Manages order processing and status updates.
- **Product API**: Provides product information.
- **Store API**: Manages store inventory and stock availability.
- **Coupon API**: Validates and applies coupon codes.
- **Notification API**: Sends alerts and notifications to users.

## Architecture Diagram
```mermaid
classDiagram
    %% API Gateway and connections
    class GatewayAPI {
        +Routes requests to appropriate microservice
        +Implements API Gateway pattern
        +Handles Authentication & Authorization
        +Manages Request Routing
        +Provides Load Balancing
        +Performs Caching
        +Supports API Versioning
        +Transforms Requests/Responses
        +Enforces Rate Limiting
    }
    
    %% Client Applications
    class ClientApplications {
        +Web application
        +Mobile application
        +Third-party integrations
    }
    
    %% Microservices
    class UserAPI {
        +User management endpoints
    }
    
    class BankAPI {
        +Banking and transaction endpoints
    }
    
    class OrderAPI {
        +Order management endpoints
    }
    
    class ProductAPI {
        +Product management endpoints
    }
    
    class StoreAPI {
        +Store and inventory endpoints
    }
    
    class CouponAPI {
        +Coupon management endpoints
    }
    
    class NotificationAPI {
        +Notification endpoints
    }
    
    %% Relationships
    ClientApplications --|> GatewayAPI: sends requests
    GatewayAPI --|> UserAPI: routes user requests
    GatewayAPI --|> BankAPI: routes banking requests
    GatewayAPI --|> OrderAPI: routes order requests
    GatewayAPI --|> ProductAPI: routes product requests
    GatewayAPI --|> StoreAPI: routes store requests
    GatewayAPI --|> CouponAPI: routes coupon requests
    GatewayAPI --|> NotificationAPI: routes notification requests
```
