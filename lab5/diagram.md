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
        component "API Gateway" as AG
        port "http" as p1
        p1 --> AG


        package "Auth" {
            component "AuthRouter" as AR
            component "AuthService" as AS
            component "AuthRepository" as ARP
            AR ..> AS
            AS ..> ARP
        }


        package "Users" {
            component "UserRouter" as UR
            component "UserService" as US
            component "UserRepository" as URP
            UR ..> US
            US ..> URP
        }


        package "Apartments" {
            component "ApartmentRouter" as APR
            component "ApartmentService" as APS
            component "ApartmentRepository" as APRP
            APR ..> APS
            APS ..> APRP
        }


        package "Bookings" {
            component "BookingRouter" as BR
            component "BookingService" as BS
            component "BookingRepository" as BRP
            BR ..> BS
            BS ..> BRP
        }


        package "Payments" {
            component "PaymentRouter" as PR
            component "PaymentService" as PS
            component "PaymentRepository" as PRP
            PR ..> PS
            PS ..> PRP
        }


        package "Celery" {
            component "GeoTask" as GT
            component "EmailTask" as ET
        }

    }


    p1 -() "REST API"


    component "Web UI" as WUI
    User --> WUI
    WUI -( "REST API"
}


@enduml
```