
ER Diagram
```mermaid
erDiagram
    order_shipments {
        BIGSERIAL shipment_id PK
        BIGINT order_id FK
        BIGINT governorate_id FK
        BIGINT city_id FK
        VARCHAR customer_address
        BIGINT delivery_person_id FK
        VARCHAR tracking_token 
        VARCHAR confirmation_code 
        SHIPPING_STATUS status
        TIMESTAMP delivered_at
        TIMESTAMP created_at 
        TIMESTAMP updated_at 
    }

    delivery_persons {
        BIGSERIAL person_id PK
        VARCHAR name 
        VARCHAR email UNIQUE 
        VARCHAR phone_number UNIQUE 
        BOOLEAN is_active DEFAULT TRUE
        TIMESTAMP created_at DEFAULT now()
        TIMESTAMP updated_at DEFAULT now()
    }
    
    delivery_person_work_areas {
        BIGSERIAL work_area_id PK
        BIGINT delivery_person_id FK
        BIGINT governorate_id FK
        BIGINT city_id FK
        JSONB work_days
        TIMESTAMP created_at 
        TIMESTAMP updated_at 
    }

    delivery_persons ||--o{ order_shipments : delivers
    delivery_persons ||--o{ delivery_person_work_areas : works_in

```
