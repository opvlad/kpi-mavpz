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
    classDef guest fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef system fill:#e8eaf6,stroke:#3f51b5,stroke-width:2px
    classDef gateway fill:#e0f2f1,stroke:#00695c,stroke-width:2px

    %% Start
    Start([Початок]):::startEnd

    %% Guest actions
    G1[Гість вибирає дати та апартамент]:::guest
    G2[Гість оплачує через платіжний шлюз]:::guest
    G3[Гість отримує підтвердження]:::guest

    %% System actions
    S1[Система перевіряє доступність]:::system
    S2[Система створює бронювання зі статусом «Очікування»]:::system
    S3[Система надсилає платіжний рахунок]:::system
    S4[Система фіналізує бронювання]:::system
    S5[Система відправляє сповіщення Гостю та Хосту]:::system
    S6[Система повідомляє про успіх]:::system
    S7[Система повідомляє про недоступність]:::system
    S8[Система пропонує повідомити про доступність]:::system
    S9[Система повідомляє, що час сплив]:::system
    S10[Система сповіщає Гостя про відмову в оплаті]:::system

    %% Payment Gateway
    PG1[Платіжний шлюз обробляє оплату]:::gateway
    PG2[Платіжний шлюз надсилає callback]:::gateway

    %% Decisions
    D1{Апартамент доступний?}:::decision
    D2{Потрібна передплата?}:::decision
    D3{Час на підтвердження вийшов?}:::decision
    D4{Оплата схвалена?}:::decision

    %% End states
    End1([Кінець: недоступний]):::startEnd
    End2([Кінець: час сплив]):::startEnd
    End3([Кінець: оплата відхилена]):::startEnd
    End4([Кінець: успіх]):::startEnd

    %% Flow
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

    D4 -- Так --> Parallel[[Паралельні дії]]:::parallel
    Parallel --> S4
    Parallel --> S5
    S4 --> S6
    S5 --> S6
    S6 --> G3
    G3 --> End4

    %% Swimlanes (visual grouping via subgraphs)
    subgraph GuestLane [Гість]
        G1
        G2
        G3
    end

    subgraph SystemLane [Система]
        S1
        S2
        S3
        S4
        S5
        S6
        S7
        S8
        S9
        S10
        D1
        D2
        D3
        D4
    end

    subgraph GatewayLane [Платіжний шлюз]
        PG1
        PG2
    end
```