```plantuml
@startuml


actor "User" as User


component "Geocoding" <<external>> as EGeo
EGeo -() "Geo API"


component "Payment Processor" <<external>> as EPay
EPay -() "Payment API"


component "Notification" <<external>> as ENotify
ENotify -() "Email API"


rectangle "Booking system" {
    rectangle "Booking Backend" {
        port "HTTP in" as PAG

        port "SQL out" as PSQL

        port "Payments out" as PPay
        PPay -( "Payment API"

        port "Webhook in" as PWebhook
        PWebhook -() "Webhook"
        EPay -( "Webhook"

        port "Queue" as PQ


        package "Users" {
            component "UserRouter" as UR
            component "UserService" as US
            component "UserRepository" as URP
            UR ..> US
            US ..> URP
            UR -() "Users API"
            URP --> PSQL
        }


        package "Auth" {
            component "AuthRouter" as AR
            component "AuthService" as AS
            component "AuthRepository" as ARP
            AR ..> AS
            AS ..> ARP
            AS ..>  URP 
            AR -() "Auth API"
            ARP --> PSQL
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