# CloudHub Infrastructure Metrics Collector for New Relic

A MuleSoft Mule 4 application that collects infrastructure-level telemetry (CPU, memory, network) from CloudHub 1.0 workers and CloudHub 2.0 replicas, then forwards them as dimensional metrics to New Relic's Metric API.

## Problem Statement

Organizations running MuleSoft workloads on CloudHub often have application-level observability (traces, logs, golden signals) but lack visibility into **infrastructure metrics** — worker/replica CPU and memory utilization. This leads to incidents where workers max out resources without alerting the wider team.

This collector fills that gap by polling Anypoint Platform APIs and forwarding infrastructure metrics to New Relic for dashboarding and alerting.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    CloudHub (0.1 vCore)                          │
│                                                                 │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │  Scheduler  │───▶│  Auth Flow   │───▶│ Anypoint Platform│   │
│  │  (60s)      │    │  (OAuth)     │    │ APIs             │   │
│  └─────────────┘    └──────────────┘    └──────────────────┘   │
│         │                                        │              │
│         ▼                                        ▼              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              scatter-gather (parallel)                    │   │
│  │  ┌─────────────────┐      ┌─────────────────────┐      │   │
│  │  │ CH 1.0 Metrics  │      │  CH 2.0 Metrics     │      │   │
│  │  │ (Worker Stats)  │      │  (Replica Stats)    │      │   │
│  │  └─────────────────┘      └─────────────────────┘      │   │
│  └─────────────────────────────────────────────────────────┘   │
│         │                                                       │
│         ▼                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  New Relic Ingest (batch POST to Metric API)            │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                 ┌───────────────────────┐
                 │  New Relic Metric API │
                 │  (Dimensional Metrics)│
                 └───────────────────────┘
                              │
                              ▼
                 ┌───────────────────────┐
                 │  NR Dashboards &      │
                 │  Alerts               │
                 └───────────────────────┘
```

---

## Metrics Collected

### CloudHub 1.0 (per worker)

| Metric Name | Type | Unit | Description |
|-------------|------|------|-------------|
| `cloudhub.worker.cpu.usage` | gauge | % | Worker CPU utilization |
| `cloudhub.worker.memory.usage` | gauge | bytes | Worker memory used |
| `cloudhub.worker.memory.total` | gauge | bytes | Worker total memory |
| `cloudhub.worker.memory.percentage` | gauge | % | Memory utilization percentage |
| `cloudhub.worker.network.in` | count | bytes | Network bytes received |
| `cloudhub.worker.network.out` | count | bytes | Network bytes sent |
| `cloudhub.app.status` | gauge | 1/0 | 1=STARTED, 0=other |
| `cloudhub.app.worker.count` | gauge | count | Number of workers |

### CloudHub 2.0 (per replica)

| Metric Name | Type | Unit | Description |
|-------------|------|------|-------------|
| `cloudhub2.replica.cpu.usage` | gauge | millicores | Replica CPU usage |
| `cloudhub2.replica.cpu.limit` | gauge | millicores | Replica CPU limit |
| `cloudhub2.replica.memory.usage` | gauge | bytes | Replica memory usage |
| `cloudhub2.replica.memory.limit` | gauge | bytes | Replica memory limit |
| `cloudhub2.replica.status` | gauge | 1/0 | 1=RUNNING, 0=other |
| `cloudhub2.deployment.status` | gauge | 1/0 | 1=RUNNING, 0=other |
| `cloudhub2.deployment.replica.count` | gauge | count | Number of replicas |

### Dimensions (attributes on all metrics)

| Attribute | Description |
|-----------|-------------|
| `mule.app.name` | Application/deployment name |
| `mule.env.name` | Environment name (e.g., "Production") |
| `mule.env.id` | Environment ID |
| `mule.org.id` | Organization ID |
| `mule.worker.id` | Worker instance ID (CH1.0) |
| `mule.replica.id` | Replica ID (CH2.0) |
| `mule.worker.type` | Worker size (e.g., "0.2 vCore") |
| `mule.region` | Deployment region |
| `mule.runtime.version` | Mule runtime version |
| `mule.cloudhub.version` | "1.0" or "2.0" |

---

## Prerequisites

### 1. Anypoint Platform Connected App

Create a Connected App in **Access Management > Connected Apps**:
- **Grant Type**: Client Credentials
- **Scopes**:
  - `Runtime Manager > Read Applications`
  - `General > View Environment`
  - `General > View Organization`
  - `Runtime Manager > Read Deployments` (for CH2.0)

### 2. New Relic Account

- Obtain an **Ingest License Key** from New Relic (Account Settings > API Keys)
- This is the `INGEST - LICENSE` key type, NOT a User key

---

## Configuration

### Properties (application.yaml)

```yaml
anypoint:
  baseUrl: "https://anypoint.mulesoft.com"
  clientId: "${secure::anypoint.clientId}"      # Connected App client ID
  clientSecret: "${secure::anypoint.clientSecret}" # Connected App client secret
  orgId: "your-org-id"
  envId: "your-env-id"
  envName: "Production"
  collectCH1: "true"   # Enable/disable CH1.0 collection
  collectCH2: "true"   # Enable/disable CH2.0 collection

