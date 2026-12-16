# Cloud SQL

Google Cloud SQL is a fully managed relational database service provided by Google Cloud.

It supports three major database engines:
- MySQL
- PostgreSQL
- SQL Server
- Primary instance runs in one zone.
- Standby instance is maintained in another zone.
- Data is synchronously replicated to persistent disks in both zones.
- Automatic failover occurs when qualifying failures affect the prima

Understand Cloud SQL architecture
- Instance.
- Primary instance.
- Standby instance.
- Read replicas.
- Persistent storage


## Limitations of Cloud SQL
- Read replica replication lag
- Cloud SQL regional HA protects against qualifying zonal failures within a region. It does not automatically provide complete cross-region disaster recovery.
- Connection limits
- Limited analytical query acceleration
- Cloud SQL has limits on

## When should you avoid Cloud SQL
- Extremely demanding PostgreSQL transactions
- Large analytical workloads
- Multi-region active-active database writes
- Very large AI vector-search workloads
- Highly customized database engine
