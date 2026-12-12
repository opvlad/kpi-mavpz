```plantuml
@startuml


actor "User" as User


component "<i><<external>></i>\nGeocoding" as EGeo
EGeo -() "Geo API"


component "<i><<external>></i>\nPayment Processor" as EPay
EPay -() "Payment API"
' EPay -( "Payment Webhook"


component "<i><<external>></i>\nNotification" as ENotify
ENotify -() "Email API"


rectangle "Booking system" {
    rectangle "Booking Backend" {
        port "HTTP" as p1
        port "SQL" as p2


        package "Auth" {
            component "AuthRouter" as AR
            component "AuthService" as AS
            component "AuthRepository" as ARP
            AR ..> AS
            AS ..> ARP
            AR -() "Auth API"
            ARP --> p2
        }


        package "Users" {
            component "UserRouter" as UR
            component "UserService" as US
            component "UserRepository" as URP
            UR ..> US
            US ..> URP
            UR -() "Users API"
            URP --> p2
        }


        package "Apartments" {
            component "ApartmentRouter" as APR
            component "ApartmentService" as APS
            component "ApartmentRepository" as APRP
            APR ..> APS
            APS ..> APRP
            APR -() "Apartments API"
            APRP --> p2
        }


        package "Bookings" {
            component "BookingRouter" as BR
            component "BookingService" as BS
            component "BookingRepository" as BRP
            BR ..> BS
            BS ..> BRP
            BR -() "Bookings API"
            BRP --> p2
        }


        package "Payments" {
            component "PaymentRouter" as PR
            component "PaymentService" as PS
            component "PaymentRepository" as PRP
            PR ..> PS
            PS ..> PRP
            PR -() "Payments API"
            PRP --> p2
        }


        package "Celery" {
            component "GeoTask" as GT
            component "EmailTask" as ET
        }


        component "API Gateway" as AG
        p1 --> AG
        AG -( "Auth API"
        AG -( "Users API"
        AG -( "Apartments API"
        AG -( "Bookings API"
    }


    p1 -() "REST API"


    component "Web UI" as WUI
    User --> WUI
    WUI -( "REST API"


    database "Booking DB" as DB
    p2 --> DB
}


@enduml
```