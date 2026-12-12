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
    }


    p1 -() "REST API"


    component "Web UI" as WUI
    User --> WUI
    WUI -( "REST API"
}


@enduml
```