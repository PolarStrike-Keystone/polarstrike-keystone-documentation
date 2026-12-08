---
description: "See how your databases protect data in transit and at rest: the TLS a client gets, the key exchange, and how much of each database is encrypted at rest, engine by engine."
tags: [Keystone, Databases, TDE]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Databases

Databases shows how each database protects its data: the TLS a client negotiates when it connects, whether the database insists on it, and how much of its storage is encrypted at rest. Keystone reads it the way a client does, and with a credential it can also read what only a signed-in reader sees.

Open **Discover**, then **Databases**.

| You want to | Read |
| --- | --- |
| Compare database engines | [Read the inventory](#read-the-inventory) |
| See the databases of one engine | [Open an engine](#open-an-engine) |
| Find one database | [List all databases](#list-all-databases) |
| Choose which databases are scanned | [Add a database profile](#add-a-database-profile) |

## Read the inventory

<figure><picture><source srcset="../.gitbook/assets/keystone-databases-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-databases.webp" alt="The Databases inventory with the All databases and Scan Profiles tabs, the At-rest coverage filter and each database engine with its hosts, encrypted connections and encryption at rest"></picture><figcaption><p>Databases</p></figcaption></figure>

1. **All databases**: every database in one table. See [List all databases](#list-all-databases).
2. **Scan Profiles**: which databases are scanned. See [Add a database profile](#add-a-database-profile).
3. **At-rest coverage**: engines whose hosts are all fully encrypted at rest, or those that are not.
4. Select an engine to see its hosts. See [Open an engine](#open-an-engine).
5. **TDE coverage**: how many of the engine's hosts are fully encrypted at rest. **Encrypted conn.** beside it counts the hosts a client reaches over TLS.

## Open an engine

<figure><picture><source srcset="../.gitbook/assets/keystone-databases-hosts-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-databases-hosts.webp" alt="The hosts of one database engine with how each connection is encrypted, its key exchange and its encryption at rest"></picture><figcaption><p>Hosts of an engine</p></figcaption></figure>

1. The path: **Database engines**, then the engine. Select **Database engines** to go back.
2. **Connection**: **TLS required** when the database refuses a connection without TLS, **TLS optional** when it accepts one, with the TLS version. **TLS rejected** when it does not offer TLS at all.
3. **Key exchange**: **Classical**, **Hybrid** or **Post-quantum**. Hybrid and post-quantum resist a future quantum computer.
4. **At rest / TDE**: **Complete** when all its storage is encrypted, **Partial** with how many units are, or **TDE inactive**.

Select a host to open its evidence. A database whose TDE master key can be rotated through Keystone also offers **Request lifecycle change**. See [Request a lifecycle operation](../certificate-lifecycle/request-a-lifecycle-operation.md).

## List all databases

<figure><picture><source srcset="../.gitbook/assets/keystone-databases-all-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-databases-all.webp" alt="All databases with the search box, Export CSV and each database endpoint with its engine, connection, key exchange, encryption at rest and when it was last seen"></picture><figcaption><p>All databases</p></figcaption></figure>

Select **All databases**.

1. **Search databases** finds a database by its address or engine.
2. **Export CSV** downloads the list as it is filtered, with every field Keystone read, such as the key provider and whether the topology is complete.
3. **Endpoint**: the host and port of the database.
4. **At rest / TDE**: how much of it is encrypted at rest, with a note when the database explains it.

## Add a database profile

<figure><picture><source srcset="../.gitbook/assets/keystone-database-profile-new-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/keystone-database-profile-new.webp" alt="The New database profile sheet with the target type, the database engine, its address and the credential for what only a signed-in reader can see"></picture><figcaption><p>A new database profile</p></figcaption></figure>

Select **Scan Profiles**, then **New database profile**.

1. **Targets**: the databases to scan.
2. **Type**: **Database endpoint** for a database you connect to, or **Managed provider inventory** for a cloud provider's database service, read through its API.
3. The engine, such as **PostgreSQL**, **Microsoft SQL Server** or **MongoDB**, and then its address and port.
4. **Credential**: for what only a signed-in reader can see, such as encryption at rest. Without one, only the connection is assessed.

Then choose when it scans and create it, as for any profile. See [Create a scan profile](../scans/create-a-scan-profile.md).

Keystone reads about 30 engines, among them PostgreSQL, MySQL, MariaDB, Microsoft SQL Server, Oracle Database, IBM Db2, MongoDB, Apache Cassandra, Redis, Elasticsearch and the managed databases of the main cloud providers.

## Who can do what

| To | You need |
| --- | --- |
| See databases | `keystone_assets:read` |
| Create and change database profiles | `keystone_targets:manage` |
| Run them | `keystone_scans:execute` |
| Request a TDE master-key rotation | `keystone_lifecycle:request` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No databases discovered** | No database profile has run yet. | Add a profile and run it. |
| **Metadata not collected** under **At rest / TDE** | The scan could not sign in, or the engine does not report it. | Give the profile a **Credential** with read access. |
| **Encryption unreported** | The database did not say whether its storage is encrypted. | Check the credential can read its encryption settings. |
| **Connection** reads **Unknown** | The scan could not finish a connection. | Check the scanner can reach the port. See [Scanning Fabric](../scanning-fabric/README.md). |

## Next steps

- [Create a scan profile](../scans/create-a-scan-profile.md)
- [Request a lifecycle operation](../certificate-lifecycle/request-a-lifecycle-operation.md)
- [Findings](../findings/README.md)
