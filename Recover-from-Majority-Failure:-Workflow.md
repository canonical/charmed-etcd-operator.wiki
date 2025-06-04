```mermaid
sequenceDiagram
User ->> User: juju run etcd/leader restore backup-id=xyz
participant leader unit
participant non-leader unit
participant peer app data
participant peer unit data
leader unit ->> s3 storage: download snapshot file "xyz"
leader unit ->> peer app data: "restore_id": "xyz"
leader unit ->> peer app data: "restore_instruction": "download_backup"
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> s3 storage: download snapshot file "xyz"
leader unit ->> peer unit data: "restore_step": "download_backup"
non-leader unit ->> peer unit data: "restore_step": "download_backup"
leader unit ->> peer app data: "restore_instruction": "stop_workload"
leader unit ->> leader unit: stop workload
```