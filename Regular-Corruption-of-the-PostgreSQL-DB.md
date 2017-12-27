When running large INSERTS (e.g. db-replicate), the DB crashes with a:
`ERROR: unexpected data beyond EOF` message.  We've now narrowed the root case down to DB usage (e.g. reads, logging, checkpoints) while DB operations are underway.  This happens in three ways:
1. 'python manage.py migrate` while a running GWELLS application pod is up
2. `db-replicate.sh' while a running GWELLS application pod is up
3. `mv userdata/ ..' while a running PostgreSQL DB pod is up

