# 06 – Integrations status

`wazuh-integratord` runs on the Manager and reads alerts locally. It doesn't depend on the Indexer, so moving the Indexer cannot break TheHive or IRIS delivery by itself.

| Integration | Trigger level | Status |
|---|---|---|
| TheHive (`custom-w2thive`) | ≥ 8 | ⚠️ Failing: exit status 1, investigation open |
| IRIS (`custom-iris.py`) | ≥ 7 | No errors logged; delivery to be confirmed in the IRIS UI |
| OpenVAS | – | Integration method not yet documented |

## Test-alert method

Generate a harmless level-10 alert (rule 5712, *sshd: brute force trying to get access*) on the Manager. It uses a reserved documentation IP and an obvious test username:

```bash
for i in $(seq 1 10); do
  logger -t sshd "Failed password for invalid user wazuhtest from 203.0.113.50 port 51000 ssh2"
  sleep 1
done
```

Confirm that the alert was raised:

```bash
sudo grep wazuhtest /var/ossec/logs/alerts/alerts.json | grep -c '"id":"5712"'
```

Check for integration errors. `integratord` logs only failures, so silence means success:

```bash
sudo grep -i "integratord" /var/ossec/logs/ossec.log | tail -n 5
```

## TheHive findings so far

- Older errors showed `ReadTimeout` (15 s) to TheHive, which was a temporary slowdown on TheHive's side. TheHive's status endpoint now answers quickly:

  ```bash
  curl -s -o /dev/null --max-time 20 -w "%{http_code} %{time_total}s\n" http://<THEHIVE_IRIS_IP>:9000/api/status
  ```

- The test alert produced `Unable to run integration for custom-w2thive`, `Exit status was: 1`, with **empty output**.
- `/var/ossec/logs/integrations.log` was empty, so the script doesn't log there.
- **Next:** check the script files, permissions and interpreter in `/var/ossec/integrations/`.

## Housekeeping

- Delete the `wazuhtest` test alerts in TheHive and IRIS.
- Rotate the TheHive and IRIS API keys if they were ever exposed in logs or screenshots.
