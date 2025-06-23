**Backup:**

```mermaid
sequenceDiagram
User ->> leader unit: juju run etcd/leader create-backup
leader unit ->> leader unit: etcdctl snapshot save --endpoints=raft-leader
leader unit ->> s3 storage: upload snapshot file
```
While the backup action is in progress, the etcd workload on the leader unit can continue to operate.

***


**Restore:**

```mermaid
sequenceDiagram
User ->> User: juju run etcd/leader restore backup-id=xyz
participant leader unit
participant non-leader unit
participant peer app data
participant peer unit data
participant s3 storage
leader unit ->> s3 storage: download snapshot file "xyz"
leader unit ->> peer app data: "restore_id": "xyz"
leader unit ->> peer app data: "restore_instruction": "download_backup"
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> s3 storage: download snapshot file "xyz"
leader unit ->> peer unit data: "restore_step": "download_backup"
non-leader unit ->> peer unit data: "restore_step": "download_backup"
leader unit ->> peer app data: "restore_instruction": "stop_workload"
leader unit ->> leader unit: stop workload
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> non-leader unit: stop workload
leader unit ->> peer unit data: "restore_step": "stop_workload"
non-leader unit ->> peer unit data: "restore_step": "stop_workload"
leader unit ->> peer app data: "restore_instruction": "verify_restore"
non-leader unit ->> peer unit data: "restore_step": "verify_restore"
leader unit ->> leader unit: purge data directory
leader unit ->> leader unit: etcdutl snapshot restore
leader unit ->> leader unit: update config file
leader unit ->> leader unit: enable + start workload
leader unit ->> leader unit: health check
leader unit ->> leader unit: stop workload
leader unit ->> peer unit data: "restore_step": "verify_restore"
leader unit ->> peer app data: "restore_instruction": "restore_backup"
leader unit ->> leader unit: purge data directory
leader unit ->> leader unit: etcdutl snapshot restore
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> non-leader unit: purge data directory
non-leader unit ->> non-leader unit: etcdutl snapshot restore
leader unit ->> peer unit data: "restore_step": "restore_backup"
non-leader unit ->> peer unit data: "restore_step": "restore_backup"
leader unit ->> peer app data: "restore_instruction": "start_workload"
leader unit ->> leader unit: update config file
leader unit ->> leader unit: enable + start workload
peer app data ->> non-leader unit: peer relation changed
non-leader unit ->> non-leader unit: update config file
non-leader unit ->> non-leader unit: enable + start workload
leader unit ->> peer unit data: "restore_step": "start_workload"
non-leader unit ->> peer unit data: "restore_step": "start_workload"
leader unit ->> peer app data: remove "restore_id" and "restore_instruction"
leader unit ->> peer unit data: remove "restore_step"
non-leader unit ->> peer unit data: remove "restore_step"
```

When the restore action is in progress - meaning `restore_step == restore_backup` or `restore_step == start_workload`:
- the workload on all units must be stopped
- scaling operations must be deferred
- secret changes must be deferred
- config changes must not restart the etcd workload