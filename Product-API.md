# **Product API**  

## **Description**  
The **Product API** is responsible for managing product-related operations, including creating, updating, and deleting products. It provides endpoints to retrieve product details, search for products, and fetch product identifiers. This API integrates with external services such as the **Store API**, **Order API**, and **Notification API** to facilitate inventory management, order processing, and product updates.  

## **Endpoints**  

- **POST /products**: Create a new product.  
- **GET /products/:id**: Retrieve product details by ID.  
- **GET /products**: List all products.  
- **GET /products/search**: Search for products based on filters.  
- **PUT /products/:id**: Update product details by ID.  
- **DELETE /products/:id**: Delete a product by ID.  
- **GET /products/ids**: Retrieve a list of product IDs.  

---

## **UML Diagram**  

```mermaid
classDiagram
    %% Product API and related entities
    class ProductAPI {
        +POST /products : ProductDTO
        +GET /products/:id : ProductDTO
        +GET /products : List~ProductDTO~
        +GET /products/search : List~ProductDTO~
        +PUT /products/:id : ProductDTO
        +DELETE /products/:id : void
        +GET /products/ids : List~Long~
    }

    class ProductDTO {
        + Long id
        + String name
        + BigDecimal price
        + String description
        + String imageUrl
        + Instant createdAt
        + Instant updatedAt
    }

    %% Product API connections to other services
    class GatewayAPI {
        +Routes requests to Product API
    }

    class StoreAPI {
        +Fetches product details for inventory
    }

    class OrderAPI {
        +Retrieves product details for orders
    }

    class NotificationAPI {
        +Sends product update notifications
    }

    %% Store API connections to other APIs
    class GatewayAPI {
        +Routes requests to Store API
    }

    %% Relationships
    GatewayAPI --|> ProductAPI: routes requests
    StoreAPI --|> ProductAPI: fetches product details
    OrderAPI --|> ProductAPI: retrieves product info
    ProductAPI --|> NotificationAPI: triggers notifications
```

---

## **ER Diagram**  

```mermaid
erDiagram
    PRODUCTS {
        BIGSERIAL product_id PK
        VARCHAR product_name
        NUMERIC product_price
        TEXT description
        TEXT img_url
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }
```

---

## **Notes**  
- The **Product API** allows for **basic CRUD operations** on products.  
- Products are uniquely identified by `product_id` (BIGSERIAL).  
- **StoreAPI** uses this API to fetch product details for inventory management.  
- **OrderAPI** retrieves product information for order processing.  
- **NotificationAPI** triggers product update alerts when changes occur.  
