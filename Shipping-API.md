## Description
The **Shipping API** handles the management of order shipments, including creating shipments, tracking them, updating their statuses, and managing delivery personnel. It provides endpoints for assigning delivery personnel, confirming deliveries, and handling shipment cancellations.

## **Endpoints**  

### **Order Shipments**  
- **POST /order-shipments**: Create a new shipment record. 
- **GET /order-shipments**: List all shipments. 
- **GET /order-shipments/:shipment_id**: Retrieve shipment details by ID. 
- **GET /order-shipments/track/:order_id/:tracking_token**: Track a shipment using order ID and tracking token.

---

### **Shipment Management**  
- **PATCH /order-shipments/:shipment_id/status**: Update shipment status (e.g., "shipped", "delivered").
- **GET /order-shipments/:shipment_id/status**: Retrieve the current status of a shipment.
- **POST /order-shipments/:shipment_id/cancel**: Request shipment cancellation if eligible.
- **POST /order-shipments/:shipment_id/assign**: Assign a delivery person to a shipment.
- **POST /order-shipments/:shipment_id/confirm-delivery**: Validate the delivery confirmation code and mark the shipment as delivered.
- **GET /order-shipments/:shipment_id/delivery-person**: Retrieve delivery person information for a shipment.

---

### **Delivery Persons**  
- **GET /delivery-persons**: List all active delivery personnel.
- **GET /delivery-persons/available**: Retrieve a list of available delivery personnel.
- **GET /delivery-persons/:person_id/shipments**: Retrieve all shipments assigned to a specific delivery person.

---

# ER Diagram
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

---
# UML Diagram

```mermaid
classDiagram
%% Shipping API and related entities
class ShippingAPI {
    +POST /order-shipments : OrderShipment
    +GET /order-shipments : List<OrderShipment>
    +GET /order-shipments/:shipment_id : OrderShipment
    +GET /order-shipments/track/:order_id/:tracking_token : OrderShipment
    +PATCH /order-shipments/:shipment_id/status : ShipmentStatus
    +GET /order-shipments/:shipment_id/status : ShipmentStatus
    +POST /order-shipments/:shipment_id/cancel : void
    +POST /order-shipments/:shipment_id/assign : DeliveryPerson
    +POST /order-shipments/:shipment_id/confirm-delivery : void
    +GET /order-shipments/:shipment_id/delivery-person : DeliveryPerson
    +GET /delivery-persons : List<DeliveryPerson>
    +GET /delivery-persons/available : List<DeliveryPerson>
    +GET /delivery-persons/:person_id/shipments : List<OrderShipment>
}

%% Order Shipment Entity
class OrderShipment {
    + Long shipmentId
    + Long orderId
    + Long governorateId
    + Long cityId
    + String customerAddress
    + DeliveryPerson deliveryPerson
    + String trackingToken
    + String confirmationCode
    + ShipmentStatus status
    + LocalDate expectedDeliveryDate
    + LocalDateTime deliveredAt
    + LocalDateTime createdAt
    + LocalDateTime updatedAt
}

%% Shipment Status Enum
class ShipmentStatus {
    <<enumeration>>
    ORDER_RECEIVED
    PROCESSING_ORDER
    ORDER_SHIPPED
    ORDER_DELIVERED
    ORDER_CANCELLED
}

%% Delivery Person Entity
class DeliveryPerson {
    + Long personId
    + String name
    + String email
    + String phoneNumber
    + Boolean isActive
    + LocalDateTime createdAt
    + LocalDateTime updatedAt
}

%% Delivery Person Work Area
class DeliveryPersonWorkArea {
    + Long workAreaId
    + DeliveryPerson deliveryPerson
    + Long governorateId
    + Long cityId
    + Set<DayOfWeek> workDays
    + LocalDateTime createdAt
    + LocalDateTime updatedAt
}

%% Day of Week Enum
class DayOfWeek {
    <<enumeration>>
    MONDAY
    TUESDAY
    WEDNESDAY
    THURSDAY
    FRIDAY
    SATURDAY
    SUNDAY
}

%% Gateway API
class GatewayAPI {
    +Routes requests to ShippingAPI
}

%% Notification API
class NotificationAPI {
   +sendNotification
}

%% Relationships
GatewayAPI --|> ShippingAPI : routes requests
ShippingAPI --> NotificationAPI : triggers notifications
DeliveryPerson "1" --> "0..*" OrderShipment : delivers
DeliveryPerson "1" --> "0..*" DeliveryPersonWorkArea : works_in
DeliveryPersonWorkArea --> "1..7" DayOfWeek : work_days
OrderShipment --> ShipmentStatus : has_status
ShippingAPI --> OrderShipment : manages
ShippingAPI --> DeliveryPerson : interacts with

```
