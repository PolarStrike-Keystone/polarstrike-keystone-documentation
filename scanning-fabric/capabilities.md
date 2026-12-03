---
description: "What Keystone's scanners collect: source code, live handshakes, network services, filesystems, Kubernetes, databases, cloud KMS and secret managers, and how each connects."
tags: [Keystone, Scanning Fabric]
publishedAt: "2026-12-02"
updatedAt: "2026-12-02"
---

# Scanner capabilities

Every scanner, on the Control Plane, a scanner Node or the [local and CI scanner](../repositories/register-a-repository.md), runs the same engine, so what it collects does not depend on where it runs. A scanner reads metadata and handshakes: it never reads a secret's value, changes a setting or rotates a key.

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

A database scan connects over the database's own protocol to the addresses a scan profile allows. It verifies TLS, and reads metadata with the credentials the profile names.

| Database | Default port | Connection | Sign-in | Encryption at rest |
| --- | --- | --- | --- | --- |
| Postgres | 5432 | Postgres SSL request | SCRAM/password over verified TLS | Partial |
| Timescaledb | 5432 | Postgres SSL request | strict TimescaleDB extension identity over PostgreSQL SCRAM/password and verified TLS | Partial |
| Aurora postgres | 5432 | Postgres SSL request | database transport is credential-free; AWS SigV4 credentials are consumed only by the managed_database RDS control-plane collector | Delegated |
| Alloydb | 5432 | Postgres SSL request | database transport is credential-free; Google bearer credentials are consumed only by the managed_database AlloyDB control-plane collector | Delegated |
| Cockroachdb | 26257 | Postgres SSL request | PostgreSQL-compatible authentication over verified TLS with bounded cluster metadata reads | Partial |
| Yugabytedb | 5433 | Postgres SSL request | strict YugabyteDB YSQL authentication over verified TLS with UUID and placement-aware yb_servers() topology discovery | Partial |
| Redshift | 5439 | Postgres SSL request | database transport is credential-free; AWS SigV4 credentials are consumed only by the managed_database Redshift control-plane collector | Delegated |
| Mysql | 3306 | Mysql client SSL or confirmed direct TLS | password over verified TLS | Supported |
| Mariadb | 3306 | Mysql client SSL or confirmed direct TLS | password over verified TLS | Supported |
| Aurora mysql | 3306 | Mysql client SSL or confirmed direct TLS | database transport is credential-free; AWS SigV4 credentials are consumed only by the managed_database RDS control-plane collector | Delegated |
| Tidb | 4000 | Mysql client SSL or confirmed direct TLS | MySQL-compatible authentication over verified TLS with CLUSTER_CONFIG reads | Partial |
| Mssql | 1433 | TDS prelogin or confirmed tds8 direct TLS | SQL authentication over certificate-verified TLS; a matched, reconfirmed TDS 8.0 discovery handoff selects TLS before PRELOGIN | Supported |
| Db2 | 50001 | Direct TLS | database authentication over verified TLS using one isolated IBM CLI data source | Supported |
| Oracle | 2484 | Direct TLS tcps | OCI wallet and DN matching over TCPS, with TCP restricted to the approved peer by the Keystone Oracle worker | Supported |
| Mongodb | 27017 | Direct TLS | SCRAM or MONGODB-X509 over verified TLS with a pinned TCP peer and the profile server identity | Partial |
| Cassandra | 9042 | Direct TLS | CQL AUTH_SUCCESS on one pinned physical TLS connection; retained chain/cipher/group/OCSP, exact IP/port and authenticator class, stable initial/final system.local identity | Partial |
| Scylladb | 9042 | Direct TLS | CQL AUTH_SUCCESS on one pinned physical TLS connection; retained chain/cipher/group/OCSP, exact IP/port and authenticator class, stable initial/final system.local and observed Scylla host-ID checks | Partial |
| Informix | 9089 | Direct TLS | ODBC onsocssl and the executor conssl.cfg trust store, with TCP confined to the approved profile endpoint | Partial |
| Redis | 6379 | Direct TLS | ACL/password authentication over verified TLS | Delegated |
| Valkey | 6379 | Direct TLS | ACL/password authentication over verified TLS | Delegated |
| Clickhouse | 9440 | Direct TLS native plus verified HTTPS management | Basic or certificate-mapped HTTPS login, with a native challenge observed on the same server; direct profiles may identify a client-certificate-required native TLS listener after strict server verification | Partial |
| Elasticsearch | 9200 | Direct TLS HTTPS | strict Elasticsearch root identity with Basic, Bearer, Elasticsearch API-key, or mTLS authentication over certificate-verified, address-pinned HTTPS | Partial |
| Opensearch | 9200 | Direct TLS HTTPS | strict OpenSearch distribution identity with Basic, Bearer, or mTLS authentication over certificate-verified, address-pinned HTTPS | Partial |
| Neo4j | 7687 | Direct TLS bolt plus verified HTTPS management | Basic or Bearer on a certificate-verified HTTPS session that advertises the profile Bolt endpoint and confirms the current principal | Partial |
| Influxdb | 8086 | Direct TLS HTTPS | InfluxDB 3 Bearer or InfluxDB 2 Token authentication over certificate-verified, address-pinned HTTPS | Partial |
| Snowflake | 443 | Direct TLS HTTPS | database transport is credential-free; Snowflake bearer credentials are consumed only by the managed_database SQL API metadata collector | Delegated |
| Couchbase | 11207 | Direct TLS data service plus verified HTTPS management | HTTP Basic or mTLS on frozen endpoints with certificate, cluster UUID, account and advertised KV port checks; direct profiles support strict client-identity native TLS discovery before KV HELLO | Partial |
| Databricks | 443 | Direct TLS HTTPS thrift | SQL transport is credential-free; Databricks bearer credentials are consumed only by the managed_database Account API collector | Delegated |
| Trino | 8443 | Direct TLS HTTPS | Basic, Bearer, or mTLS authentication over verified HTTPS with an explicit Trino protocol user | Partial |
| Bigquery | 443 | Direct TLS HTTPS API | database transport is credential-free; Google bearer credentials are consumed only by the managed_database BigQuery API collector | Delegated |
| Dynamodb | 443 | Direct TLS HTTPS API | database transport is credential-free; AWS SigV4 credentials are consumed only by the managed_database DynamoDB control-plane collector | Delegated |
| Cosmosdb | 443 | Direct TLS HTTPS gateway | database transport is credential-free; Azure bearer credentials are consumed only by the managed_database Resource Provider collector | Delegated |
| Generic | 443 | Direct TLS | transport-only; no database credential is consumed | Unsupported |

