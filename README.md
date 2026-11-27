# Waqas Ahmad: PostgreSQL Reliability Consultant

I help SaaS and fintech teams reduce database risk, shorten recovery times, and control infrastructure cost as their PostgreSQL systems grow.

🌐 [www.waqasdb.com](https://www.waqasdb.com) · 📧 consulting@waqasdb.com

## Recent Engagement: 11 TB Production System (1 Primary + 2 Replicas, On-Prem)

| Business Concern | Outcome |
|---|---|
| Backups took too long to be reliable | Backup window cut from **72h to 9h** (8x faster) |
| Recovery time was unproven | Full restore completed in about **11h** |
| Backup storage cost | Backup footprint reduced **11 TB → 7.5 TB** (32% smaller) |
| Risk of a replica outage taking down production | Safeguards added so a lagging replica is cut off and the primary stays online |
| System in constant "emergency" behavior | Stabilized under write load through capacity and configuration changes |
| Wasted storage and slow writes | **~250 GB reclaimed** by removing unused indexes, verified over a full month, with zero downtime |
| Overloaded primary | Read traffic shifted to replicas with DevOps and developers |

## How I Work
1. **Read-only assessment first.** Nothing in production changes.
2. **Prioritized findings** ranked by business impact, effort, and risk.
3. **Clear plan** with rollback steps, which you can execute yourself or have me implement.

## Lab Work (Own Test Environment, Not Client Data)
- **Index strategy:** a 10M-row query went from 2,104 ms to 1 ms with a 99% smaller index. DDL and `EXPLAIN ANALYZE` output are in the repo.
- **Online maintenance:** 47% of table space reclaimed with no downtime on a test workload (`pg_repack`).
- **High availability:** automated failover restored writes in under 5 seconds in a simulated outage (Patroni + etcd).

## Featured Repositories
| Repository | Purpose |
|---|---|
| **waqasdb-postgresql-toolkit** | Read-only PostgreSQL diagnostic toolkit (in progress). Being rebuilt module by module, with hand-written, individually tested SQL. |
| **postgresql-10m-performance-demo** | Reproducible benchmark showing the impact of index strategy at scale |
| **bulletproof-fintech-ledger** | Concurrency-safe financial ledger that prevents race conditions (NestJS, PostgreSQL, TypeORM) |

## Currently
Rebuilding the WaqasDB diagnostic toolkit one module at a time, testing every check against PostgreSQL 12–18 in my own lab.

## Connect
- Website: [www.waqasdb.com](https://www.waqasdb.com)
- Email: consulting@waqasdb.com
- LinkedIn: [linkedin.com/in/waqasdb](https://www.linkedin.com/in/waqasdb)


Interested in reducing risk or cost in your PostgreSQL setup? Send me a problem or a profile — I'll tell you what I'd look at first, at no charge.
