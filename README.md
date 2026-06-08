<a href="https://opensource.newrelic.com/oss-category/#new-relic-experimental"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/newrelic/opensource-website/raw/main/src/images/categories/dark/Experimental.png"><source media="(prefers-color-scheme: light)" srcset="https://github.com/newrelic/opensource-website/raw/main/src/images/categories/Experimental.png"><img alt="New Relic Open Source experimental project banner." src="https://github.com/newrelic/opensource-website/raw/main/src/images/categories/Experimental.png"></picture></a>

![GitHub forks](https://img.shields.io/github/forks/newrelic-experimental/mulesoft-cloudhub-infra-metrics?style=social)
![GitHub stars](https://img.shields.io/github/stars/newrelic-experimental/mulesoft-cloudhub-infra-metrics?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/newrelic-experimental/mulesoft-cloudhub-infra-metrics?style=social)

![GitHub all releases](https://img.shields.io/github/downloads/newrelic-experimental/mulesoft-cloudhub-infra-metrics/total)
![GitHub last commit](https://img.shields.io/github/last-commit/newrelic-experimental/mulesoft-cloudhub-infra-metrics)

![GitHub issues](https://img.shields.io/github/issues/newrelic-experimental/mulesoft-cloudhub-infra-metrics)
![GitHub issues closed](https://img.shields.io/github/issues-closed/newrelic-experimental/mulesoft-cloudhub-infra-metrics)
![GitHub pull requests](https://img.shields.io/github/issues-pr/newrelic-experimental/mulesoft-cloudhub-infra-metrics)
![GitHub pull requests closed](https://img.shields.io/github/issues-pr-closed/newrelic-experimental/mulesoft-cloudhub-infra-metrics)

# CloudHub Infrastructure Metrics Collector for New Relic

A MuleSoft Mule 4 application that collects infrastructure-level telemetry (deployment status, replica health) from CloudHub 2.0 replicas, then forwards them as dimensional metrics to New Relic's Metric API.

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
│  │  ┌─────────────────────────────────────────────────┐      │   │
│  │  │         CH 2.0 Metrics (Replica Stats)         │      │   │
│  │  └─────────────────────────────────────────────────┘      │   │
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
| `mule.replica.id` | Replica ID (CH2.0) |
| `mule.worker.type` | Worker size (e.g., "0.2 vCore") |
| `mule.region` | Deployment region |
| `mule.runtime.version` | Mule runtime version |
| `mule.cloudhub.version` | "2.0" |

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
  collectCH1: "false"  # CloudHub 1.0 not applicable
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
-- Deployment status (detect down apps)
FROM Metric SELECT latest(cloudhub2.deployment.status)
FACET mule.app.name
SINCE 5 minutes ago

-- Replica status
FROM Metric SELECT latest(cloudhub2.replica.status)
FACET mule.app.name, mule.replica.id
SINCE 1 hour ago TIMESERIES

-- Replica count
FROM Metric SELECT latest(cloudhub2.deployment.replica.count)
FACET mule.app.name
SINCE 5 minutes ago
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
│   ├── cloudhub1-metrics-flow.xml             # CH1.0 (disabled, kept for reference)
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
4. **Feature flags** - enable/disable collection independently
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
| 1.0.0 | 2026-05-18 | Initial release - CloudHub 2.0 metrics collection |

---

## Support

New Relic has open-sourced this project. This project is provided AS-IS WITHOUT WARRANTY OR DEDICATED SUPPORT. Issues and contributions should be reported to the project here on GitHub.

>We encourage you to bring your experiences and questions to the [Explorers Hub](https://discuss.newrelic.com) where our community members collaborate on solutions and new ideas.

## Contributing

We encourage your contributions to improve MuleSoft CloudHub Infrastructure Metrics Collector! Keep in mind when you submit your pull request, you'll need to sign the CLA via the click-through using CLA-Assistant. You only have to sign the CLA one time per project. If you have any questions, or to execute our corporate CLA, required if your contribution is on behalf of a company, please drop us an email at opensource@newrelic.com.

**A note about vulnerabilities**

As noted in our [security policy](../../security/policy), New Relic is committed to the privacy and security of our customers and their data. We believe that providing coordinated disclosure by security researchers and engaging with the security community are important means to achieve our security goals.

If you believe you have found a security vulnerability in this project or any of New Relic's products or websites, we welcome and greatly appreciate you reporting it to New Relic through [HackerOne](https://hackerone.com/newrelic).

## License

MuleSoft CloudHub Infrastructure Metrics Collector is licensed under the [Apache 2.0](http://apache.org/licenses/LICENSE-2.0.txt) License.
