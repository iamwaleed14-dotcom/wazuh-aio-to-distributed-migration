# 05 – Decommissioning the old Indexer and Dashboard

**Precondition:** node-1 holds 0 shards (see [phase 04](04-move-data-off-old-node.md)).

## 1. Check node roles and the current cluster manager

```bash
curl -sk -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cat/nodes?v&h=name,ip,node.role,cluster_manager'
```

```text
name   node.role cluster_manager
node-1 dimr      *
node-2 dimr      -
```

node-2 is cluster-manager eligible (`m`), but node-1 was the elected manager. In a two-node cluster, simply stopping the manager can leave the other node unable to win an election.

## 2. Hand leadership to node-2 with a voting exclusion

```bash
curl -sk -u <ADMIN_USER> -X POST \
  'https://<INDEXER_IP>:9200/_cluster/voting_config_exclusions?node_names=node-1' \
  -w '\nHTTP %{http_code}\n'
```

Expected: `HTTP 200`. Checking again with `_cat/nodes` showed `*` on **node-2** within seconds.

**Rollback:** `DELETE /_cluster/voting_config_exclusions`

## 3. Make sure nothing still points at the old Indexer

On the Manager VM:

```bash
sudo grep -rn "9200" /etc/filebeat/filebeat.yml /var/ossec/etc/ossec.conf \
  /var/ossec/integrations/ /etc/cron* /var/spool/cron/ 2>/dev/null
```

Only `<INDEXER_IP>:9200` appeared, in `filebeat.yml` and in the `<indexer>` block. No integration script or cron job used the old Indexer.

## 4. Stop the old services (Manager VM only)

```bash
sudo systemctl stop wazuh-dashboard wazuh-indexer
```

Wazuh Manager and Filebeat keep running.

### Verify immediately

```bash
# Cluster on its own
curl -sk -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cluster/health?filter_path=status,number_of_nodes,active_primary_shards,unassigned_shards&pretty'
```

Result: `green`, 1 node, 229 primaries, 0 unassigned.

```bash
# Latest alert timestamp, proving Filebeat still writes
curl -sk -u <ADMIN_USER> \
  'https://<INDEXER_IP>:9200/wazuh-alerts-4.x-*/_search?size=1&sort=timestamp:desc&filter_path=hits.hits._source.timestamp&pretty'
```

The timestamp was later than the moment the old node was stopped.

```bash
# Manager connector: no new warnings since the switch
sudo grep "No available server" /var/ossec/logs/ossec.log | tail -n 3
```

In the Dashboard, alerts, agents, inventory and vulnerabilities all loaded.

## 5. Remove the old packages

Back up the old configs and certificates, and restrict the archive because it contains private keys:

```bash
sudo tar -czf /root/old-indexer-dashboard-backup.tar.gz /etc/wazuh-indexer /etc/wazuh-dashboard
sudo chmod 600 /root/old-indexer-dashboard-backup.tar.gz
```

Dry run first. The list must contain **only** these two packages:

```bash
sudo apt-get -s purge wazuh-indexer wazuh-dashboard | grep -E '^(Purg|Remv)'
```

```text
Purg wazuh-dashboard [4.14.11-1]
Purg wazuh-indexer [4.14.11-1]
```

Then remove them:

```bash
sudo apt-get purge wazuh-indexer wazuh-dashboard
sudo systemctl is-active wazuh-manager filebeat
```

About 2.2 GB were freed. dpkg leaves `/var/lib/wazuh-indexer`, `/var/log/wazuh-indexer` and `/etc/wazuh-indexer` behind; they can be deleted later.

## 6. Clean up temporary cluster settings

```bash
curl -sk -u <ADMIN_USER> -X DELETE \
  'https://<INDEXER_IP>:9200/_cluster/voting_config_exclusions' -w '\nHTTP %{http_code}\n'

curl -sk -u <ADMIN_USER> -X PUT 'https://<INDEXER_IP>:9200/_cluster/settings' \
  -H 'Content-Type: application/json' \
  -d '{"persistent":{"cluster.routing.allocation.exclude._name":null}}'
```

The second command returns `"persistent":{}`.

## 7. Remove the old node from discovery on node-2

```bash
sudo cp -p /etc/wazuh-indexer/opensearch.yml /etc/wazuh-indexer/opensearch.yml.bak
sudo sed -i '/^\s*- "<MANAGER_IP_ESCAPED>"\s*$/d' /etc/wazuh-indexer/opensearch.yml
sudo ls -l /etc/wazuh-indexer/opensearch.yml   # owner must still be wazuh-indexer
```

Here `<MANAGER_IP_ESCAPED>` is the Manager IP with dots escaped, for example `10\.0\.0\.10`.

Result:

```yaml
discovery.seed_hosts:
  - "<INDEXER_IP>"
```

> `sudo ls /etc/wazuh-indexer/opensearch.yml*` fails because the shell expands `*` as your user, who cannot read the directory. List the files by their full names instead.

## 8. Restart test

```bash
sudo systemctl restart wazuh-indexer && sudo systemctl is-active wazuh-indexer
```

After the restart: `green`, 1 node, 229 primaries, 0 unassigned. Filebeat reconnected on its own, and new alerts appeared within a minute.

## Notes

- **Order matters:** move the data, then hand over leadership, then stop. Never the other way round.
- **Dry-run every `apt purge`** on a VM that hosts other Wazuh components.
- **Test a restart** right after the config change, while you're still watching, rather than finding out at the next unplanned reboot.
