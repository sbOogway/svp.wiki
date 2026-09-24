# c4 design
## Components
```mermaid
flowchart TD
    server ---> common
    client ---> common

    server ---> aggregator

    client ---> charts

    common ---> wire

    wire ---> transport
```