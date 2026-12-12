```plantuml
@startuml


actor "User" as User


component "<i><<external>></i>\nGeocoding" as EGeo
EGeo -() "Geo API"


component "<i><<external>></i>\nPayment Processor" as EPay
EPay -() "Payment API"


component "<i><<external>></i>\nNotification" as ENotify
ENotify -() "Email API"


rectangle "Booking system" {
    rectangle "Booking Backend" {
        port "HTTP" as PAG

        port "SQL" as PSQL

        port "HTTP" as PGeo
        PGeo -( "Geo API"

        port "HTTP" as PEmail
        PEmail -( "Email API"

        port "HTTP" as PPay
        PPay -( "Payment API"

        port "Webhook" as PWebhook
        PWebhook -() "Webhook"
        EPay -( "Webhook"


        package "Auth" {
            component "AuthRouter" as AR
            component "AuthService" as AS
            component "AuthRepository" as ARP
            AR ..> AS
            AS ..> ARP
            AR -() "Auth API"
            ARP --> PSQL
        }


        package "Users" {
            component "UserRouter" as UR
            component "UserService" as US
            component "UserRepository" as URP
            UR ..> US
            US ..> URP
            UR -() "Users API"
            URP --> PSQL
        }


        package "Celery" {
            component "GeoTask" as GT
            component "EmailTask" as ET
            GT --> PGeo
            ET --> PEmail
            GT -() IGeo
            ET -() IEmail
        }


        package "Apartments" {
            component "ApartmentRouter" as APR
            component "ApartmentService" as APS
            component "ApartmentRepository" as APRP
            APR ..> APS
            APS ..> APRP
            APR -() "Apartments API"
            APS -( IGeo
            APRP --> PSQL
        }


        package "Payments" {
            component "PaymentRouter" as PR
            component "PaymentService" as PS
            component "PaymentRepository" as PRP
            PR ..> PS
            PS ..> PRP
            PR <-- PWebhook
            PS --> PPay
            PS -() IPayments
            PRP --> PSQL
        }


        package "Bookings" {
            component "BookingRouter" as BR
            component "BookingService" as BS
            component "BookingRepository" as BRP
            BR ..> BS
            BS ..> BRP
            BR -() "Bookings API"
            BS -( IPayments
            BS -( IEmail
            BRP --> PSQL
        }


        component "API Gateway" as AG
        PAG --> AG
        AG -( "Auth API"
        AG -( "Users API"
        AG -( "Apartments API"
        AG -( "Bookings API"
    }


    PAG -() "REST API"


    component "Web UI" as WUI
    User --> WUI
    WUI -( "REST API"


    database "Booking DB" as DB
    PSQL --> DB
}


@enduml
```