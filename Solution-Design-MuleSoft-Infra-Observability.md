# MuleSoft CloudHub 2.0 Infrastructure Observability
## Solution Design Document

---

## 1. Business Problem

A Mule worker recently maxed out in CPU and memory, but the wider team had **zero visibility** into the infrastructure health. Logs were already forwarded to New Relic, but logs only tell you *what the application said* — not *how the infrastructure was breathing*.

**Impact:**
- Service degradation went undetected until end-users reported issues
- No proactive alerting on resource exhaustion
- Incident response delayed due to lack of root-cause data
- Team had to manually check Anypoint Platform per-app dashboards

---

## 2. Solution Architecture

Two complementary components provide full-stack infrastructure visibility without any additional platform costs or Titanium subscriptions:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CloudHub 2.0 Environment                              │
│                                                                         │
│  ┌──────────────────────┐     ┌──────────────────────┐                 │
│  │   Business App 1     │     │   Business App 2     │                 │
│  │                      │     │                      │                 │
│  │  ┌────────────────┐  │     │  ┌────────────────┐  │                 │
│  │  │  OTel Agent    │  │     │  │  OTel Agent    │  │                 │
│  │  │  (v1.6.0)      │  │     │  │  (v1.6.0)      │  │                 │
│  │  │                │  │     │  │                │  │                 │
│  │  │ • CPU %        │  │     │  │ • CPU %        │  │                 │
│  │  │ • Heap Memory  │  │     │  │ • Heap Memory  │  │                 │
│  │  │ • GC Duration  │  │     │  │ • GC Duration  │  │                 │
│  │  │ • Thread Count │  │     │  │ • Thread Count │  │                 │
│  │  │ • Traces       │  │     │  │ • Traces       │  │                 │
│  │  │ • Golden Sigs  │  │     │  │ • Golden Sigs  │  │                 │
│  │  └───────┬────────┘  │     │  └───────┬────────┘  │                 │
│  └──────────┼───────────┘     └──────────┼───────────┘                 │
│             │ OTLP/HTTPS                  │ OTLP/HTTPS                  │
│             └──────────┬──────────────────┘                             │
│                        │                                                │
│  ┌─────────────────────┼───────────────────────────────────────┐       │
│  │  CloudHub Infra Metrics Collector (0.1 vCore)               │       │
│  │                     │                                       │       │
│  │  • Polls Anypoint Platform API every 60s                    │       │
│  │  • Deployment status (UP/DOWN)                              │       │
│  │  • Replica count & health                          ─────────┼──┐    │
│  │  • Application inventory                                    │  │    │
│  └─────────────────────────────────────────────────────────────┘  │    │
│                                                                    │    │
└────────────────────────────────────────────────────────────────────┼────┘
                         │                                           │
                         │ OTLP                          NR Metric API
                         ▼                                           ▼
              ┌─────────────────────────────────────────────────────────┐
              │                   New Relic Platform                     │
              │                                                         │
              │  ┌───────────┐  ┌───────────┐  ┌─────────────────────┐ │
              │  │ Dashboards│  │  Alerts   │  │  NRQL Query Engine  │ │
              │  └───────────┘  └───────────┘  └─────────────────────┘ │
              └─────────────────────────────────────────────────────────┘
