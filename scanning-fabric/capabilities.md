---
description: "What Keystone's scanners collect: source code, live handshakes, network services, filesystems, Kubernetes, databases, cloud KMS and secret managers, and how each connects."
tags: [Keystone, Scanning Fabric]
publishedAt: "2026-12-02"
updatedAt: "2026-12-24"
---

# Scanner capabilities

Every scanner, on the Control Plane, a scanner Node or the [Keystone Scanner](install-the-scanner.md) for a computer or a pipeline, runs the same engine, so what it collects does not depend on where it runs. A scanner reads metadata and handshakes: it never reads a secret's value, changes a setting or rotates a key.

## Collectors

| Area | Collectors | What they read |
| --- | --- | --- |
| Source code | 5 | Repository files, languages, and the cryptography in the code. See [Languages and analyzers](../repositories/languages-and-analyzers.md) |
| Live handshakes | 12 | Protocols, cipher suites, key exchange groups, certificate chains, OCSP and CRL answers, hybrid post-quantum selection |
| Network services | 36 | The service on each port, and the protection it offers |
| Filesystems | 6 | Keys, certificates, stores, cryptographic policy and libraries, and service configuration at rest |
| Kubernetes | 73 | Cluster resources that hold or govern cryptography, read with list and get only |

A collector that stops at a limit, is denied or times out reports partial coverage. It never reports an absence it did not see.

## Databases

A database scan connects over the database's own protocol to the addresses a scan profile allows. It verifies TLS, and reads metadata with the credential the profile names. For a managed cloud database, the connection itself carries no credential: the provider's API is read with the profile's cloud credential instead.

| Database | Default port | Connection | Encryption at rest |
| --- | --- | --- | --- |
| PostgreSQL | 5432 | PostgreSQL SSL request | Partial |
| TimescaleDB | 5432 | PostgreSQL SSL request | Partial |
| Aurora PostgreSQL | 5432 | PostgreSQL SSL request | Delegated |
| AlloyDB | 5432 | PostgreSQL SSL request | Delegated |
| CockroachDB | 26257 | PostgreSQL SSL request | Partial |
| YugabyteDB | 5433 | PostgreSQL SSL request | Partial |
| Redshift | 5439 | PostgreSQL SSL request | Delegated |
| MySQL | 3306 | MySQL client SSL, or direct TLS | Supported |
| MariaDB | 3306 | MySQL client SSL, or direct TLS | Supported |
| Aurora MySQL | 3306 | MySQL client SSL, or direct TLS | Delegated |
| TiDB | 4000 | MySQL client SSL, or direct TLS | Partial |
| Microsoft SQL Server | 1433 | TDS prelogin, or TDS 8.0 direct TLS | Supported |
| IBM Db2 | 50001 | Direct TLS | Supported |
| Oracle Database | 2484 | Direct TLS over TCPS | Supported |
| MongoDB | 27017 | Direct TLS | Partial |
| Apache Cassandra | 9042 | Direct TLS | Partial |
| ScyllaDB | 9042 | Direct TLS | Partial |
| IBM Informix | 9089 | Direct TLS | Partial |
| Redis | 6379 | Direct TLS | Delegated |
| Valkey | 6379 | Direct TLS | Delegated |
| ClickHouse | 9440 | Direct TLS, and HTTPS for management | Partial |
| Elasticsearch | 9200 | HTTPS | Partial |
| OpenSearch | 9200 | HTTPS | Partial |
| Neo4j | 7687 | Direct TLS, and HTTPS for management | Partial |
| InfluxDB | 8086 | HTTPS | Partial |
| Snowflake | 443 | HTTPS | Delegated |
| Couchbase | 11207 | Direct TLS, and HTTPS for management | Partial |
| Databricks | 443 | HTTPS | Delegated |
| Trino | 8443 | HTTPS | Partial |
| BigQuery | 443 | HTTPS | Delegated |
| DynamoDB | 443 | HTTPS | Delegated |
| Cosmos DB | 443 | HTTPS | Delegated |
| Generic | 443 | Direct TLS, with no sign-in | Unsupported |

| Encryption at rest | Means |
| --- | --- |
| **Supported** | The scan reads whether storage is encrypted, and how much of it. |
| **Partial** | The scan reads some of it; the rest is reported as not collected. |
| **Delegated** | The provider holds it; a managed database profile reads it from the provider. |
| **Unsupported** | Only the connection is assessed. |

## Cloud KMS

| Provider | What is read | Automatic rotation |
| --- | --- | --- |
| AWS | One region: keys, aliases, key metadata and rotation status where it applies | Partial |
| Azure | One Key Vault: keys, their current and earlier versions, protection, enabled state and rotation policy | Partial |
| Google Cloud | One project, in one location or every location: key rings, keys and every key version | Partial |

## Secret managers

Secret managers are read for their metadata only: mounts, names, versions and rotation settings. Every connection verifies the certificate, stays on the approved addresses and refuses redirects and proxies.

| Provider | What is read |
| --- | --- |
| HashiCorp Vault | Visible secrets engines, and the names, metadata and versions under the roots you allow |
| OpenBao | The same as HashiCorp Vault |
| AWS Secrets Manager | One region: secrets, their descriptions and versions |
| Azure Key Vault | One Key Vault: secrets and their versions |
| Google Secret Manager | One project: secrets and their versions |

## Next steps

- [Scanning Fabric](README.md)
- [Configure scanner Nodes](configure-scanner-nodes.md)
- [Databases](../databases/README.md)
