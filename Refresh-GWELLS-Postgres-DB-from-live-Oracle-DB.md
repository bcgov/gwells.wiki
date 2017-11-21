There is a schedule Jenkins job that runs nightly.  It invokes two commands:
```
podname=$(oc get pods -n moe-gwells-prod | grep gwells | grep Running | head -n 1 | awk '{print $1}')
oc exec ${podname} /opt/app-root/src/database/cron/db-replicate.sh
```

For TEST it would be:
```
podname=$(oc get pods -n moe-gwells-test | grep gwells | grep Running | head -n 1 | awk '{print $1}')
oc exec ${podname} /opt/app-root/src/database/cron/db-replicate.sh
```

For DEV it would be:
```
podname=$(oc get pods -n moe-gwells-dev | grep gwells | grep Running | head -n 1 | awk '{print $1}')
oc exec ${podname} /opt/app-root/src/database/cron/db-replicate.sh
```

NOTE: The replication commands are specific to *that* environment, so if DEV had table structures and columns that were not used promoted to TEST, the `db-replicate.sh` file would work for those table structures and columns.   


