---
title: "Activity Diagram — UC 3 Create Booking"
---

```mermaid
flowchart TD
    %% Styles
    classDef start fill:#000,color:#fff,stroke:#000,stroke-width:2px
    classDef final fill:#fff,stroke:#000,stroke-width:3px
    classDef process fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    classDef forkjoin fill:#000,stroke:#000,stroke-width:3px,height:4px
    classDef guest fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef system fill:#e8eaf6,stroke:#3f51b5,stroke-width:2px
    classDef gateway fill:#e0f2f1,stroke:#00695c,stroke-width:2px

    %% Start - solid filled circle (UML initial node)
    Start(( )):::start

    %% Guest actions (G* prefix, guest class)
    G1[Гість вибирає дати та апартамент]:::guest
    G2[Гість оплачує через платіжний шлюз]:::guest
    G3[Гість отримує підтвердження]:::guest

    %% System actions (S* prefix, system class)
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

    %% Payment Gateway (PG* prefix, gateway class)
    PG1[Платіжний шлюз обробляє оплату]:::gateway
    PG2[Платіжний шлюз надсилає callback]:::gateway

    %% Decisions
    D1{Апартамент доступний?}:::decision
    D2{Потрібна передплата?}:::decision
    D3{Час на підтвердження вийшов?}:::decision
    D4{Оплата схвалена?}:::decision

    %% End states - bullseye (UML final node)
    End1(( )):::final
    End2(( )):::final
    End3(( )):::final
    End4(( )):::final

    %% Parallel fork/join - solid thick bars (UML fork/join nodes)
    Fork[[ ]]:::forkjoin
    Join[[ ]]:::forkjoin

    %% Flow - top to bottom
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

    D4 -- Так --> Fork
    Fork --> S4
    Fork --> S5
    S4 --> Join
    S5 --> Join
    Join --> S6
    S6 --> G3
    G3 --> End4
```