```

---

## 3. Component 1: OpenTelemetry Mule 4 Observability Agent (v1.6.0)

### What It Is
A lightweight Mule extension (JAR dependency) added to each application's `pom.xml`. It instruments the JVM **from inside** — no infrastructure agent installation required (which isn't possible on CloudHub 2.0's managed Kubernetes).

### How It Works
- Hooks into the Mule runtime notification system (zero code changes to business logic)
- Reads JVM MXBeans for infrastructure metrics (CPU, memory, GC, threads)
- Captures distributed traces and golden signal metrics automatically
- Exports everything via **OTLP over HTTPS** directly to New Relic

### Metrics Collected

| Category | Metric | Description | Alert Use Case |
|----------|--------|-------------|----------------|
| **CPU** | `process.cpu.utilization` | JVM process CPU usage (0–100% in dashboard) | CPU > 80% for 5 min |
| **Memory** | `jvm.memory.heap.usage` | JVM heap memory used (bytes) | Heap > 85% of max |
| **GC** | `jvm.gc.collection_time` | Cumulative GC time per collector (ms) | GC spike = CPU thrashing |
| **Threads** | `jvm.thread.count` | Active JVM threads (daemon + non-daemon) | Thread leak detection |
| **Load** | `system.workload.utilization` | System load average (%) | Overload indicator |
| **Traffic** | `mule.flow.traffic` | Flow execution count | Traffic anomaly |
| **Latency** | `mule.flow.latency` | Flow execution duration (ms) | SLA breach |
| **Errors** | `mule.flow.errors.total` | Flow error count | Error spike |
| **HTTP** | `http.server.request.duration` | Inbound HTTP latency (ms) | API slowdown |
| **HTTP** | `http.client.request.duration` | Outbound HTTP latency (ms) | Downstream dependency |

### Integration Effort
```xml
<!-- Add to each app's pom.xml — that's it -->
<dependency>
    <groupId>com.newrelic.labs</groupId>
    <artifactId>otel-mule4-observability-agent</artifactId>
    <version>1.6.0</version>
    <classifier>mule-plugin</classifier>