## Cloud KMS

| Provider | What is read | Discovery | Automatic rotation |
| --- | --- | --- | --- |
| AWS | one configured AWS region; keys, aliases, key metadata, and applicable rotation status | Supported | Partial |
| Azure | one configured Azure Key Vault; logical keys, their current material and every listed historical version, protection metadata, enabled state and logical-key rotation policy | Supported | Partial |
| GCP | one configured GCP project; the selected location or every location enumerated through locations.list; key rings, logical keys and every listed key version with exact parent and current-primary identities | Supported | Partial |

## Secret managers

Secret managers are read for their metadata only: mounts, names, versions and rotation settings.

| Provider | What is read | How it connects |
| --- | --- | --- |
| Hashicorp vault | visible secrets-engine mounts plus bounded KV v1 names and KV v2 metadata/version history under admitted roots | certificate-verified TLS with frozen approved addresses; redirects, proxies, referrers, and cross-origin pagination are rejected |
| Openbao | Vault-compatible visible mounts plus bounded KV v1 names and KV v2 metadata/version history under admitted roots | certificate-verified TLS with frozen approved addresses; redirects, proxies, referrers, and cross-origin pagination are rejected |
| AWS secrets manager | one AWS region through ListSecrets, DescribeSecret, and ListSecretVersionIds | certificate-verified TLS with frozen approved addresses; redirects, proxies, referrers, and cross-origin pagination are rejected |
| Azure key vault | one Key Vault through list-secrets and list-secret-versions metadata routes | certificate-verified TLS with frozen approved addresses; redirects, proxies, referrers, and cross-origin pagination are rejected |
| GCP secret manager | one project through secrets.list and versions.list metadata routes | certificate-verified TLS with frozen approved addresses; redirects, proxies, referrers, and cross-origin pagination are rejected |

## Related

- [Scanning Fabric](README.md)
- [Configure scanner Nodes](configure-scanner-nodes.md)
