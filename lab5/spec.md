# Діаграма компонентів для Booking


## Вимоги до виконання
- Синтаксис PlantUML


## Компоненти

### Користувач
- Використовує Web UI

### External API Geo
- Реалізує інтерфейс Geo API

### External API Payment Processor
- Реалізує інтерфейс Payment API
- Використовує Payment Webhook

### External API Notification
- Реалізує інтерфейс Email API

### Booking System

#### Web UI
- Використовує інтерфейс REST API

#### Booking Backend

##### API Gateway
- Використовує інтерфейси всі роутерів
- Отримує запити через HTTP порт

##### Auth
- AuthRouter
- AuthService
- AuthRepository

##### Users
- UserRouter
- UserService
- UserRepository

##### Apartments
- ApartmentRouter
- ApartmentService
- ApartmentRepository
- Використовує IGeo

##### Bookings
- BookingRouter
- BookingService
- BookingRepository
- Використовує IPayments
- Використовує IEmail

##### Payments
- PaymentRouter
- PaymentService
- PaymentRepository
- PaymentService реалізує IPayments
- PaymentRouter реалізує Payment Webhook

##### Celery
- GeoTask
- EmailTask
- Реалізує інтерфейси IGeo, INotify
- Використовує Geo API, Email API

#### Database
- Кожен репозиторій взаємодіє з спільною БД через порт

## Вимоги до компонентів
- Роутер залежний від сервісу, сервіс залежний від репозиторію
- Backend виконує всі комунікації через порти
- Від портів назовні йде реалізація/використання інтерфейсу
- Кожен роутер (крім PaymentRouter) реалізує інтерфейс свого апі


## Критерії прийняття
- Всі порти та lollipops використовуються коректно
- Присутні всі компоненти та звязки між ними 
