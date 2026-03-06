# PostgreSQL DBA Complete Guide
*Author: Samson J — [LinkedIn Profile](https://www.linkedin.com/in/samson-j-997403234)*

---

This comprehensive guide is designed for Database Administrators (especially those transitioning from Oracle) to manage, tune, and administer enterprise PostgreSQL deployments.

## Table of Contents

*   **[Chapter 1: Introduction to PostgreSQL](./Chapter-01-Introduction-to-PostgreSQL.md)**
    *   Overview, History, Key Features
    *   Comparison with Oracle, MySQL, SQL Server
    *   Installation on Linux, Windows, macOS
*   **[Chapter 2: Database Basics](./Chapter-02-Database-Basics.md)**
    *   Cluster Architecture and Initialization
    *   Cluster Operations (`pg_ctl`)
    *   Managing Databases, Schemas, and Tables
    *   PostgreSQL Data Types
*   **[Chapter 3: SQL Fundamentals](./Chapter-03-SQL-Fundamentals.md)**
    *   DML (INSERT, UPDATE, DELETE)
    *   Queries, JOINs, AGGREGATE functions
    *   CTEs and Window Functions
    *   Constraints and basic Indexing
*   **[Chapter 4: Performance Tuning Basics](./Chapter-04-Performance-Tuning-Basics.md)**
    *   The PostgreSQL Query Planner
    *   `EXPLAIN` and `EXPLAIN ANALYZE`
    *   Index Optimization Strategies
*   **[Chapter 5: Configuration Management](./Chapter-05-Configuration-Management.md)**
    *   Configuring `postgresql.conf`, `pg_hba.conf`
    *   Tuning Memory (`shared_buffers`, `work_mem`)
    *   WAL and Connection settings
    *   Authentication and Security
*   **[Chapter 6: PostgreSQL Architecture](./Chapter-06-PostgreSQL-Architecture.md)**
    *   Process Architecture & Shared Memory
    *   WAL (Write-Ahead Logging) deep dive
    *   Background Processes & Checkpoints
*   **[Chapter 7: Database Maintenance Operations](./Chapter-07-Database-Maintenance-Operations.md)**
    *   VACUUM, ANALYZE, VACUUM FULL
    *   REINDEX CONCURRENTLY
    *   Table and Index Bloat Management (`pg_repack`)
*   **[Chapter 8: User and Role Management](./Chapter-08-User-and-Role-Management.md)**
    *   Creating Users/Roles and granting privileges
    *   Default Privileges
    *   Row-Level Security (RLS)
    *   Security Best Practices
*   **[Chapter 9: Backup & Recovery Techniques](./Chapter-09-Backup-and-Recovery.md)**
    *   Logical Backups (`pg_dump`, `pg_restore`)
    *   Physical Backups (`pg_basebackup`)
    *   WAL Archiving
    *   Enterprise Backups with `pgBackRest`
*   **[Chapter 10: Disaster Recovery](./Chapter-10-Disaster-Recovery.md)**
    *   Point-In-Time Recovery (PITR)
    *   Full Database Recovery Scenarios
    *   DR Architecture (RPO/RTO)
*   **[Chapter 11: Extensions in PostgreSQL](./Chapter-11-Extensions-in-PostgreSQL.md)**
    *   Managing Extensions
    *   `pg_stat_statements`, `postgres_fdw`
    *   PostGIS, pgvector, TimescaleDB
*   **[Chapter 12: High Availability and Replication](./Chapter-12-High-Availability-and-Replication.md)**
    *   Streaming Replication (Sync vs Async)
    *   Logical Replication
    *   Failover, Switchover (`pg_rewind`)
*   **[Chapter 13: Database Upgrade](./Chapter-13-Database-Upgrade.md)**
    *   Minor and Major Versions
    *   Using `pg_upgrade`
    *   Zero-Downtime upgrades via Logical Replication
*   **[Chapter 14: Partitioning](./Chapter-14-Partitioning.md)**
    *   Declarative Partitioning (Range, List, Hash)
    *   Partition Pruning
    *   Data Lifecycle Management (`DETACH`, `DROP`)
*   **[Chapter 15: PostgreSQL Administration](./Chapter-15-PostgreSQL-Administration.md)**
    *   DBA Checklists
    *   Connection Pooling (`PgBouncer`)
    *   Managing DB Sizes & Finding Unused Indexes
    *   Handling Locks and Blocking
*   **[Chapter 16: Migration](./Chapter-16-Migration.md)**
    *   The Migration Lifecycle
    *   Data Type and Architectural Differences (Oracle to PG)
    *   Migration Strategies and Tools (`pgloader`)
*   **[Chapter 17: Oracle to PostgreSQL Migration with Ora2Pg](./Chapter-17-Oracle-to-PostgreSQL-Migration.md)**
    *   Installing and configuring Ora2Pg
    *   Generating Assessment Reports
    *   Translating PL/SQL to PL/pgSQL
*   **[Chapter 18: AWS RDS for PostgreSQL](./Chapter-18-AWS-RDS-for-PostgreSQL.md)**
    *   RDS Architecture and Limitations (`rds_superuser`)
    *   Parameter Groups
    *   Performance Insights
*   **[Chapter 19: PostgreSQL DBA Tools](./Chapter-19-PostgreSQL-DBA-Tools.md)**
    *   Command-Line (`psql`, `pgCenter`, `pg_top`)
    *   GUI (`pgAdmin 4`, `DBeaver`)
    *   Log Analysis (`pgBadger`)
    *   Monitoring Stack (Prometheus + Grafana)
    *   HA (`Patroni`) & Backups (`pgBackRest`, `Barman`)
    

---

*End of Guide.*
