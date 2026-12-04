# Wazuh All-in-One → Distributed Migration

A real-world migration of a production **Wazuh 4.14 All-in-One** deployment into a **distributed architecture**, done without reinstalling the Wazuh Manager, losing agent enrollments, or breaking existing SOAR integrations.

This repository documents every phase as a runbook: what broke, how the root cause was proven, the exact commands used, and how each step was verified.

> All IP addresses, hostnames and usernames are replaced with placeholders. No passwords, API keys, certificates or private keys are included.

---

## Architecture

**Before:** one VM running Wazuh Manager, Wazuh Indexer, Wazuh Dashboard and Filebeat.

**After:**

```mermaid
flowchart LR
    AG["Wazuh agents"] -->|"1514 / 1515"| M["Wazuh Manager + Filebeat<br/>MANAGER_IP"]
    M -->|"Filebeat alerts (9200)"| I["Wazuh Indexer node-2<br/>INDEXER_IP"]
    M -->|"Indexer connector: inventory and vulnerability state (9200)"| I
    D["Wazuh Dashboard<br/>DASHBOARD_IP"] -->|"9200"| I
    D -->|"Wazuh API (55000)"| M
    M -->|"integratord"| T["TheHive / IRIS<br/>THEHIVE_IRIS_IP"]
```

| Placeholder | Role |
|---|---|
| `<MANAGER_IP>` | Original All-in-One VM; now Wazuh Manager + Filebeat only |
| `<INDEXER_IP>` | New Wazuh Indexer (node-2), now a single-node cluster |
| `<DASHBOARD_IP>` | New Wazuh Dashboard |
| `<THEHIVE_IRIS_IP>` | Existing TheHive and IRIS integrations |
| `<ADMIN_USER>` | An Indexer user with administrative rights |

## Versions

| Component | Version |
|---|---|
| Wazuh Manager / Indexer / Dashboard | 4.14.11 (`4.14.11-1` packages) |
| OpenSearch engine | 2.19.7 (the root API reports `7.10.2` for compatibility) |
| OS on new VMs | Ubuntu Server 24.04.5 LTS |

## Migration phases

| # | Runbook | Summary |
|---|---|---|
| 1 | [Join a new Indexer node](docs/01-indexer-cluster-join.md) | Loopback binding and a wrong transport certificate path blocked cluster formation |
| 2 | [Dashboard 503: "server is not ready yet"](docs/02-dashboard-503-keystore.md) | A stale password in the Dashboard **keystore** silently overrode `opensearch_dashboards.yml` |
| 3 | [Filebeat and Manager Indexer Connector](docs/03-filebeat-and-manager-connector.md) | Two separate data paths, each redirected and verified independently |
| 4 | [Move all data off the old node](docs/04-move-data-off-old-node.md) | `auto_expand_replicas`, allocation filtering and shard relocation |
| 5 | [Decommission the old Indexer and Dashboard](docs/05-decommission-old-indexer-dashboard.md) | Voting exclusion, safe stop, package removal, config cleanup, restart test |
| 6 | [Integrations status](docs/06-integrations-status.md) | Test-alert method and findings for TheHive, IRIS and OpenVAS |
| – | [Lessons learned](docs/lessons-learned.md) | The non-obvious findings worth knowing before you start |

## Final state

| Check | Result |
|---|---|
| Indexer cluster | GREEN, 1 node, 229/229 primary shards, 0 unassigned |
| Indexer restart test | Node elects itself cluster manager and returns GREEN |
| Filebeat → new Indexer | Alerts indexed continuously, including after the old node was stopped |
| Manager connector → new Indexer | All `wazuh-states-*` indices present, no connector errors after the switch |
| New Dashboard | Login, agents, alerts, inventory and vulnerabilities load |
| Old Indexer and Dashboard | Data moved, services stopped, packages purged (configs backed up) |
| Wazuh Manager, agents, rules, integrations | Untouched |

Open items are listed in [Integrations status](docs/06-integrations-status.md).

## Approach

- **Evidence before change.** Every fix was preceded by a read-only check that proved the cause.
- **One step at a time,** with verification after every change.
- **Backups before edits,** and a rollback written down before each change.
- **Never trust a single signal.** A green cluster, an HTTP 200 or a "service active" was never treated as proof on its own.

## Disclaimer

This documents one specific environment. Test in your own lab before applying anything to production, and check the official Wazuh documentation for your version.
