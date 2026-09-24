# c4 design
## Components
```mermaid
flowchart TD
    server ---> common
    server ---> aggregator

    client ---> common
    client ---> charts

    common ---> wire

    wire ---> transport
```