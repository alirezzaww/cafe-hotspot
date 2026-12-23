# Café Hotspot

Guest Wi-Fi vouchers for cafés using **MikroTik HotSpot, FreeRADIUS and PostgreSQL**. Staff can issue and print a batch from a Persian, right-to-left web panel. Each voucher permits one active session. Access ends when the guest runs out of time or reaches the combined upload and download limit.

## What happens when a guest reconnects?

Take a two-hour card with 700 MB. A guest first logs in at 09:00 and uses 120 MB before leaving at 09:30. After a confirmed logout, returning at 10:15 gives them **45 minutes and 580 MB**. The first limit reached ends access. Printing the card earlier or reconnecting later does not move the 11:00 deadline.

| Example plan | Time from first login | Total data |
| --- | ---: | ---: |
| Short visit | 1 hour | 500 MB |
| Regular visit | 2 hours | 700 MB |
| Long visit | 3 hours | 1.5 GB |

Allowances use decimal units. One MB equals 1,000,000 bytes.

## System design

```mermaid
flowchart TD
    Staff[Staff] -->|Issue and print| Panel[PHP panel]
    Panel -->|Batch request| DB[(PostgreSQL)]
    Guest[Guest device] -->|Sign in| Router[MikroTik HotSpot]
    Router -->|Sign-in and usage| Radius[FreeRADIUS]
    Radius <-->|Check access and quota| DB
    Radius -->|Session limits| Router
    Router -->|Guest traffic| Internet[Internet]
    Worker[Recovery worker] -->|Read session evidence| Router
    Worker -->|Reconcile verified logouts| DB
```

The router enforces the limits locally. The private management link carries control traffic, while guest traffic uses the café's internet connection.

- **Issuance.** A request ID ties a batch to its original cards. A retry of the same request can return those cards without issuing another batch.
- **Access.** FreeRADIUS checks the voucher and returns time, byte and rate limits. A quota grant links a successful login to its accounting session.
- **Accounting.** A start message opens a session. Interim updates and the stop message report cumulative counters. Summing successive snapshots of one session would overcount usage.
- **Recovery.** A lost stop message can leave a session open in the database even after the guest disconnects. The recovery worker checks router evidence before releasing a reservation. Silence alone is insufficient. Usage between the last reported update and a lost stop message can remain unknown.

## Adapting the design to another café

Start in an isolated lab with synthetic vouchers. Each installation needs its own guest network, management route, portal hostname, certificates, database roles and RADIUS client credentials. Keep staff access separate from guest access. Protect accounting records and voucher secrets as private data.

| Lab check | Expected outcome |
| --- | --- |
| Submit the same batch request twice | The original cards are returned |
| Create a voucher without logging in | Its clock has not started |
| Try a second simultaneous login | The second session is denied |
| Log out and reconnect | Remaining time and bytes reflect prior use |
| Miss an accounting update | No automatic quota reset |
| Exhaust time or data | Further access is denied |

## Repository scope

This first release covers the system design and a lab validation checklist. The application source is pending privacy review. Deployment credentials, router exports, customer data, logs and backups are excluded. Site-specific infrastructure and authentication must be configured separately.
