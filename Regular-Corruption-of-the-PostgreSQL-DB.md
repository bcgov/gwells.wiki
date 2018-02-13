When running large INSERTS (e.g. db-replicate), the DB crashes with a:
`ERROR: unexpected data beyond EOF` message.  We've now narrowed the root case down to DB usage (e.g. reads, logging, checkpoints) while DB operations are underway.  This happens in three ways:
1. `python manage.py migrate` while a running GWELLS application pod is up
2. `db-replicate.sh` while a running GWELLS application pod is up
3. `mv userdata/ ..` while a running PostgreSQL DB pod is up

The resolution for each is as follows:
1. Change deployment strategy of the GWELLS Application Pod from `Rolling` to `Recreate`; this will ensure all Pods are stopped prior to running 'python manage.py migrate`.  NOTE this only works if the number of Pods is one; otherwise, we need manage concurrency (e.g. a postmaster.pid-equivalent file on disk, or a DB asynchronous queue) when scaling up GWELLS Application Pods; NOTE Kuan may have a solution to this, disabling the auto-migrate on deployments.
2. The db-replicate.sh has been refactored to run on the PostgreSQL DB Pod, against stored DB procedures.  Note that the reloading of code tables is not included here, so any new *.csv code tables requires a re-deploy of GWELLS.  The script will have to scale down all GWELLS Application Pods first and then bring then back up afterwards.
3. Ensure that any running PostgreSQL pods are scaled down prior to moving the `userdata\` folder.  Be sure to exit the Debug pod after moving the folder but before restarting the PostgreSQL pod, to minimize the risk of 'too many resources' stopping the redeploy of the PostgreSQL pod.