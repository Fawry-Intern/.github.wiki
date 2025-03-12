# **Order API**  

## **Description**  
The **Order API** handles the creation, management, and tracking of orders. It integrates with **Product API**, **Store API**, **User API**, and **Bank API** to validate stock, process payments, and notify users of order status changes.  

## **Endpoints**  

### **Order Management**  
- **POST /orders/create** – Create a new order.  
- **GET /orders/:id** – Retrieve order details by ID.  
- **GET /orders/user/:userId** – Fetch all orders placed by a specific user.  
- **PUT /orders/:id/update** – Update order details.  
- **PUT /orders/:id/cancel** – Cancel an order.  

### **Order Items Management**  
- **GET /orders/:id/items** – Retrieve all items in an order.  
- **POST /orders/:id/items** – Add an item to an order.  
- **DELETE /orders/:id/items/:itemId** – Remove an item from an order.  

### **Product-Based Endpoints**  
- **GET /orders/product/:productId** – Retrieve all orders containing a specific product.  

### **Store-Based Endpoints**  
- **GET /orders/store/:storeId** – Retrieve all orders from a specific store.  

---

## **UML Diagram**  

```mermaid
classDiagram
    %% Order API and related entities
    class OrderAPI {
        +POST /orders/create : OrderDTO
        +GET /orders/:id : OrderDTO
        +GET /orders/user/:userId : List~OrderDTO~
        +PUT /orders/:id/update : OrderDTO
        +PUT /orders/:id/cancel : void
        +GET /orders/:id/items : List~OrderItemDTO~
        +POST /orders/:id/items : OrderItemDTO
        +DELETE /orders/:id/items/:itemId : void
        +GET /orders/product/:productId : List~OrderDTO~
        +GET /orders/store/:storeId : List~OrderDTO~
    }

    class Orders {
        + Long id
        + BigDecimal amount
        + Integer couponCode
        + Instant createdAt
    }

    class OrderItems {
        + Long id
        + Long productId
        + Long orderId
        + Integer quantity
        + BigDecimal price
    }

    %% Order API connections to other APIs
    class GatewayAPI {
        +Routes requests to Order API
    }

    class UserAPI {
        +Provides user data
    }

    class ProductAPI {
        +Provides product information
    }

    class StoreAPI {
        +Checks inventory availability
    }

    class CouponAPI {
        +Validates and applies coupons
    }

    class BankAPI {
        +Processes payments
    }

    class NotificationAPI {
        +Sends order confirmations
        +Notifies about order status changes
    }

    %% Relationships
    GatewayAPI --|> OrderAPI: routes requests
    OrderAPI --|> UserAPI: retrieves user data
    OrderAPI --|> ProductAPI: retrieves product data
    OrderAPI --|> StoreAPI: checks inventory
    OrderAPI --|> CouponAPI: applies discounts
    OrderAPI --|> BankAPI: processes payment
    OrderAPI --|> NotificationAPI: triggers notifications

    OrderAPI -- Orders: manages
    Orders "1" -- "*" OrderItems: contains
```

---

## **ER Diagram**  

```mermaid
erDiagram
    ORDERS {
        BIGSERIAL order_id PK
        NUMERIC order_amount
        INT coupon_code
        TIMESTAMP created_at
    }
    
    ORDER_ITEMS {
        BIGSERIAL order_item_id PK
        BIGINT product_id 
        BIGINT order_id "FK"
        INT quantity 
        NUMERIC price 
    }
    
    ORDERS ||--o{ ORDER_ITEMS : "contains"
```
