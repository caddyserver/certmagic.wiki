This page contains a community-contributed list of known [Storage](https://godoc.org/github.com/mholt/certmagic#Storage) implementations for CertMagic.

From the README:

> The notion of a "cluster" or "fleet" of instances that may be serving the same site and sharing certificates, etc, is tied to storage. Simply, any instances that use the same storage facilities are considered part of the cluster. So if you deploy 100 instances of CertMagic behind a load balancer, they are all part of the same cluster if they share the same storage configuration. Sharing storage could be mounting a shared folder, or implementing some other distributed storage system such as a database server or KV store.

This table gives the link to each implementation, along with what it uses for its storage mechanism and any requirements for using the implementation.

| **Name and link** | **Storage mechanism** | **Requirements** |
|---|---|---|
| **[FileStorage](https://godoc.org/github.com/mholt/certmagic#FileStorage)**<br>(default) | File system | A folder with read+write permissions |
| **[Caddy-TLSConsul](https://github.com/pteich/caddy-tlsconsul)**  |  Consul K/V |  Consul  |
| **[magicstorage - S3Storage](https://github.com/securityclippy/magicstorage)**  |  S3 |  AWS  |
| **[S3Store](https://github.com/aymanbagabas/s3store)**  |  S3 |  AWS v2  |
| **[caddy-storage-redis](https://github.com/pberkel/caddy-storage-redis)**  |  Redis |  Redis  |
| **[badgerstorage](https://github.com/oyato/certmagic-badgerstorage)**  |  [Badger](https://github.com/dgraph-io/badger) | [Badger v2](https://github.com/dgraph-io/badger) |
| **[DDBCertStorage](https://github.com/twharmon/ddbcertstorage)** | Amazon DynamoDB | AWS |
| **[DynamoDB](https://github.com/silinternational/certmagic-storage-dynamodb)** | Amazon DynamoDB | AWS |
| **[Generic S3](https://github.com/thomersch/certmagic-generic-s3)** | S3 (w/ optional client-side encryption using secretbox) | Any S3-alike provider |
| **[Certmagic S3](https://github.com/ss098/certmagic-s3)**  | S3 Compatible Storage | S3 Compatible Storage |
| **[certmagic-storage-crdb](https://github.com/maragudk/certmagic-storage-crdb)**  | [CockroachDB](https://www.cockroachlabs.com) (SQL) | CockroachDB |
| **[certmagic-mongodb](https://github.com/gumlet/certmagic-mongodb)**  | [MongoDB](https://www.mongodb.com) | MongoDB |
| **[CertMagic SQL Storage](https://github.com/travisjeffery/certmagic-sqlstorage)** | SQL storage| RDB like Postgres |
| **[NATS KV](https://github.com/HeavyHorst/certmagic-nats)** | NATS Key/Value Store | Jetstream enabled Nats cluster/installation |
| **[certmagic-sqlstorage](https://github.com/yroc92/postgres-storage)** | PostgreSQL | PostgreSQL |
| **[certmagic-azureblob](https://github.com/WebedMJ/certmagic-azureblob)** | Azure Blob Storage | Azure general-purpose v2 storage account |
| **[pgxmagic](https://github.com/iamcalledrob/pgxmagic)** | Postgres via [pgx](https://github.com/jackc/pgx) driver | Existing pgxpool connection pool |
| **[certmagic-sqlite](https://github.com/rsclarke/certmagic-sqlite)** | SQLite | read+write permissions to database on disk |