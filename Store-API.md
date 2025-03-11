# Store API

## Description
The **Store API** is responsible for managing store-related operations, including creating, updating, and deleting stores. It provides endpoints to manage stock levels and track product consumption within stores. The API also integrates with external services such as the **Product API**, **Order API**, and **Notification API** to ensure seamless inventory management and order fulfillment.

## Endpoints
- **POST /stores**: Create a new store.
- **GET /stores/:id**: Retrieve store details by ID.
- **GET /stores**: List all stores.
- **PUT /stores/:id**: Update store details by ID.
- **DELETE /stores/:id**: Delete a store by ID.
- **GET /stores/:id/stock**: Get stock items for a store.
- **POST /stores/:id/stock**: Add stock to a store.
- **PUT /stores/:id/stock/:productId**: Update stock details for a product in a store.
- **GET /stores/:id/consumptions**: Retrieve consumption records for a store.
- **POST /stores/:id/consumptions**: Add a consumption record for a store.

## UML Diagram
```mermaid
classDiagram
    %% Store API and related entities
    class StoreAPI {
        +POST /stores : StoreDTO
        +GET /stores/:id : StoreDTO
        +GET /stores : List<StoreDTO>
        +PUT /stores/:id : StoreDTO
        +DELETE /stores/:id : void
        +GET /stores/:id/stock : List~StockDTO~
        +POST /stores/:id/stock : StockDTO
        +PUT /stores/:id/stock/:productId : StockDTO
        +GET /stores/:id/consumptions : List~ProductConsumptionDTO~
        +POST /stores/:id/consumptions : ProductConsumptionDTO
    }
    
    class Stores {
        + Long id
        + String name
        + String address
    }

    class Stock {
        + Long id
        + Long productId
        + Long storeId
        + Integer availableQuantity
        + Instant lastUpdated
    }
    
    class ProductConsumption {
        + Long id
        + Long productId
        + Long storeId
        + BigDecimal price
        + Long quantity
        + Instant date
    }
    
    %% Store API connections to other APIs
    class GatewayAPI {
        +Routes requests to Store API
    }
    
    class ProductAPI {
        +GET /api/products/ids : List~ProductResponse~
    }

    class ProductResponse {
        + Long id
        + String name
        + BigDecimal price
        + String description
        + String imageUrl
        + Instant createdAt
        + Instant updatedAt
    }
    
    class OrderAPI {
        +Checks product availability
        +Reserves products
    }
    
    class NotificationAPI {
        +Sends inventory alerts
    }
    
    %% Relationships
    GatewayAPI --|> StoreAPI: routes requests
    StoreAPI --|> ProductResponse: retrieves product details
    ProductResponse --|> ProductAPI: fetches from
    OrderAPI --|> StoreAPI: checks availability
    StoreAPI --|> NotificationAPI: triggers inventory alerts
    
    StoreAPI -- Stores: manages
    Stores "1" -- "*" Stock: contains
    Stores "1" -- "*" ProductConsumption: records
```

## ER Diagram
```mermaid
erDiagram
    STORES {
        BIGSERIAL store_id PK
        VARCHAR store_name "UNIQUE"
        VARCHAR store_address
    }
    
    STOCK {
        BIGSERIAL stock_id PK
        BIGINT product_id
        BIGINT store_id FK
        INT stock_available_quantity
        TIMESTAMP stock_last_updated
    }
    
    PRODUCT_CONSUMPTIONS {
        BIGSERIAL consumption_id PK
        BIGINT product_id
        BIGINT store_id FK
        NUMERIC product_price
        BIGINT consumption_quantity
        TIMESTAMP consumption_date
    }
    
    STORES ||--o{ STOCK : "has"
    STORES ||--o{ PRODUCT_CONSUMPTIONS : "has"
    STOCK }o--|| PRODUCT_CONSUMPTIONS : "tracks products"
```

