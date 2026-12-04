# Lessons learned

1. **The Dashboard keystore overrides `opensearch_dashboards.yml`.** If a manual `curl` with the yml credentials works but the Dashboard can't connect, run `opensearch-dashboards-keystore list`. A separately installed Dashboard brings its own generated `kibanaserver` password.

2. **A generic `Response Error` from the Dashboard usually means a 401.** Security-plugin 403s carry a JSON `security_exception`, and bad Basic-auth credentials get a plain-text body. Look for `Authentication finally failed for <user> from <ip>` in the Indexer log.

3. **`auto_expand_replicas` silently overrides `number_of_replicas`.** Wazuh alert indices and several system indices use it. A manual change to 0 replicas is undone within seconds, and that same behaviour is what lets a cluster shrink to one node and stay green.

4. **Green is not the same as safe.** A cluster with 0-replica indices is green while holding only one copy of each shard. Check `_cat/allocation` before stopping any node.

5. **Move the data, then hand over leadership, then stop.** Use `cluster.routing.allocation.exclude._name`, wait for 0 shards, then `voting_config_exclusions`, and only then stop the node.

6. **TCP reachability is not cluster membership.** `nc -z` on 9300 proves the port is open, but the nodes may still reject each other's TLS certificates. Check the certificate actually served with `openssl s_client`.

7. **Two data paths from the Manager.** Filebeat sends alerts, and the Manager's Indexer Connector (`<indexer>` in `ossec.conf`) sends inventory and vulnerability state. Each needs its own change and its own verification.

8. **Check log timestamps against your restart time.** Most "errors" seen during the migration were from before the fix.

9. **`localhost` isn't always the Indexer.** With `network.host` set to a LAN IP, `https://localhost:9200` refuses connections. Use `ss -tlnp` to see where it listens.

10. **`sudo` doesn't expand your wildcards.** `sudo ls /restricted/dir/*` fails, because your own shell expands `*` before `sudo` runs.

11. **After `sed -i` on a service config, check the file owner.** A wrong owner only shows up at the next restart.

12. **Dry-run package removal** (`apt-get -s purge`) on any VM that hosts several Wazuh components.

13. **A single-node Indexer has a single copy of your data.** Plan snapshots, or a three-node cluster as the endpoint count grows.
