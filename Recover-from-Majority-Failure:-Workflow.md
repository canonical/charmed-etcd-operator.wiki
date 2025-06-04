```mermaid
sequenceDiagram
User ->> User: juju run etcd/leader recover-cluster
participant leader unit
participant non-leader unit
participant peer app data
participant peer unit data
leader unit ->> peer app data: "cluster recovery": "True"
leader unit ->> leader unit: stop workload
leader unit ->> peer unit data: "is started": "False"
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> non-leader unit: stop workload
non-leader unit ->> peer unit data: "is started": "False"
peer unit data ->> leader unit: peer relation changed
leader unit ->> leader unit: update config file with new cluster configuration
leader unit ->> leader unit: start workload
leader unit ->> peer unit data: "is started": "True"
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> non-leader unit: update config file with new cluster configuration
non-leader unit ->> non-leader unit: start workload
non-leader unit ->> peer unit data: "is started": "True"
peer app data ->> leader unit: peer relation changed
leader unit ->> leader unit: update unit status
leader unit ->> peer app data: "cluster recovery": "False"
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> non-leader unit: update unit status
```