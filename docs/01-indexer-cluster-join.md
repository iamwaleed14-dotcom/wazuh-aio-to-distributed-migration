# 01 – Joining a new Indexer node to the existing cluster

**Goal:** add a new Wazuh Indexer VM (`node-2`, `<INDEXER_IP>`) to the existing single-node cluster running on the All-in-One VM (`node-1`, `<MANAGER_IP>`), so that data can later be moved to the new node.

## Certificates

One certificate set was generated covering every component of the target architecture:

| Name | Component | Address |
|---|---|---|
| `node-1` | Existing Indexer | `<MANAGER_IP>` |
| `node-2` | New Indexer | `<INDEXER_IP>` |
| `wazuh-1` | Existing Manager (Filebeat client cert) | `<MANAGER_IP>` |
| `dashboard` | New Dashboard | `<DASHBOARD_IP>` |

Each certificate was checked before use, without printing its contents:

```bash
openssl x509 -in <CERTIFICATE_FILE> -noout -subject -issuer
openssl x509 -in <CERTIFICATE_FILE> -noout -ext subjectAltName
openssl verify -CAfile <CA_CERTIFICATE> <CERTIFICATE_FILE>
```

> Transfer certificates and keys between VMs over a secure channel, and never commit them to Git.

## New node configuration (`/etc/wazuh-indexer/opensearch.yml` on node-2)

```yaml
network.host: "<INDEXER_IP>"
node.name: "node-2"
cluster.name: "wazuh-cluster"
discovery.seed_hosts:
  - "<MANAGER_IP>"
  - "<INDEXER_IP>"
```

`cluster.initial_cluster_manager_nodes` is **not** set on a node that joins an existing cluster. It is only used when bootstrapping a brand-new cluster.

## Symptoms

```text
cluster_manager_not_discovered_exception
ClusterManagerNotDiscoveredException[null]
HTTP 503 Service Unavailable
```

At the same time, a plain TCP test to the transport port succeeded:

```bash
nc -zv <MANAGER_IP> 9300
```

## Root causes

### 1. node-1 was bound to loopback

The All-in-One install had:

```yaml
network.host: 127.0.0.1
```

so node-1's transport port (9300) was reachable only locally, and node-2 could not form a cluster with it. node-1's `network.host` had to be changed to its LAN address so that the transport layer could reach it.

### 2. node-1 served the wrong transport certificate

The correct certificate existed on disk (`/etc/wazuh-indexer/certs/indexer.pem`, `CN=node-1`), but node-1's transport TLS setting still pointed to an older file (`wazuh-indexer.pem`, `CN=wazuh-indexer`). `openssl verify` returned `OK` for the file on disk, which hid the problem, because the running service wasn't using that file.

The certificate that is actually served can be checked like this:

```bash
openssl s_client -connect <MANAGER_IP>:9300 </dev/null 2>/dev/null \
  | openssl x509 -noout -subject
```

**Fix:** point node-1's transport certificate setting (`plugins.security.ssl.transport.pemcert_filepath`) to `indexer.pem`, then restart:

```bash
sudo systemctl restart wazuh-indexer
```

After the restart, the served certificate showed `CN = node-1`.

## Verification

```bash
curl -k -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cluster/health?pretty'
curl -k -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cat/nodes?v'
```

Result: `status: green`, 2 nodes, 2 data nodes, 424 active shards, 0 unassigned, cluster manager discovered.

## Notes

- **TCP is not TLS.** `nc` succeeding on 9300 only proves the port is open, not that the nodes trust each other.
- **Check what is served, not only what is on disk.** `openssl s_client` against the live port is the real test.
- **`localhost` may not work.** With `network.host` set to the node's IP, the HTTP port listens only on that IP, so `curl https://localhost:9200` fails with `Couldn't connect to server`. Use the IP:

  ```bash
  sudo ss -tlnp | grep 9200
  ```