newrelic:
  metricApiUrl: "https://metric-api.newrelic.com/metric/v1"
  licenseKey: "${secure::newrelic.licenseKey}"
  batchSize: "500"

scheduler:
  frequency: "60000"    # Poll every 60 seconds
  startDelay: "10000"   # Wait 10s after app start
```

### CloudHub Deployment Properties

When deploying to CloudHub, set these as **secure application properties**:
- `anypoint.clientId` = (your Connected App client ID)
- `anypoint.clientSecret` = (your Connected App client secret)
- `newrelic.licenseKey` = (your NR Ingest License Key)
- `anypoint.orgId` = (your Anypoint Org ID)
- `anypoint.envId` = (environment ID to monitor)
- `anypoint.envName` = (environment display name)
- `mule.env` = `prod` (selects application-prod.yaml overrides)

---

## Deployment

### Build

```bash
mvn clean package -DskipTests
```

### Deploy to CloudHub

Deploy the generated artifact (`target/cloudhub-infra-metrics-1.0.0-SNAPSHOT-mule-application.jar`) to CloudHub:

- **Worker Size**: 0.1 vCore (minimal footprint - this is a lightweight poller)
- **Workers**: 1 (single instance is sufficient)
- **Runtime Version**: 4.9.2+
- **Region**: Same region as monitored apps (for lower latency)

### Environment Strategy

For monitoring multiple environments:
- Deploy one instance per environment, OR
- Deploy a single instance that monitors multiple environments (requires modifying the flow to iterate over a list of environment IDs)

---

## New Relic Querying

### NRQL Queries

Once metrics are flowing, use these NRQL queries in New Relic:

```sql
-- CPU usage by application (CloudHub 1.0)
FROM Metric SELECT average(cloudhub.worker.cpu.usage)
FACET mule.app.name
WHERE mule.cloudhub.version = '1.0'
SINCE 1 hour ago TIMESERIES

-- Memory utilization percentage
FROM Metric SELECT average(cloudhub.worker.memory.percentage)
FACET mule.app.name, mule.worker.id
WHERE mule.cloudhub.version = '1.0'
SINCE 1 hour ago TIMESERIES

-- Application status (detect down apps)
FROM Metric SELECT latest(cloudhub.app.status)
FACET mule.app.name
WHERE cloudhub.app.status = 0

-- CloudHub 2.0 replica CPU vs limit
FROM Metric SELECT average(cloudhub2.replica.cpu.usage), max(cloudhub2.replica.cpu.limit)
FACET mule.app.name, mule.replica.id
WHERE mule.cloudhub.version = '2.0'
SINCE 1 hour ago TIMESERIES

