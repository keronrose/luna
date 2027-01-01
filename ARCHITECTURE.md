[Luna](README.md) / architecture

# How a listing reaches a person

```mermaid
flowchart TD
 A[Reviewed listings] --> C[Check constraints]
 B[Profile and goals] --> C
 C --> D[Rank relevant options]
 D --> E[Home and Explore]
 D --> F[Monitoring plans]
 E --> G[Tracker and Calendar]
 F --> H[Inbox and alerts]
```

The diagram shows responsibilities. It omits internal endpoints, weights and deployment details.

**Data boundary.** Digipreneur Network organises public listings. Luna adds personal context. A person can save one result without changing the source record for everyone else.

**Time boundary.** A search answers a question now. Background work checks later arrivals for monitoring plans. The interface must still show what the provider says when the user returns.

[Back to the product overview](README.md)
