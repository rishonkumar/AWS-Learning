# AWS Global Infrastructure: Disaster Recovery Strategies

Disaster recovery is about keeping an application available even when failures happen. AWS Global Infrastructure is designed with the assumption that failures are inevitable, so the goal is to minimize downtime and continue serving users with maximum availability and minimum disruption.

## Key Terms

| Term | Meaning | Main Question |
| --- | --- | --- |
| RTO | Recovery Time Objective | How long can the application be down before we recover? |
| RPO | Recovery Point Objective | How much data can we afford to lose? |

Smaller RTO and RPO usually cost more.

- Smaller RTO means the replica region should already be up and running, which needs more infrastructure.
- Smaller RPO means more frequent or continuous data replication, which also costs more.

![Disaster recovery overview](assets/disaster-recovery-overview.png)

![RTO and RPO overview](assets/rto-rpo-overview.png)

![RTO and RPO cost tradeoff](assets/rto-rpo-cost-tradeoff.png)

## Disaster Recovery Strategy Comparison

| Strategy | DR Region State | Typical RTO | Typical RPO | Cost | Best For |
| --- | --- | --- | --- | --- | --- |
| Backup and Restore | Empty, only backup files exist | Hours | Hours, depends on backup frequency | Lowest | Dev/test or low-traffic systems |
| Pilot Light | Database is alive, app servers are off | 10-30 minutes | Seconds to minutes, depends on replication lag | Low-medium | Systems that need faster recovery than restore from backup |
| Warm Standby | App servers and database are running at smaller scale | Minutes | Seconds to minutes | Medium-high | Production systems needing quick failover |
| Active-Active | Both regions serve real users all the time | Near zero | Depends on data design/replication | Highest | Critical systems that need no downtime |

## 1. Backup and Restore

In backup and restore, the DR region is mostly empty and does not take traffic.

In the DR region:

- No app servers are running.
- No database instance is running.
- Only database backup files are present.

During a disaster:

1. Manually create app servers and database servers in Region 2.
2. Restore the database from the latest backup.
3. Promote Region 2 database as primary.
4. Repoint DNS to Region 2.

Characteristics:

- RTO: hours.
- RPO: hours, depending on backup frequency.
- Lowest cost, because almost nothing runs in the DR region during normal operation.
- Good for dev/test environments or low-traffic SaaS products where a half-day outage is annoying but not catastrophic.

![Backup and restore summary](assets/backup-and-restore-summary.png)

![Backup and restore architecture](assets/backup-and-restore-architecture.png)

![Backup and restore failover](assets/backup-and-restore-failover.png)

![Backup and restore use case](assets/backup-and-restore-use-case.png)

## 2. Pilot Light

In pilot light, the DR region keeps only the most critical parts alive, usually the database. App servers stay off until a disaster happens.

In the DR region:

- Database stays alive.
- Data is continuously replicated from the primary region.
- App servers remain off.
- DR region does not take user traffic during normal operation.

During a disaster:

1. Boot app servers from pre-built templates in Region 2.
2. Promote Region 2 database as primary.
3. Repoint DNS to Region 2.

Characteristics:

- RTO: 10-30 minutes.
- RPO: seconds to minutes, depending on replication lag.
- Cheaper than warm standby because app servers are not running all the time.
- Faster than backup and restore because the database is already alive.

![Pilot light summary](assets/pilot-light-summary.png)

![Pilot light architecture](assets/pilot-light-architecture.png)

![Pilot light failover](assets/pilot-light-failover.png)

## 3. Active-Passive / Warm Standby

Warm standby is also called active-passive. The primary region serves the real traffic. The DR region is already running, but at smaller scale.

In the DR region:

- App servers are alive, but at smaller scale.
- Database is alive.
- Data is continuously replicated from the primary region.

Traffic options:

- Some companies route all traffic to Region 1 during normal operation.
- Some companies test Region 2 periodically, for example every 6 months.
- Some companies send 99% traffic to the primary region and 1% traffic to the DR region.

Database behavior:

- The DR database may be a read replica.
- Read traffic can be served by the DR region.
- Write traffic usually goes to the primary region.

During a disaster:

1. Scale app servers in Region 2, for example from 2 servers to 10.
2. Promote Region 2 database as primary.
3. Repoint DNS to Region 2.

Characteristics:

- RTO: minutes.
- RPO: seconds to minutes, depending on replication lag.
- More expensive than pilot light because app servers are already running.
- Better for production systems that need quick recovery.

![Warm standby summary](assets/warm-standby-summary.png)

![Warm standby traffic patterns](assets/warm-standby-traffic-patterns.png)

![Warm standby architecture](assets/warm-standby-architecture.png)

![Warm standby failover](assets/warm-standby-failover.png)

## 4. Active-Active

In active-active, there is no longer a strict primary/DR concept. Both regions serve real users all the time.

If one region fails, the other region absorbs the traffic, so there is no downtime.

In active-active:

- Region 1 and Region 2 both take real traffic.
- Both regions have their own app servers.
- Both regions may have databases that handle reads/writes depending on the architecture.
- Traffic and data must be designed carefully to avoid conflicts.

Example:

- Mumbai Region and Singapore Region both serve traffic.
- Database sync happens from both sides.
- Because both regions can receive writes, there is a chance of data conflict.

![Active-active summary](assets/active-active-summary.png)

![Active-active architecture](assets/active-active-architecture.png)

![Active-active conflict example](assets/active-active-conflict-example.png)

## Database Conflict Handling In Active-Active

Active-active systems can create conflicts when the same data is updated in different regions at almost the same time.

Example:

- Available balance = 100.
- Region 1 receives a deposit of +10 at 10:00.
- Region 2 receives a deposit of +20 at 10:01.

If both regions write independently, the system must decide how to resolve the final value.

![Database conflict resolution options](assets/db-conflict-resolution-options.png)

### Last Write Wins

Last write wins means the latest write overwrites earlier writes.

Example:

- Available balance = 100.
- Region 1 writes +10 at 10:00.
- Region 2 writes +20 at 10:01.
- Since Region 2 write is latest, the final available balance becomes 120.

This is simple, but it does not fit every use case.

![Last write wins example](assets/last-write-wins-example.png)

### Geo Sharding

Geo sharding routes a user's reads and writes to one assigned region.

Example:

- Mumbai user data always goes to the Mumbai region.
- Because all reads and writes for that user go to one region only, there is no conflict for that user's data.

![Geo sharding example](assets/geo-sharding-example.png)

### Global Database

An AWS Aurora global database pattern uses one primary database region for writes, while other regions can serve reads.

Pattern:

- One region database acts as primary and takes all write requests.
- Other regions serve read requests from their local database copies.
- If a write request reaches another region, it is routed/invoked back to the primary database.

![Global database Aurora example](assets/global-database-aurora-example.png)

## Source

Original PDF:

[AWS Global Infrastructure Part 2 - Disaster Recovery Strategies.pdf](./AWS%20Global%20Infrastructure%20Part%202%20-%20Disaster%20Recovery%20Strategies.pdf)
