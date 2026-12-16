# Spanner
Cloud Spanner is a fully managed, horizontally scalable relational database designed for applications that need strong consistency,
high availability, and large-scale transactions across regions.


## Usecase of cloud spanner
Imagine you operate a banking application with 10 million customers.

Thousands of customers may simultaneously:
- Check account balances.
- Transfer money.
- Deposit or withdraw money.
- Make payments.

## Advantages of spanner
- Replicas distributed across two regions.
- Designed for stronger resilience across regions.
- Available with Enterprise Plus.
- Has higher cost and cross-region write-latency trade-offs


## Example 
Suppose your application runs in Mumbai and Singapore. You can deploy Spanner using a multi-region configuration,
with replicas distributed across supported Google Cloud regions
If one region experiences an outage, Spanner can continue operating through its remaining voting replicas,
depending on the configured topology and failure scenario.

##  Cloud SQL vs AlloyDB vs Cloud Spanner

| Capability          | Cloud SQL                          | AlloyDB                           | Cloud Spanner                                             |
|---------------------|------------------------------------|-----------------------------------|-----------------------------------------------------------|
| Database type       | Relational                         | PostgreSQL-compatible relational  | Distributed relational                                    |
| Engines             | MySQL, PostgreSQL, SQL Server      | PostgreSQL-compatible             | GoogleSQL, PostgreSQL dialect                             |
| Scaling             | Primarily vertical; read replicas  | Scale compute and read pools      | Horizontal distributed scaling                            |
| Data distribution   | Instance-based                    | Distributed storage architecture | Automatic data splitting                                  |
| Global deployment   | Separate DR/replica setup         | Regional architecture             | Native multi-region configurations                        |
| Strong transactions | Yes                                | Yes                               | Yes, externally consistent transactions                  |
| Best suited for     | General enterprise applications   | Demanding PostgreSQL workloads    | Very large, globally distributed transactional workloads  |


## What should a DevOps engineer monitor?

This is an important operational responsibility.

| Metric                        | Why monitor it?                           |
|-------------------------------|-------------------------------------------|
| CPU utilization               | Identifies compute saturation             |
| Storage utilization           | Tracks database storage growth            |
| Transaction latency           | Measures transaction performance          |
| Read latency                  | Identifies slow reads                     |
| Write latency                 | Identifies slow writes                    |
| Query latency                 | Helps identify inefficient queries        |
| Lock / transaction contention | Identifies competing transactions         |
| Aborted transactions          | Detects transaction conflicts or retries  |
| Request count                 | Tracks workload growth                    |
| Node / processing capacity    | Helps determine scaling requirements      |
| Replica health                | Tracks replication and availability health |


IF CPU utilization > 65%
THEN trigger Cloud Monitoring alert

IF transaction latency increases
THEN investigate query performance

IF aborted transactions increase
THEN investigate transaction contention

IF storage utilization increases rapidly
THEN review capacity and growth
