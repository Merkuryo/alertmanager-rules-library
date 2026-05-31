# alertmanager-rules-library

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Prometheus](https://img.shields.io/badge/Prometheus-v2.51-orange?logo=prometheus)](https://prometheus.io)
[![Alertmanager](https://img.shields.io/badge/Alertmanager-v0.27-orange?logo=prometheus)](https://prometheus.io/docs/alerting/latest/alertmanager/)
[![YAML Valid](https://img.shields.io/badge/YAML-valid-brightgreen)](rules/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A production-grade library of Prometheus alerting rules covering infrastructure nodes, Kubernetes clusters, and application-layer telemetry. Comes with a fully-wired Alertmanager configuration featuring Slack, email, and PagerDuty routing, plus a Docker Compose stack for local testing.

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Loading Rules into Prometheus](#loading-rules-into-prometheus)
- [Alerts Reference](#alerts-reference)
  - [Node Alerts](#node-alerts-node-alertsyaml)
  - [Kubernetes Alerts](#kubernetes-alerts-kubernetes-alertsyaml)
  - [Application Alerts](#application-alerts-application-alertsyaml)
- [Severity Levels](#severity-levels)
- [Alertmanager Routing](#alertmanager-routing)
- [Customization](#customization)
- [Testing Alerts Locally](#testing-alerts-locally)
- [License](#license)

---

## Overview

This library provides:

- **40+ battle-tested alerting rules** organized into three rule files.
- **Inhibition rules** that suppress lower-priority alerts when a higher-severity alert is already firing (e.g., `CriticalCPUUsage` silences `HighCPUUsage` on the same instance).
- **Runbook annotations** on every alert — replace `runbooks.example.com` with your own runbook URL base.
- **Alertmanager configuration** with multi-channel routing (Slack, email, PagerDuty, Telegram).
- **Docker Compose** stack for local end-to-end testing without any external dependencies.

---

## Quick Start

```bash
git clone https://github.com/youruser/alertmanager-rules-library.git
cd alertmanager-rules-library

# Copy and adjust environment variables
cp .env.example .env
# Edit .env: set SLACK_WEBHOOK_URL, SMTP_PASSWORD, etc.

# Start the full monitoring stack
docker compose up -d

# Verify services are healthy
docker compose ps
```

| Service        | URL                        | Purpose                        |
|----------------|----------------------------|--------------------------------|
| Prometheus     | http://localhost:9090      | Metrics collection & rule eval |
| Alertmanager   | http://localhost:9093      | Alert routing & notification   |
| Node Exporter  | http://localhost:9100      | Host metrics                   |

> **Telegram bot** is opt-in. Start it with `docker compose --profile telegram-bot up -d`.

---

## Loading Rules into Prometheus

Add the following to your `prometheus.yml` (or merge with the provided [`prometheus.yml`](prometheus.yml)):

```yaml
rule_files:
  - "/etc/prometheus/rules/node-alerts.yaml"
  - "/etc/prometheus/rules/kubernetes-alerts.yaml"
  - "/etc/prometheus/rules/application-alerts.yaml"
```

Mount or copy the `rules/` directory to `/etc/prometheus/rules/` inside the Prometheus container.  
After updating rules, reload Prometheus without restarting:

```bash
curl -X POST http://localhost:9090/-/reload
```

---

## Alerts Reference

### Node Alerts (`node-alerts.yaml`)

| Alert Name | Severity | Description | Threshold |
|---|---|---|---|
| `NodeDown` | critical | Node exporter unreachable | 2 min |
| `HighCPUUsage` | warning | CPU idle rate indicates high load | > 85% for 5 min |
| `CriticalCPUUsage` | critical | CPU near saturation | > 95% for 2 min |
| `HighMemoryUsage` | warning | Available memory low | > 90% for 5 min |
| `CriticalMemoryUsage` | critical | System near OOM | > 97% for 2 min |
| `DiskSpaceLow` | warning | Filesystem usage high | > 85% for 5 min |
| `DiskSpaceCritical` | critical | Filesystem almost full | > 95% for 2 min |
| `DiskWillFillIn4Hours` | warning | Linear prediction: disk full in 4 h | `predict_linear` over 1 h |
| `DiskWillFillIn1Hour` | critical | Linear prediction: disk full in 1 h | `predict_linear` over 30 min |
| `HighLoadAverage` | warning | Load average per CPU high | > 2.0 for 5 min |
| `SystemdServiceFailed` | warning | Systemd unit entered failed state | 2 min |
| `OOMKillDetected` | critical | Kernel OOM killer fired | Immediate |
| `NetworkReceiveErrors` | warning | High rate of receive errors on NIC | > 1% error ratio |
| `HighDiskLatency` | warning | High average disk read latency | > 100 ms |

### Kubernetes Alerts (`kubernetes-alerts.yaml`)

#### Pods

| Alert Name | Severity | Description | Threshold |
|---|---|---|---|
| `PodCrashLooping` | critical | Container restarting repeatedly | > 3 restarts / 15 min |
| `PodNotReady` | warning | Pod readiness probe failing | 15 min |
| `PodPending` | warning | Pod stuck in Pending phase | 30 min |
| `PodOOMKilled` | critical | Container terminated with OOMKilled | Immediate |
| `ContainerOOMKilled` | warning | Container OOM killed (restart detected) | Immediate |

#### Deployments / HPA

| Alert Name | Severity | Description | Threshold |
|---|---|---|---|
| `DeploymentReplicasMismatch` | warning | Available replicas ≠ desired replicas | 15 min |
| `DeploymentNotAvailable` | critical | Zero available replicas | 5 min |
| `HpaMaxReplicasReached` | warning | HPA at configured maximum | 15 min |
| `HpaScalingStuck` | warning | HPA desired ≠ current replicas | 15 min |

#### Nodes

| Alert Name | Severity | Description | Threshold |
|---|---|---|---|
| `NodeNotReady` | critical | Kubernetes node NotReady | 5 min |
| `NodeMemoryPressure` | critical | Node MemoryPressure condition true | 2 min |
| `NodeDiskPressure` | critical | Node DiskPressure condition true | 2 min |
| `NodePIDPressure` | critical | Node PIDPressure condition true | 2 min |
| `NodeHighCPURequests` | warning | CPU requests > 90% of allocatable | 5 min |

#### Storage

| Alert Name | Severity | Description | Threshold |
|---|---|---|---|
| `PVCPendingTooLong` | warning | PersistentVolumeClaim stuck Pending | 15 min |
| `PVCHighUsage` | warning | PVC volume nearing capacity | > 85% |

### Application Alerts (`application-alerts.yaml`)

#### HTTP

| Alert Name | Severity | Description | Threshold |
|---|---|---|---|
| `HighHttpErrorRate` | critical | HTTP 5xx error rate elevated | > 5% for 5 min |
| `HighHttp4xxRate` | warning | HTTP 4xx client error rate elevated | > 20% for 5 min |
| `HighHttpLatencyP99` | warning | p99 response time above SLO | > 1 s for 5 min |
| `CriticalHttpLatencyP99` | critical | p99 response time severely degraded | > 5 s for 2 min |
| `ServiceDown` | critical | Prometheus scrape target unreachable | 2 min |
| `HighRequestRate` | warning | Possible traffic spike or DDoS | > 10 000 req/s |

#### Database (PostgreSQL)

| Alert Name | Severity | Description | Threshold |
|---|---|---|---|
| `DatabaseConnectionPoolExhausted` | critical | Connection pool at capacity | Immediate |
| `PostgreSQLHighConnections` | warning | Connection count near max_connections | > 80% |
| `PostgreSQLDeadlocks` | warning | Deadlocks detected | Any |
| `PostgreSQLSlowQueries` | warning | Active transaction running too long | > 60 s |

#### TLS Certificates

| Alert Name | Severity | Description | Threshold |
|---|---|---|---|
| `CertificateExpiringSoon30d` | warning | Certificate expires within 30 days | < 30 d |
| `CertificateExpiringSoon7d` | critical | Certificate expires within 7 days | < 7 d |
| `CertificateExpired` | critical | Certificate has already expired | Immediate |

---

## Severity Levels

| Severity | Meaning | Example Action |
|---|---|---|
| `critical` | Service impacted or imminent outage | Page on-call immediately |
| `warning` | Degraded state, action needed soon | Slack notification, ticket |
| `info` | Informational, no immediate action | Log / dashboard only |

Teams are tagged via the `team` label (`infrastructure`, `platform`, `application`) to route notifications to the right group.

---

## Alertmanager Routing

The [`alertmanager/alertmanager.yml`](alertmanager/alertmanager.yml) implements the following routing tree:

```
root → default-receiver (#alerts Slack)
  ├── severity=critical  → pagerduty-critical (continue)
  ├── severity=critical  → slack-critical  (#alerts-critical, repeat 1h)
  ├── severity=warning   → slack-warning   (#alerts-warning,  repeat 4h)
  ├── team=infrastructure → email-infrastructure (continue)
  ├── team=platform       → email-platform       (continue)
  └── alertname=Watchdog  → null (silenced)
```

**Inhibition rules** suppress redundant alerts:
- `NodeDown` suppresses all `Pod*` / `Deployment*` alerts on the same instance.
- `CriticalCPUUsage` suppresses `HighCPUUsage` on the same instance.
- `CriticalMemoryUsage` suppresses `HighMemoryUsage` on the same instance.
- `DiskSpaceCritical` suppresses `DiskSpaceLow` on the same instance + mountpoint.

### Enabling PagerDuty

1. Set `PAGERDUTY_SERVICE_KEY` in your environment or `.env`.
2. Uncomment the `pagerduty_configs` block in `alertmanager/alertmanager.yml`.
3. Reload Alertmanager: `curl -X POST http://localhost:9093/-/reload`.

---

## Customization

### Override Thresholds

All thresholds are embedded directly in PromQL expressions, making them easy to adjust per environment. For production you may want higher CPU thresholds and for staging lower ones.

```yaml
# Example: raise HighCPUUsage threshold to 90% for a specific job
- alert: HighCPUUsage
  expr: |
    100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle",job="prod-nodes"}[5m])) * 100) > 90
```

### Add a New Team

1. Add `team: myteam` label to the relevant alerts.
2. Add a matching route in `alertmanager.yml`:
   ```yaml
   - match:
       team: myteam
     receiver: 'email-myteam'
   ```
3. Add the `email-myteam` receiver block.

### Disable Rules

Comment out or delete individual alert blocks. Reload Prometheus after any change:

```bash
curl -X POST http://localhost:9090/-/reload
```

---

## Testing Alerts Locally

### 1. Validate Rule Syntax

If you have `promtool` installed:

```bash
promtool check rules rules/node-alerts.yaml
promtool check rules rules/kubernetes-alerts.yaml
promtool check rules rules/application-alerts.yaml
```

Or run it through the Prometheus container (no local install needed):

```bash
docker run --rm -v "$(pwd)/rules:/rules" prom/prometheus:v2.51.0 \
  promtool check rules \
    /rules/node-alerts.yaml \
    /rules/kubernetes-alerts.yaml \
    /rules/application-alerts.yaml
```

### 2. Validate Alertmanager Config

```bash
docker run --rm \
  -v "$(pwd)/alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro" \
  prom/alertmanager:v0.27.0 \
  amtool check-config /etc/alertmanager/alertmanager.yml
```

### 3. Manually Fire a Test Alert

Send a synthetic alert directly to Alertmanager to test routing and receivers:

```bash
curl -s -X POST http://localhost:9093/api/v2/alerts \
  -H 'Content-Type: application/json' \
  -d '[{
    "labels": {
      "alertname": "TestAlert",
      "severity": "critical",
      "team": "infrastructure",
      "instance": "localhost:9100"
    },
    "annotations": {
      "summary": "This is a test alert",
      "description": "Manually fired to verify routing and receivers."
    },
    "startsAt": "'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'"
  }]'
```

### 4. Trigger a Real NodeDown Alert

Stop the node-exporter container — after the 2-minute `for` duration, `NodeDown` will fire:

```bash
docker compose stop node-exporter
# Wait ~2 minutes, then check:
curl -s http://localhost:9090/api/v1/alerts | python3 -m json.tool | grep NodeDown
# Bring it back
docker compose start node-exporter
```

### 5. Silence Alerts During Maintenance

```bash
# Silence all alerts for instance=localhost for 2 hours
curl -s -X POST http://localhost:9093/api/v2/silences \
  -H 'Content-Type: application/json' \
  -d '{
    "matchers": [{"name": "instance", "value": "localhost", "isRegex": false}],
    "startsAt": "'"$(date -u +%Y-%m-%dT%H:%M:%SZ)"'",
    "endsAt": "'"$(date -u -d '+2 hours' +%Y-%m-%dT%H:%M:%SZ)"'",
    "createdBy": "admin",
    "comment": "Maintenance window"
  }'
```

---

## License

[MIT](LICENSE) © 2024 — contributions welcome.
