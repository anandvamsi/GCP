# AlloyDB

## Problems running a Database in conventional  ec2 
- Database installation and configuration.
- Operating system patching.
- Backups and recovery.
- Replication and high availability.
- Performance tuning.
- Storage and capacity management.

## Alloy DB
Google Cloud AlloyDB for PostgreSQL is a fully managed, PostgreSQL-compatible relational database service offered by Google Cloud.

### High performance
AlloyDB is designed for demanding PostgreSQL workloads. Google reports up to 4x faster transactional performance than standard PostgreSQL and up 
to 100x faster analytical queries in its published comparison

### Read scaling
Suppose an application receives 10,000 requests per minute.
- 3,000 requests perform database writes.
- 7,000 requests perform database reads.
Instead of forcing all requests through the primary instance, read traffic can be distributed across read pool instances.

### AI and vector search
AlloyDB supports PostgreSQL-compatible vector capabilities, including integration with the pgvector ecosystem.

This is useful for:
- Semantic search.
- Recommendation engines.
- Retrieval-augmented generation (RAG).
- AI-powered knowledge bases.

### Usecase-1
## Real time
Store document embeddings as vectors.
- Perform semantic similarity searches.
- Combine traditional SQL filtering with vector searches.
- Integrate with machine learning models.
- Build Retrieval-Augmented Generation (RAG) applications.
Faster knowledge discovery and reduced need to maintain separate systems for every AI search workload.



## Devops Responsbility of Alloy DB
1. Provision AlloyDB using Terraform.
2. Configure VPC connectivity and private IP.
3. Configure IAM permissions and database authentication.
4. Integrate application pods with AlloyDB securely.
5. Configure automated backups and recovery.
6. Configure monitoring and alerting.
7. Manage scaling and performance.
8. Implement disaster recovery.
9. Monitor database costs.

## Monitoring and operational management

| Metric | Why it matters |
|---|---|
| CPU utilization | Detect database compute saturation |
| Memory utilization | Identify memory pressure |
| Database connections | Detect connection exhaustion |
| Query latency | Identify slow SQL queries |
| Transaction throughput | Understand workload volume |
| Replication lag | Identify read replica delays |
| Storage utilization | Track database growth |
| Backup status | Ensure recoverability |
| Failover events | Track availability incidents |
| Deadlocks | Identify transaction contention |


| Area | Benefit |
|---|---|
| Infrastructure | Less database infrastructure administration |
| Performance | Faster transactional workloads |
| Availability | Automated failover |
| Scalability | Read pool expansion |
| Recovery | Automated backups and PITR |
| Analytics | Faster analytical queries |
| AI | Native vector and AI integration |
| Security | IAM, encryption and private networking |
| Operations | Managed maintenance and monitoring |

## Example alerting scenarios:
- CPU utilization remains above 85%.
- Database connections approach configured limits.
- Query latency increases significantly.
- Backup operation fails.
- Replication lag exceeds your threshold.
