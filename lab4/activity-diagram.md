---
title: "Activity Diagram — UC 3 Create Booking"
---

```mermaid
flowchart TD
    %% Styles
    classDef startEnd fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef process fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    classDef parallel fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px

    %% Vertical swimlanes (columns) - PlantUML style
    subgraph GuestLane [Гість]
        Start([Початок]):::startEnd
        G1[Гість вибирає дати та апартамент]:::process
        G2[Гість оплачує через платіжний шлюз]:::process
        G3[Гість отримує підтвердження]:::process
        End4([Кінець: успіх]):::startEnd
    end

    subgraph SystemLane [Система]
        S1[Система перевіряє доступність]:::process
        D1{Апартамент доступний?}:::decision
        S7[Система повідомляє про недоступність]:::process
        S8[Система пропонує повідомити про доступність]:::process
        End1([Кінець: недоступний]):::startEnd
        D2{Потрібна передплата?}:::decision
        S2[Система створює бронювання зі статусом «Очікування»]:::process
        S3[Система надсилає платіжний рахунок]:::process
        D3{Час на підтвердження вийшов?}:::decision
        S9[Система повідомляє, що час сплив]:::process
        End2([Кінець: час сплив]):::startEnd
        D4{Оплата схвалена?}:::decision
        S10[Система сповіщає Гостя про відмову в оплаті]:::process
        End3([Кінець: оплата відхилена]):::startEnd
        Parallel[[Паралельні дії]]:::parallel
        S4[Система фіналізує бронювання]:::process
        S5[Система відправляє сповіщення Гостю та Хосту]:::process
        S6[Система повідомляє про успіх]:::process
    end

    subgraph GatewayLane [Платіжний шлюз]
        PG1[Платіжний шлюз обробляє оплату]:::process
        PG2[Платіжний шлюз надсилає callback]:::process
    end

    %% Flow - top to bottom across vertical swimlanes
    Start --> G1
    G1 --> S1
    S1 --> D1

    D1 -- Ні --> S7
    S7 --> S8
    S8 --> End1

    D1 -- Так --> D2

    D2 -- Ні --> S4
    D2 -- Так --> S2
    S2 --> S3
    S3 --> G2
    G2 --> PG1
    PG1 --> PG2
    PG2 --> D3

    D3 -- Так --> S9
    S9 --> End2

    D3 -- Ні --> D4

    D4 -- Ні --> S10
    S10 --> End3

    D4 -- Так --> Parallel
    Parallel --> S4
    Parallel --> S5
    S4 --> S6
    S5 --> S6
    S6 --> G3
    G3 --> End4
```