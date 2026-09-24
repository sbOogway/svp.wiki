```mermaid
server ---> common
server ---> aggregator

client ---> common
client ---> charts

common ---> wire

wire ---> transport
```