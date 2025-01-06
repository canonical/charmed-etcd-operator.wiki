```mermaid
sequenceDiagram
User->>User: juju deploy
User->>Juju leader unit: on start
Juju leader unit->>Juju leader unit: start workload
Juju leader unit->> Peer unit data: "state": "started"
```