# c4 design
## Components
```mermaid
flowchart TD

    client
    server
    common


    client ---> charts
    client ---> common


    server ---> aggregator    
    server ---> common


    common ---> wire
    wire ---> transport
```