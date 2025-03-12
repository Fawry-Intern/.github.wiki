# **Bank API**  

## **Description**  
The **Bank API** manages user bank accounts, transactions, and payment processing. It supports account creation, deposits, withdrawals, and transaction tracking while integrating with the **User API**, **Order API**, and **Notification API** for a seamless experience.  

---

## **Endpoints**  

### **Account Management**  
- **POST /bank/accounts/create** → Create a new bank account.  
- **POST /bank/accounts/login** → Authenticate bank account access.  
- **GET /bank/accounts/:id** → Retrieve account details by ID.  

### **Transactions**  
- **POST /bank/accounts/:id/deposit** → Deposit money into the account.  
- **POST /bank/accounts/:id/withdraw** → Withdraw funds from the account.  
- **GET /bank/accounts/:id/transactions** → Retrieve transaction history.  

---

## **UML Diagram**  

```mermaid
classDiagram
    %% Bank API and related entities
    class BankAPI {
        +POST /bank/accounts/create : AccountDTO
        +POST /bank/accounts/login : AuthResponse
        +GET /bank/accounts/:id : AccountDTO
        +POST /bank/accounts/:id/deposit : TransactionDTO
        +POST /bank/accounts/:id/withdraw : TransactionDTO
        +GET /bank/accounts/:id/transactions : List<TransactionDTO>
    }
    
    class AccountDTO {
        + Long id
        + String cardNumber
        + String cvv
        + BigDecimal balance
        + AccountStatus status
        + Instant createdAt
        + Long userId
    }

    class TransactionDTO {
        + Long id
        + TransactionType type
        + BigDecimal amount
        + String note
        + Instant createdAt
        + Long accountId
    }

    %% Bank API connections to other APIs
    class GatewayAPI {
        +Routes requests to Bank API
    }
    
    class UserAPI {
        +Provides user data for accounts
    }
    
    class OrderAPI {
        +Processes order payments
    }
    
    class NotificationAPI {
        +Sends transaction notifications
    }
    
    %% Relationships
    GatewayAPI --|> BankAPI: routes requests
    UserAPI --|> BankAPI: provides user data
    OrderAPI --|> BankAPI: requests payment processing
    BankAPI --|> NotificationAPI: triggers transaction alerts
    
    BankAPI -- AccountDTO: manages
    AccountDTO "1" -- "*" TransactionDTO: records
```

---

## **ER Diagram**  

```mermaid
erDiagram
    USERS {
        BIGSERIAL user_id PK
        VARCHAR username UNIQUE
        VARCHAR email UNIQUE
        VARCHAR password
        ENUM role
        ENUM status DEFAULT_ACTIVE
        VARCHAR phone_number
        TEXT user_address
        TIMESTAMP created_at DEFAULT_CURRENT_TIMESTAMP
    }

    ACCOUNTS {
        BIGSERIAL account_id PK
        VARCHAR card_number UNIQUE
        VARCHAR cvv
        NUMERIC balance CHECK_BALANCE
        ENUM account_status DEFAULT_ACTIVE
        TIMESTAMP created_at DEFAULT_CURRENT_TIMESTAMP
        BIGINT user_id FK
    }

    TRANSACTIONS {
        BIGSERIAL transaction_id PK
        ENUM transaction_type
        NUMERIC transaction_amount CHECK_AMOUNT
        TEXT transaction_note
        TIMESTAMP created_at DEFAULT_CURRENT_TIMESTAMP
        BIGINT account_id FK
    }

    USERS ||--o{ ACCOUNTS : "owns"
    ACCOUNTS ||--o{ TRANSACTIONS : "records"
```
