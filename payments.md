## Standard Payments Flow

``` mermaid

sequenceDiagram
    participant A as KioskFE
    participant C1 as DeviceService
    participant C2 as WebService
    participant B as PayTerminal
    participant D as POS

    A->>C1: Place order call
    C1 <<->> B: Payment
    C1 <<->> C2: Place order
    C2 ->> D: Order
```

## Payments flow with Split pay Support

``` mermaid
sequenceDiagram
    participant A as KioskFE
    participant C1 as DeviceService
    participant C2 as WebService
    participant B as PayTerminal
    participant D as POS

    A->>C1: Start Payment
    A->>C1:Add Payment
    C1 <<->> B: Partial Payment
    A->>C1: Payment Status every 1 sec
    A->>C1:Add Payment (If not paid full)
    C1 <<->> B: Partial Payment
    C1 <<->> C2: Place order
    C2 ->> D: Order
    D --x A: Place order response
```
