# Standard Payments Flow

``` mermaid

sequenceDiagram
    participant A as KioskFE
    participant B as PayTerminal
    participant C1 as DeviceService
    participant C2 as WebService
    participant D as POS

    A->>B: payment
    User->>GA4: Sends event (Limited parameters)
    GA4-->>BigQuery: Stores event if integrated
    GA4--x User: Returns aggregated report (Sampled data)
    
    User->>Amplitude: Sends event (Larger payload, more properties)
    Amplitude-->>Data Warehouse: Stores raw events (Unlimited retention)
    Amplitude--x User: Returns detailed analytics (Real-time, unsampled)

```

## Payments flow with Split pay Support


