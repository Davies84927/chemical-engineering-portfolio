
# Project 003: Recycle and Purge Process

```mermaid
flowchart LR
    F["Fresh Feed<br/>100 kmol/h<br/>90% A, 10% inert"]
    M["Mixer"]
    R["Reactor<br/>Single-pass conversion = 40%"]
    S["Separator<br/>B completely recovered"]
    P["Product B<br/>78.261 kmol/h"]
    SP["Gas Splitter"]
    RC["Recycle<br/>90% of gas"]
    PU["Purge<br/>10% of gas"]

    F --> M
    RC --> M
    M --> R
    R --> S
    S --> P
    S --> SP
    SP --> RC
    SP --> PU
```
