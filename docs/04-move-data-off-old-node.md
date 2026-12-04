# 04 – Moving all data off the old node

Before node-1 could be stopped, every shard had to live on node-2. Stopping a node that still holds the only copy of a shard makes that data unavailable, and the cluster turns RED.

## 1. Look at the starting point

```bash
curl -sk -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cat/allocation?v'
```

```text
shards disk.indices disk.avail node
   212        1.9gb     48.2gb node-1
   212        1.9gb     82.2gb node-2
```

424 shards in total, but only 229 primaries. So some indices had 1 replica (a copy on each node) and others had 0 (a single copy on one node). node-2 had plenty of free disk.

```bash
# How many indices have 0 vs 1 replica (including hidden system indices)
curl -sk -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cat/indices?h=rep&expand_wildcards=all' \
  | sort | uniq -c
```

```text
     34 0
     69 1
```

```bash
# Which indices have 1 replica, grouped by name pattern
curl -sk -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cat/indices?h=rep,index&expand_wildcards=all' \
  | awk '$1==1{print $2}' | sed 's/[0-9.]*$//' | sort | uniq -c
```

```text
     63 wazuh-alerts-4.x-
      1 .kibana_
      1 .opendistro_security
      1 .opendistro-reports-definitions
      1 .opendistro-reports-instances
      1 .opensearch-observability
      1 .plugins-ml-config
```

## 2. Why did the alert indices have 1 replica?

The `wazuh` index template sets `number_of_replicas: 0`, yet even today's alert index had 1 replica. The checks that followed:

| Check | Result |
|---|---|
| Legacy templates (`_template`) | `wazuh` template: 0 replicas |
| Composable templates (`_index_template`) | Only `wazuh-states-*` templates, all 0 replicas |
| ISM policy (`_plugins/_ism/explain/<index>`) | None (`policy_id: null`) |

A manual `PUT <index>/_settings {"number_of_replicas":0}` was **reverted automatically within a minute**: the replicas came back.

The real reason was this:

```bash
curl -sk -u <ADMIN_USER> \
  'https://<INDEXER_IP>:9200/wazuh-alerts-4.x-*,.kibana*,.opendistro*,.opensearch-observability,.plugins-ml-config/_settings?filter_path=*.settings.index.auto_expand_replicas&expand_wildcards=all&pretty'
```

| Indices | `auto_expand_replicas` |
|---|---|
| `wazuh-alerts-*`, `.kibana_1` | `0-1` |
| Reports, observability | `0-2` |
| `.opendistro_security`, `.plugins-ml-config` | `0-all` |

`auto_expand_replicas` makes OpenSearch manage the replica count by the number of eligible nodes, overriding `number_of_replicas`. With two nodes it keeps 1 replica; with one node it drops to 0 automatically.

**Conclusion:** no replica settings need to be changed by hand. Only the single-copy (0-replica) indices on node-1 needed moving.

## 3. Exclude node-1 from holding data

```bash
curl -sk -u <ADMIN_USER> -X PUT 'https://<INDEXER_IP>:9200/_cluster/settings' \
  -H 'Content-Type: application/json' \
  -d '{"persistent":{"cluster.routing.allocation.exclude._name":"node-1"}}'
```

What happens next:

- Auto-expand indices see only one eligible node and drop to 0 replicas, keeping their copy on node-2.
- 0-replica shards on node-1 are **copied to node-2 first**, and removed from node-1 only once the copy is complete.
- Nothing is stopped or restarted.

**Rollback:** set the same setting to `null`.

## 4. Watch the relocation

```bash
curl -sk -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cluster/health?filter_path=status,active_primary_shards,relocating_shards,unassigned_shards&pretty'
curl -sk -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cat/allocation?v'
```

During the move: `status: green`, `relocating_shards: 2`, 229 primaries active. By default, OpenSearch relocates two shards at a time.

Final result (about 1.9 GB, a few minutes):

```text
shards disk.indices node
     0           0b node-1
   229          2gb node-2
```

## Notes

- **Check `auto_expand_replicas` before changing replica counts.** It silently overrides manual settings.
- **"Green" does not mean "safe to stop a node".** With 0 replicas, the cluster is green while holding just one copy of each shard.
- **Two copies of one shard can never sit on the same node.** Excluding a node and letting auto-expand drop the replicas is cleaner than moving shards one by one.
