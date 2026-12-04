# 02 – Dashboard 503: "Wazuh dashboard server is not ready yet"

## Symptoms

The new Dashboard (`https://<DASHBOARD_IP>`) returned **HTTP 503** with *"Wazuh dashboard server is not ready yet"*.

Dashboard log:

```text
Starting saved objects migrations
Waiting until all OpenSearch nodes are compatible with OpenSearch Dashboards before starting saved objects migrations...
Unable to retrieve version information from OpenSearch nodes.
[ResponseError]: Response Error
```

## What was already ruled out

From the Dashboard VM, running as the `wazuh-dashboard` user with the `kibanaserver` credentials from `opensearch_dashboards.yml`, every manual request returned **HTTP 200**:

- `GET /`
- `GET /_cluster/health`
- `GET /_nodes?filter_path=nodes.*.version,nodes.*.http.publish_address,nodes.*.ip` (the exact request the version check makes)

Both nodes reported engine version `2.19.7`. Roles for `kibanaserver` were correct, TLS worked, and adding extra monitoring permissions changed nothing.

## Reading the error correctly

- With `optimizedHealthcheck` unset, `ensure_opensearch_version.js` calls `nodes.info()` without a metric, so the request is the same `/_nodes?filter_path=...` already tested by hand. The request format and the version logic were therefore not the problem.
- The OpenSearch JS client builds `ResponseError.message` from the JSON error type in the response body. A 403 from the security plugin would show `security_exception`. A **generic "Response Error"** appears when the body is not JSON, which is what the security plugin returns on a **401 for bad Basic-auth credentials** (plain text `Unauthorized`).
- The version check catches the error and reports it only as *"Unable to retrieve version information"*.

So the Dashboard process was sending **different credentials** from the ones used in the manual tests.

## Root cause: the Dashboard keystore

Wazuh's installer stores `opensearch.username` and `opensearch.password` in the **Dashboard keystore**, and keystore values **override** `opensearch_dashboards.yml`.

The new Dashboard had been installed separately, so its keystore held the `kibanaserver` password generated for *that* install, which didn't match the existing cluster's security index.

### Evidence

On the Dashboard VM (lists key names only, never values):

```bash
sudo -u wazuh-dashboard /usr/share/wazuh-dashboard/bin/opensearch-dashboards-keystore list
```

```text
opensearch.username
opensearch.password
```

On the Indexer that the Dashboard connects to:

```bash
sudo grep -i "authentication finally failed" /var/log/wazuh-indexer/wazuh-cluster.log | tail -n 5
```

```text
[WARN ][o.o.s.a.BackendRegistry] [node-2] Authentication finally failed for kibanaserver from <DASHBOARD_IP>:43150
```

The same message repeated every ~2.5 seconds, matching the version-check retry loop.

## Fix

No password was reset, and nothing changed on the Indexer.

1. Back up the keystore:

   ```bash
   sudo cp -p /etc/wazuh-dashboard/opensearch_dashboards.keystore \
     /etc/wazuh-dashboard/opensearch_dashboards.keystore.bak
   ```

2. Overwrite only the password key with the `kibanaserver` password that works against the cluster (typed at the prompt, without quotes, so it stays out of shell history):

   ```bash
   sudo -u wazuh-dashboard /usr/share/wazuh-dashboard/bin/opensearch-dashboards-keystore \
     add opensearch.password --force
   ```

3. Restart the Dashboard. The keystore is read only at startup.

   ```bash
   sudo systemctl restart wazuh-dashboard
   ```

**Rollback:** copy the `.bak` file back and restart.

## Result

After about a minute, the login page loaded. Log in with the **existing cluster's** admin credentials; passwords generated during the new VM installs are not valid for the existing cluster.

The Wazuh app was then checked against the Manager API (`<MANAGER_IP>:55000`), and agents were visible.

## Notes

- If the `kibanaserver` password is ever changed, **update the keystore too**, or this failure returns.
- When a manual `curl` works but the service fails, compare the *credentials the service really uses*, not only the config file.
