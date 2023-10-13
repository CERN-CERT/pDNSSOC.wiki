The intent is to allow pDNSSOC to be used in environment where:
- The clients have very limited time and expertise
- The pDNSSOC operator has security expertise and existing trust relationships with the clients


```mermaid
flowchart LR
    A[DNS Logs] --> C(pDNSSOC)
    B[Threat intelligence\n IOCs] --> C(pDNSSOC)
    C(pDNSSOC) -->|alerts| D[Clients]

```

## Deployment examples
