```mermaid
erDiagram
    USERS {
        int id PK
        varchar(50) first_name "required"
        varchar(100) last_name "required"
        varchar(100) email UK "required"
        varchar(100) password_hash "required"
        timestamp registered_at "required"
    }
    APARTMENTS {
        int id PK
        int owner_id FK "required"
        varchar(50) title "required"
        text description "required"
        decimal price_per_night "required"
        int max_guests "required"
        varchar(100) address "required"
        enum status
        "('active', 'inactive'), required"
        bool is_deleted "required, default=False"
        bool require_confirmation "required"
    }
    BOOKINGS {
        int id PK
        int guest_id FK "required"
        int apartment_id FK "required"
        date check_in_date "required"
        date check_out_date "required"
        decimal total_price "required"
        enum status
        "('pending', 'confirmed', 'cancelled'), required"
        timestamp expired_at
    }
    PAYMENTS {
        int id PK
        int booking_id FK "required"
        decimal amount "required"
        enum status "('pending', 'succeeded', 'failed', 'refunded'), required"
        enum payment_type "('payment', 'refund'), required"
        varchar(50) provider "required"
        varchar(255) provider_transaction_id UK
        varchar(255) payment_url
        timestamp created_at "required"
        timestamp paid_at
    }

    USERS ||..o{ BOOKINGS : makes
    USERS ||..o{ APARTMENTS : owns
    APARTMENTS ||..o{ BOOKINGS : has
    BOOKINGS ||..o{ PAYMENTS : has
```