</dependency>
```

Plus a one-time XML configuration block (service name, NR API key, export endpoint).

**No code changes. No infrastructure access. No Titanium subscription.**

---

## 4. Component 2: CloudHub Infrastructure Metrics Collector

### What It Is
A lightweight Mule application (0.1 vCore) deployed alongside business apps. It acts as the "eyes" on the platform level — monitoring deployment health, replica status, and application inventory.

### How It Works
- Authenticates to Anypoint Platform via **Connected App** (client_credentials, read-only scopes)
- Polls the Application Manager API every 60 seconds
- Transforms deployment data into dimensional metrics
- Sends to **New Relic Metric API** in batch

### Metrics Collected

| Metric | Description | Alert Use Case |
|--------|-------------|----------------|
| `cloudhub2.deployment.status` | App running state (1=UP, 0=DOWN) | App went down |
| `cloudhub2.deployment.replica.count` | Number of active replicas | Unexpected scale-down |
| `cloudhub2.replica.status` | Individual replica health | Replica crash/restart |

### Why This Matters
- Detects when an app goes **completely down** (the OTel agent inside can't report if the app isn't running)
- Provides **inventory visibility** across all apps in an environment
- Detects **replica restarts** and scaling events
- Minimal footprint: 0.1 vCore, single replica

---

## 5. Why Two Components?

| Scenario | OTel Agent | Infra Collector |
|----------|:----------:|:---------------:|
| Worker CPU at 95% | Detects | — |
| Memory approaching OOM | Detects | — |
| GC thrashing causing latency | Detects | — |
| App completely crashed/down | Can't report (it's dead) | **Detects** |
| Replica restarted | Misses the gap | **Detects** |
| New app deployed without agent | — | **Sees it** |
| Flow-level performance issue | Detects (traces) | — |
| Thread leak over days | Detects (trend) | — |

**They complement each other.** The agent sees from inside; the collector sees from outside.

---

## 6. Business Outcomes

### Immediate (Week 1)
| Outcome | How |
|---------|-----|
| **Never miss a CPU/memory spike again** | Real-time `process.cpu.utilization` and `jvm.memory.heap.usage` with alerting |
| **Proactive alerting before impact** | NR alerts fire at 80% CPU / 85% memory — team acts before users notice |
| **Root cause in seconds, not hours** | Dashboard shows CPU spike → GC thrashing → correlated trace → exact slow flow |

### Operational (Month 1)
| Outcome | How |
|---------|-----|
| **Capacity planning** | Historical CPU/memory trends per app enable right-sizing vCore allocation |
| **SLA compliance** | Golden signals (latency, errors, traffic) prove API performance commitments |
| **Change impact visibility** | Deploy new version → immediately see CPU/memory impact vs. previous |

### Strategic (Quarter 1)
| Outcome | How |
|---------|-----|
| **Single pane of glass** | All MuleSoft telemetry in New Relic alongside other services |
| **CH1.0 → CH2.0 migration confidence** | Metrics prove new environment performs equal/better |
| **Best-practice alignment** | Same approach used by other enterprise New Relic + MuleSoft customers |

---

## 7. Zero Additional API/Platform Cost

| Traditional Approach | Our Approach | Cost Difference |
|---------------------|--------------|-----------------|
| Anypoint Monitoring Titanium subscription | OTel Agent (open source, free) | **$0 vs. paid per-vCore** |
| Third-party APM agent license | Built on OpenTelemetry standard | **$0 additional licensing** |
| Custom API polling with rate limit concerns | Efficient 60s poll, read-only Connected App | **No API cost, within rate limits** |
| Anypoint Telemetry Exporter (Titanium-only) | Direct OTLP export from JVM | **Not gated by subscription tier** |

**Total additional cost: 0.1 vCore for the collector + existing New Relic ingest (metrics are lightweight).**

### Why No Titanium Needed
CloudHub 2.0's managed Kubernetes doesn't expose container metrics via public API. The Titanium monitoring tier provides dashboards *within Anypoint Platform* but doesn't export to external tools like New Relic. Our approach bypasses this entirely by measuring from *inside* the JVM — getting the same CPU/memory data without the platform dependency.

---

## 8. Alerting Strategy

### Critical Alerts (Page the team)

| Condition | NRQL | Threshold | Window |
|-----------|------|-----------|--------|
| CPU Saturation | `FROM Metric SELECT average(process.cpu.utilization) * 100 FACET service.name` | > 80% | 5 min |
| Memory Exhaustion | `FROM Metric SELECT average(jvm.memory.heap.usage) / 1048576 FACET service.name` | > 400 MB (adjust per vCore) | 5 min |
| Application Down | `FROM Metric SELECT latest(cloudhub2.deployment.status) FACET mule.app.name` | = 0 | 2 min |
| GC Thrashing | `FROM Metric SELECT derivative(jvm.gc.collection_time, 1 minute) FACET service.name` | > 5000 ms/min | 3 min |

### Warning Alerts (Investigate)

| Condition | NRQL | Threshold | Window |
|-----------|------|-----------|--------|
| CPU Elevated | `average(process.cpu.utilization) * 100` | > 60% | 10 min |
| Thread Leak | `sum(jvm.thread.count)` | > 500 (baseline + 50%) | 15 min |
| Error Rate Spike | `sum(mule.flow.errors.total)` | > 10/min | 5 min |
| Latency Degradation | `percentile(mule.flow.latency, 95)` | > 2x baseline | 5 min |

---

## 9. Dashboard Preview

### Page 1: Infrastructure Overview
- **Process CPU %** — line chart, per app, real-time
- **JVM Heap Memory (MB)** — line chart, per app
- **Deployment Status** — billboard (green/red per app)
- **Replica Count** — billboard per app
- **GC Collection Time** — per GC collector
- **Thread Count** — trend per app
- **Golden Signals** — traffic, latency, errors

### Page 2: Deployment & Replica Health
- **Deployment Inventory** — table (app, status, replicas, runtime, region)
- **Replica Status History** — detect restarts/crashes
- **Peak CPU / Memory** — 6-hour trends for capacity planning
- **GC & Thread trends** — per replica for root-cause

---

## 10. Implementation Summary

| Step | Effort | Impact |
|------|--------|--------|
| Add OTel agent dependency to each app | 5 min per app | CPU, memory, GC, threads, traces |
| Configure OTel agent (service name, NR key) | 10 min per app | Metrics flowing to NR |
| Deploy infra collector (one-time) | Already done | Deployment health monitoring |
| Import NR dashboard | 2 min | Immediate visibility |
| Configure NR alerts | 15 min | Proactive notification |

**Total time to full observability: < 1 hour per environment.**

---

## 11. Alignment with Best Practices

This solution follows the same pattern used by enterprise customers running MuleSoft + New Relic:

1. **OpenTelemetry-native** — industry standard, vendor-neutral instrumentation
2. **No vendor lock-in** — can switch backends without changing instrumentation
3. **Semantic conventions** — metric names follow OTel semconv (recognized by NR automatically)
4. **Non-intrusive** — zero business logic changes, drop-in dependency
5. **Defense in depth** — agent (inside) + collector (outside) = no blind spots
6. **Cost-efficient** — no Titanium subscription, no additional licensing, minimal vCore footprint
