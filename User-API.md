# **User API**  

## **Description**  
The **User API** handles user management, including registration, authentication, and profile management. It provides endpoints for user account creation, updates, password changes, and authentication services. The API integrates with **Bank API**, **Order API**, and **Notification API** for seamless user experience.  

## **Endpoints**  

### **User Management**  
- **POST /users/register** → Register a new user.  
- **POST /users/login** → Authenticate user credentials.  
- **GET /users/:id** → Retrieve user details by ID.  
- **PUT /users/:id/update** → Update user details.  
- **DELETE /users/:id** → Delete user account.  
- **PUT /users/:id/changePassword** → Update user password.  

---

## **UML Diagram**  

```mermaid
classDiagram
    %% User API and related entities
    class UserAPI {
        +POST /users/register : UserDTO
        +POST /users/login : AuthResponse
        +GET /users/:id : UserDTO
        +PUT /users/:id/update : UserDTO
        +DELETE /users/:id : void
        +PUT /users/:id/changePassword : void
    }
    
    class UserDTO {
        + Long id
        + String username
        + String firstName
        + String lastName
        + String phoneNumber
        + String address
        + String status
        + String email
        + String password
        + UserRole role
        + Instant createdAt
    }

    %% User API connections to other APIs
    class GatewayAPI {
        +Routes requests to User API
    }
    
    class BankAPI {
        +Creates accounts for users
    }
    
    class OrderAPI {
        +Retrieves user info for orders
    }
    
    class NotificationAPI {
        +Sends user notifications
    }
    
    %% Relationships
    GatewayAPI --|> UserAPI: routes requests
    UserAPI --|> BankAPI: requests account creation
    UserAPI --|> NotificationAPI: triggers notifications
    OrderAPI --|> UserAPI: retrieves user data
    
    UserAPI -- UserDTO: manages
```

---

## **ER Diagram**  

```mermaid
erDiagram
    USERS {
        BIGSERIAL user_id PK
        VARCHAR(100) username "UNIQUE"
        VARCHAR(255) email "UNIQUE"
        VARCHAR(255) password
        user_role role
        BOOLEAN is_active 
        TIMESTAMP created_at 
        TIMESTAMP updated_at 
    }
    
    USERS ||--o{ ORDERS : "places"
    USERS ||--o{ COUPONS : "redeems"
    USERS ||--o{ NOTIFICATIONS : "receives"
```
