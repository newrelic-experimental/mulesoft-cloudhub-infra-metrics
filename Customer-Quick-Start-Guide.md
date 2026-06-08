# New Relic Observability for MuleSoft — Quick Start Guide

---

## Solution Set 1: MuleSoft CloudHub 2.0

For customers running Mule applications on **Anypoint CloudHub 2.0** (managed Kubernetes).

| Component | What It Does | Repo |
|-----------|-------------|------|
| **OTel Mule 4 Observability Agent** | CPU, memory, GC, threads, distributed traces, golden signals (latency, errors, traffic) — from inside each app | [otel-mule4-observability-agent](https://github.com/newrelic-forks/otel-mule4-observability-agent) |
| **CloudHub Infra Metrics Collector** | Deployment status, replica health, app inventory — from the platform API | [mulesoft-cloudhub-infra-metrics](https://github.com/newrelic-experimental/mulesoft-cloudhub-infra-metrics) |
| **Log4j2 Appender** | Forward Mule application logs directly to New Relic Logs | [newrelic-java-log4j-appender](https://github.com/newrelic/newrelic-java-log4j-appender) |

### Setup

**1. OTel Observability Agent** (add to each app's `pom.xml`):

```xml
<dependency>
    <groupId>com.newrelic.labs</groupId>
    <artifactId>otel-mule4-observability-agent</artifactId>
    <version>1.6.0</version>
    <classifier>mule-plugin</classifier>
</dependency>
```

**2. Log4j2 Appender** (add to each app's `pom.xml` + configure `log4j2.xml`):

```xml
<dependency>
    <groupId>com.newrelic</groupId>
    <artifactId>newrelic-java-log4j-appender</artifactId>
    <version>1.0.0</version>
</dependency>
```

**3. Infra Collector** — deploy once per environment (0.1 vCore), no changes to business apps.

> For detailed deployment and configuration steps, refer to each component's README:
> - [OTel Agent README](https://github.com/newrelic-forks/otel-mule4-observability-agent/blob/main/README.adoc)
> - [Log4j2 Appender README](https://github.com/newrelic/newrelic-java-log4j-appender/blob/main/README.md)
> - [Infra Collector README](https://github.com/newrelic-experimental/mulesoft-cloudhub-infra-metrics/blob/main/README.md)

### What You Get

- **CPU & Memory alerts** before workers max out
- **Distributed traces** across Mule flows and external calls
- **Deployment health** — know instantly when an app or replica goes down
- **Logs in context** — correlated with traces and metrics
- **No Titanium subscription required**

---

## Solution Set 2: Mule 4 on Non-CloudHub JVM (Hybrid / On-Prem / RTF)

For customers running Mule applications on **self-managed infrastructure** (on-prem servers, VMs, Runtime Fabric, or any standalone Mule runtime).

| Component | What It Does | Repo |
|-----------|-------------|------|
| **New Relic Java Agent for Mule 4** | Full APM — transactions, errors, JVM metrics, distributed traces via the standard NR Java Agent with Mule instrumentation | [newrelic-java-mule-4](https://github.com/newrelic-experimental/newrelic-java-mule-4) |
| **Log4j2 Appender** | Forward Mule application logs directly to New Relic Logs | [newrelic-java-log4j-appender](https://github.com/newrelic/newrelic-java-log4j-appender) |
| **New Relic Infrastructure Agent** | Host-level CPU, memory, disk, network (install on the server/VM) | [docs.newrelic.com](https://docs.newrelic.com/docs/infrastructure/install-infrastructure-agent/) |

### Setup

1. Install NR Infrastructure Agent on the host (standard install)
2. Add NR Java Agent to Mule runtime's JVM args (`-javaagent:/path/to/newrelic.jar`)
3. Drop the Mule 4 instrumentation extension into the Java Agent's `extensions/` folder
4. Add Log4j2 Appender dependency to each app's `pom.xml`:

```xml
<!-- New Relic Log4j2 Appender -->
<dependency>
    <groupId>com.newrelic</groupId>
    <artifactId>newrelic-java-log4j-appender</artifactId>
    <version>1.0.0</version>
</dependency>
```

5. Configure log4j2 appender in each app's `log4j2.xml`

> For detailed deployment and configuration steps, refer to each component's README:
> - [Mule 4 Java Agent Extension README](https://github.com/newrelic-experimental/newrelic-java-mule-4/blob/main/README.md)
> - [Log4j2 Appender README](https://github.com/newrelic/newrelic-java-log4j-appender/blob/main/README.md)
> - [NR Infrastructure Agent Docs](https://docs.newrelic.com/docs/infrastructure/install-infrastructure-agent/)

### What You Get

- **Full APM** — transaction traces, error analytics, slow query detection
- **Host infrastructure** — real CPU, memory, disk, network from the OS level
- **JVM deep-dive** — heap, GC, threads, class loading
- **Logs in context** — correlated with APM traces
- **No code changes** to Mule applications

---

## Comparison

| Capability | CloudHub 2.0 (Solution Set 1) | Non-CloudHub JVM (Solution Set 2) |
|-----------|:-----------------------------:|:---------------------------------:|
| CPU / Memory visibility | OTel Agent (JVM-level) | NR Infra Agent (OS-level) + Java Agent (JVM) |
| Distributed tracing | OTel Agent | NR Java Agent |
| Application metrics | OTel Agent (golden signals) | NR Java Agent (transactions) |
| Deployment health | Infra Collector | NR Infra Agent (process monitoring) |
| Logs | Log4j2 Appender | Log4j2 Appender |
| Install agent on host | Not possible (managed K8s) | Yes (full access) |
| Additional platform cost | None | NR Infra Agent license (included in most plans) |
