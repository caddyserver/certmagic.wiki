This page contains a community-contributed list of known [Storage](https://godoc.org/github.com/mholt/certmagic#Storage) implementations for CertMagic.

From the README:

> The notion of a "cluster" or "fleet" of instances that may be serving the same site and sharing certificates, etc, is tied to storage. Simply, any instances that use the same storage facilities are considered part of the cluster. So if you deploy 100 instances of CertMagic behind a load balancer, they are all part of the same cluster if they share the same storage configuration. Sharing storage could be mounting a shared folder, or implementing some other distributed storage system such as a database server or KV store.

This table gives the link to each implementation, along with what it uses for its storage mechanism, any requirements for using the implementation, and for those using Caddy, the required value of the `CADDY_CLUSTERING` environment variable. The notes column should only be used to mention significant or user-impacting things.

| **Name and link** | **Default** | **Storage mechanism** | **Requirements** | **CADDY_CLUSTERING** | **Notes** |
|---|---|---|---|---|---|
| **[FileStorage](https://godoc.org/github.com/mholt/certmagic#FileStorage)**  |  &#10004;  | File system | A folder with read+write permissions |   |   |
| **[Caddy-TLSConsul](https://github.com/pteich/caddy-tlsconsul)**  |   | Consul K/V |  Consul  | `consul`  |
