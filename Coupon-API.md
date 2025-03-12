# **Coupon API**  

## **Description**  
The **Coupon API** manages discount coupons used for orders. It validates and applies discounts, tracks usage, and integrates with **Order API** to ensure coupons are applied correctly. It also interacts with **Notification API** to send alerts about new and expiring coupons.  

---

## **Endpoints**  

### **Coupon Management**  
- **POST /coupons/create** – Create a new coupon.  
- **GET /coupons/:id** – Retrieve coupon details by ID.  
- **GET /coupons/code/:code** – Get coupon details using the coupon code.  
- **GET /coupons** – List all available coupons.  
- **PUT /coupons/:id/update** – Update coupon details.  
- **PUT /coupons/:id/disable** – Disable a coupon.  

### **Coupon Usage**  
- **POST /coupons/:id/consume** – Mark a coupon as used in an order.  
- **GET /coupons/user/:userId** – Retrieve all coupons used by a specific user.  
- **GET /coupons/active** – List all active coupons.  
- **GET /coupons/expired** – List all expired coupons.  

---

## **UML Diagram**  

```mermaid
classDiagram
    %% Coupon API and related entities
    class CouponAPI {
        +POST /coupons/create : CouponDTO
        +GET /coupons/:id : CouponDTO
        +GET /coupons/code/:code : CouponDTO
        +GET /coupons : List~CouponDTO~
        +PUT /coupons/:id/update : CouponDTO
        +PUT /coupons/:id/disable : void
        +POST /coupons/:id/consume : void
        +GET /coupons/user/:userId : List~CouponDTO~
        +GET /coupons/active : List~CouponDTO~
        +GET /coupons/expired : List~CouponDTO~
    }

    class Coupons {
        + Long id
        + String code
        + String discountType
        + BigDecimal discountValue
        + BigDecimal minPurchase
        + Integer usageLimit
        + Integer timesUsed
        + Instant expiryDate
        + Boolean isActive
    }

    %% Coupon API connections to other APIs
    class GatewayAPI {
        +Routes requests to Coupon API
    }

    class OrderAPI {
        +Requests coupon validation
        +Applies coupons to orders
    }

    class NotificationAPI {
        +Sends coupon notifications
    }

    class UserAPI {
        +Tracks user-specific coupon usage
    }

    %% Relationships
    GatewayAPI --|> CouponAPI: routes requests
    OrderAPI --|> CouponAPI: validates coupons
    CouponAPI --|> NotificationAPI: triggers notifications
    CouponAPI --|> UserAPI: tracks usage

    CouponAPI -- Coupons: manages
```

---

## **ER Diagram**  

```mermaid
erDiagram
    COUPONS {
        BIGSERIAL coupon_id PK
        VARCHAR(20) coupon_code
        VARCHAR(20) discount_type
        NUMERIC discount_value
        NUMERIC min_purchase 
        INT usage_limit 
        INT times_used 
        TIMESTAMP expiry_date 
        BOOLEAN is_active 
    }
    
    COUPONS ||--o{ ORDERS : "applies to"
    COUPONS ||--o{ USERS : "used by"
```
