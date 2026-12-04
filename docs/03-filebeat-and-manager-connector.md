# 03 – Filebeat and the Manager Indexer Connector

The Wazuh Manager sends data to the Indexer through **two independent paths**. Both had to be redirected to the new Indexer and verified separately.

| Path | What it sends | Config |
|---|---|---|
| Filebeat | Alerts (`wazuh-alerts-*`) | `/etc/filebeat/filebeat.yml` |
| Manager Indexer Connector | Inventory and vulnerability state (`wazuh-states-*`) | `<indexer>` block in `/var/ossec/etc/ossec.conf` |

## Filebeat

Backup first:

```bash
sudo cp -p /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.backup
```

Change the output hosts to the new Indexer only, keeping the existing credentials and certificate paths:

```yaml
output.elasticsearch.hosts:
  - "<INDEXER_IP>:9200"

output.elasticsearch:
  protocol: https
  username: ${username}
  password: ${password}
  ssl.certificate_authorities:
    - /etc/filebeat/certs/root-ca.pem
  ssl.certificate: "/etc/filebeat/certs/wazuh-server.pem"
  ssl.key: "/etc/filebeat/certs/wazuh-server-key.pem"
```

Validate and restart:

```bash
sudo filebeat test config
sudo filebeat test output
sudo systemctl restart filebeat
sudo systemctl is-active filebeat
```

**Verified:** `Config OK`, the output test passed including the TLS handshake, and new alerts appeared in the new Dashboard under Threat Hunting / Events.

## Manager Indexer Connector

Backup first:

```bash
sudo cp -a /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.backup
```

Change only the host, keeping all SSL paths:

```xml
<indexer>
  <enabled>yes</enabled>
  <hosts>
    <host>https://<INDEXER_IP>:9200</host>
  </hosts>
  <ssl>
    <certificate_authorities>
      <ca>/etc/filebeat/certs/root-ca.pem</ca>
    </certificate_authorities>
    <certificate>/etc/filebeat/certs/wazuh-server.pem</certificate>
    <key>/etc/filebeat/certs/wazuh-server-key.pem</key>
  </ssl>
</indexer>
```

Validate and restart:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
sudo systemctl is-active wazuh-manager
```

### Verification

**1. Did the connector initialize?**

```bash
sudo grep -E "No available server|indexer-connector" /var/ossec/logs/ossec.log | tail -n 10
```

Every line after the restart read `IndexerConnector initialized successfully for index: wazuh-states-...`. The `No available server` warnings all came from **before** the restart, while the old connection was shutting down. Always compare warning timestamps with the restart time.

Initialization requires a working connection and authentication, so the connector's stored credentials (in `wazuh-keystore`) were also confirmed to be correct. No keystore change was needed.

**2. Do the state indices exist and hold data?**

```bash
curl -k -u <ADMIN_USER> 'https://<INDEXER_IP>:9200/_cat/indices/wazuh-states-*?v'
```

All 14 indices were present and `green`, with documents. Non-zero `docs.deleted` showed they were being updated over time.

## Notes

- **`Unauthorized` is not a TLS failure.** A `curl` with a valid client certificate but no `-u` returns `Unauthorized`, which only proves TLS worked.
- **The Manager logs are in `/var/ossec/logs/ossec.log`,** not only in the systemd journal.
- **While both nodes are in the same cluster,** seeing the indices doesn't prove which host received the writes. The real proof came after the old node was stopped (phase 05): alerts and state updates kept arriving.
