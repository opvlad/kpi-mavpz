# Діаграма компонентів для Booking


## Вимоги до виконання
- Синтаксис PlantUML


## Компоненти

### Користувач
- Використовує Web UI

### External API Geoapify
- Реалізує інтерфейс Geo API

### External API Payment Processor
- Реалізує інтерфейс Payment API
- Використовує Payment Webhook

### Booking System

#### Web UI
- Використовує інтерфейс REST API

#### Booking Backend

##### Auth
- AuthRouter ->
- AuthService ->
- AuthRepository

##### Users
- UserRouter ->
- UserService ->
- UserRepository

##### Apartments
- ApartmentRouter ->
- AartmentService ->
- ApartmentRepository

##### Bookings
- BookingRouter ->
- BookingService ->
- BookingRepository


### 


## Критерії прийняття
