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

        port "HTTP" as PPay
        PPay -( "Payment API"

        port "Webhook" as PWebhook
        PWebhook -() "Webhook"
        EPay -( "Webhook"

        port "Queue" as PQ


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


        package "Apartments" {
            component "ApartmentRouter" as APR
            component "ApartmentService" as APS
            component "ApartmentRepository" as APRP
            APR ..> APS
            APS ..> APRP
            APR -() "Apartments API"
            APS ..> PQ : "Geo"
            APRP --> PSQL
        }


        package "Payments" {
            component "PaymentRouter" as PR
            component "PaymentService" as PS
            component "PaymentRepository" as PRP
            PR ..> PS
            PS ..> PRP
            PR <-- PWebhook
            PR -() "Payments API"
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
            BS ..> PQ : "Email"
            BRP --> PSQL
        }


        component "API Gateway" as AG
        PAG --> AG
        AG -( "Auth API"
        AG -( "Users API"
        AG -( "Apartments API"
        AG -( "Bookings API"
        AG -( "Payments API"
    }


    PAG -() "REST API"


    component "Web UI" as WUI
    User --> WUI
    WUI -( "REST API"


    database "Booking DB" as DB
    PSQL --> DB


    package "Celery" {
        component "GeoTask" as GT
        component "EmailTask" as ET
        GT -( "Geo API"
        ET -( "Email API"
        GT ..> DB : "SQL"
        ET ..> DB : "SQL"
    }


    queue "Queue" as Q
    PQ ..> Q : "Geo"
    PQ ..> Q : "Email"
    Q ..> GT : "Geo"
    Q ..> ET : "Email"
}


@enduml
```