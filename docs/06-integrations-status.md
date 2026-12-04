  # 06 – Integrations: verification after the migration

All integrations were checked after the migration and **work correctly** with the new distributed setup.

| Integration | Runs on | Trigger level | Status |
|---|---|---|---|
| TheHive (`custom-w2thive`) | Manager (`wazuh-integratord`) | ≥ 8 | ✅ Alerts delivered |
| IRIS (`custom-iris.py`) | Manager (`wazuh-integratord`) | ≥ 7 | ✅ Alerts delivered |
| OpenVAS | Separate VM | – | ✅ Working |

## Why the migration doesn't affect TheHive and IRIS

`wazuh-integratord` runs on the Manager and reads alerts **locally** on the Manager. It doesn't query the Indexer. So moving or removing the Indexer cannot break these integrations, as long as the Manager and its `<integration>` blocks in `ossec.conf` are left untouched.

Before the old Indexer was removed, the Manager was also searched for any integration script or cron job still pointing at it:

```bash
sudo grep -rn "9200" /etc/filebeat/filebeat.yml /var/ossec/etc/ossec.conf \
  /var/ossec/integrations/ /etc/cron* /var/spool/cron/ 2>/dev/null
```

Only the new Indexer (`<INDEXER_IP>:9200`) appeared, in `filebeat.yml` and in the Manager connector block.

## How to test the integrations

### 1. Check that the target is reachable

TheHive's status endpoint needs no API key:

```bash
curl -s -o /dev/null --max-time 20 -w "%{http_code} %{time_total}s\n" \
  http://<THEHIVE_IRIS_IP>:9000/api/status
```

Expected: `200`, well under the script's timeout.

### 2. Generate a harmless test alert

This creates a level-10 alert (rule 5712, *sshd: brute force trying to get access*), which is above both thresholds. It uses a reserved documentation IP and an obvious test username:

```bash
for i in $(seq 1 10); do
  logger -t sshd "Failed password for invalid user wazuhtest from 203.0.113.50 port 51000 ssh2"
  sleep 1
done
```

### 3. Confirm the alert was raised

```bash
sudo grep wazuhtest /var/ossec/logs/alerts/alerts.json | grep -c '"id":"5712"'
```

A result of `1` or more means the alert exists and was handed to `integratord`.

### 4. Check for integration errors

`integratord` logs **only failures**, so no new lines after the test means success:

```bash
sudo grep -i "integratord" /var/ossec/logs/ossec.log | tail -n 5
```

### 5. Confirm delivery in the target applications

Open TheHive and IRIS and look for the *sshd: brute force* alert with user `wazuhtest` from `203.0.113.50`. Delete the test alerts afterwards.

## Troubleshooting tips

- **`ReadTimeout`** in `ossec.log` means the target answered too slowly. Check the target application's health with the status request above.
- **`Exit status was: 1` with empty output** means the script failed without printing a reason. Check the script files, their owner and permissions, and the interpreter in `/var/ossec/integrations/`.
- `/var/ossec/logs/integrations.log` is only used if the script writes to it, so an empty file there proves nothing.

## Security note

Never put real API keys in documentation or screenshots. If a key was ever exposed in logs or troubleshooting output, rotate it in TheHive or IRIS and update the `<api_key>` in `ossec.conf`.

