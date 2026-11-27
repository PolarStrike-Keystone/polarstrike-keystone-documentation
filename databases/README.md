---
description: "Understand the Databases view: database transport and at-rest cryptographic posture across 30 engines, managed provider inventory, and database scan profiles."
tags: [Keystone, Databases]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Databases

Databases shows the transport and at-rest cryptographic posture of your database listeners and managed database services: the TLS a client negotiates, whether authentication happens before encryption, and transparent data encryption (TDE) state where the adapter can read it.

In the Keystone navigation, select **Discover** > **Databases** (`/console/keystone/databases`).

<figure><picture><source srcset="../.gitbook/assets/keystone-databases-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-databases.png" alt="Databases inventory with database endpoints and their transport and at-rest posture"></picture><figcaption><p>Database transport and at-rest posture.</p></figcaption></figure>

## What the view shows

| Tab | Content |
| --- | --- |
| **Inventory** / **All databases** | Each database with its engine, transport evidence, at-rest evidence, collection failures and evidence gaps |
| **Scan Profiles** | **Database scan profiles** with **New database profile** |

### Supported engines

PostgreSQL, TimescaleDB, Amazon Aurora PostgreSQL, Google AlloyDB, CockroachDB, YugabyteDB, Amazon Redshift, MySQL, MariaDB, Amazon Aurora MySQL, TiDB, Microsoft SQL Server, IBM Db2, Oracle Database, MongoDB, Apache Cassandra, ScyllaDB, IBM Informix, Redis, Valkey, ClickHouse, Elasticsearch, OpenSearch, Neo4j, InfluxDB, Snowflake, Couchbase, Databricks SQL, Trino and Google BigQuery.

A profile entry is a **Database endpoint** or a **Managed provider inventory**. Authenticated discovery uses a Core Secrets credential: database-wire adapters use `{"username","password","database"}`; Elasticsearch and OpenSearch can use an `http_authorization` bearer token or an `api_key`; InfluxDB uses `bearer` for v3 or `token` for v2. Transport-only adapters do not use the credential. **Allow linked network scans to run authenticated checks on matching listeners** lets network discovery hand matching listeners to this profile.

Rules that grade database evidence include `postgres.md5_password_challenge`, `postgres.password_request_before_tls` and `tds.full_session_encryption_optional`.

## Permissions

| Action | Permission | Built-in roles that have it |
| --- | --- | --- |
| View databases | `keystone_assets:read` (**Keystone Assets Read**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst`, `auditor` |
| Create and edit profiles | `keystone_targets:manage` (**Keystone Targets Manage**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |
| Run a profile | `keystone_scans:execute` (**Keystone Scans Execute**) | `super_admin`, `realm_owner`, `security_admin`, `security_analyst` |

TDE master-key rotation for supported adapters is a governed lifecycle operation, see [Certificate Lifecycle](../certificate-lifecycle/README.md).

## Tasks

- [Create a scan profile](../scans/create-a-scan-profile.md)
- [Run a scan](../scans/run-a-scan.md)

## Related

- [Scans](../scans/README.md)
- [Findings](../findings/README.md)
- [Networks](../networks/README.md)