-- Memory pressure (CH2.0 - usage approaching limit)
FROM Metric SELECT average(cloudhub2.replica.memory.usage) / max(cloudhub2.replica.memory.limit) * 100 AS 'memory_pct'
FACET mule.app.name
WHERE mule.cloudhub.version = '2.0'
SINCE 1 hour ago TIMESERIES
```

### Recommended Alerts

| Alert Condition | NRQL | Threshold |
|-----------------|------|-----------|
| High CPU | `FROM Metric SELECT average(cloudhub.worker.cpu.usage) FACET mule.app.name` | > 80% for 5 min |
| High Memory | `FROM Metric SELECT average(cloudhub.worker.memory.percentage) FACET mule.app.name` | > 85% for 5 min |
| App Down | `FROM Metric SELECT latest(cloudhub.app.status) FACET mule.app.name` | = 0 for 2 min |
| CH2 CPU Saturation | `FROM Metric SELECT average(cloudhub2.replica.cpu.usage)/max(cloudhub2.replica.cpu.limit)*100 FACET mule.app.name` | > 80% for 5 min |
| CH2 Memory Saturation | `FROM Metric SELECT average(cloudhub2.replica.memory.usage)/max(cloudhub2.replica.memory.limit)*100 FACET mule.app.name` | > 85% for 5 min |

---

## Project Structure

```
cloud-Infra-metrics/
├── pom.xml                                    # Maven build config
├── mule-artifact.json                         # Mule app descriptor
├── README.md                                  # This file
├── src/main/mule/
│   ├── global-config.xml                      # HTTP configs, Object Store, properties
│   ├── cloudhub-infra-metrics.xml             # Main orchestrator flow (scheduler)
│   ├── anypoint-auth-flow.xml                 # OAuth token management
│   ├── cloudhub1-metrics-flow.xml             # CH1.0 worker stats collection
│   ├── cloudhub2-metrics-flow.xml             # CH2.0 replica stats collection
│   └── newrelic-ingest-flow.xml               # Transform & batch POST to NR
├── src/main/resources/
│   ├── application.yaml                       # Default properties
│   ├── application-dev.yaml                   # Dev/sandbox overrides
│   ├── application-prod.yaml                  # Production overrides
│   └── log4j2.xml                             # Logging configuration
└── src/test/
    ├── mule/                                  # MUnit test flows
    └── resources/                             # Test properties
```

---

## How It Complements the OTel Agent

This collector works alongside the existing `otel-mule4-observability-agent`:

| Layer | Tool | Metrics |
|-------|------|---------|
| **Application** | otel-mule4-observability-agent | Flow latency, errors, traffic, HTTP durations, JVM heap |
| **Infrastructure** | cloudhub-infra-metrics (this project) | Worker/replica CPU, memory, network, disk, status |

Together they provide full-stack observability:
- **Application issues** (slow flows, errors) → OTel Agent
- **Infrastructure issues** (CPU maxed, OOM, worker down) → This collector

---

## Best Practices

1. **Connected App auth** over username/password - scoped permissions, rotatable
2. **Token caching** via Object Store - avoids re-auth every 60s
3. **Graceful degradation** - single app failure doesn't block collection for others
4. **Feature flags** - enable CH1/CH2 independently during migration
5. **Minimal footprint** - 0.1 vCore, doesn't compete with business workloads
6. **Dimensional metrics** - rich attributes enable flexible querying and faceting
7. **Batch submission** - groups metrics to reduce API calls to New Relic

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| No metrics in NR | Wrong license key or API endpoint | Verify `newrelic.licenseKey` is INGEST type |
| 401 errors in logs | Connected App credentials wrong/expired | Check client ID/secret, verify scopes |
| 403 errors | Connected App missing environment access | Grant access to target environment in Access Management |
| Empty app list | Wrong environment ID | Verify `anypoint.envId` matches target environment |
| Partial metrics | Some apps returning errors | Check per-app WARN logs, may be stopped apps |
| Rate limiting (429) | Too many API calls | Increase `scheduler.frequency` or reduce app count per env |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-05-18 | Initial release - CH1.0 + CH2.0 metrics collection |
