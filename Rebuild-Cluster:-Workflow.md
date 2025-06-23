**Restore:**

```mermaid
sequenceDiagram
User ->> User: juju run etcd/leader rebuild-cluster
participant leader unit
participant non-leader unit
participant peer app data
participant peer unit data
leader unit ->> leader unit: stop workload
leader unit ->> peer unit data: "started": "False"
leader unit ->> peer app data: "rebuild_cluster": "True"
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> non-leader unit: stop workload
non-leader unit ->> non-leader unit: purge data directory
non-leader unit ->> peer unit data: "started": "False"
peer unit data ->> leader unit: peer relation changed
leader unit ->> leader unit: update config file ("force new cluster": "True")
leader unit ->> leader unit: start workload
leader unit ->> peer unit data: "started": "True"
leader unit ->> non-leader unit: add as learning member
non-leader unit ->> non-leader unit: update config file (updated cluster configuration)
non-leader unit ->> non-leader unit: start workload
non-leader unit ->> peer unit data: "started": "True"
peer unit data ->> leader unit: peer relation changed
leader unit ->> non-leader unit: full data transfer
leader unit ->> non-leader unit: promote to full voting membership
leader unit ->> leader unit: health check
leader unit ->> peer app data: remove "rebuild_cluster"