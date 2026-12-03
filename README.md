# Awesome-Application-Performance-Management-APM

# Awesome Application Performance Management (APM) [![Awesome](https://awesome.re)](https://awesome.re)



Top Application Performance Management APM (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source Application Performance Management (APM) & observability software, full-stack OpenTelemetry APM suites (Datadog / New Relic / Dynatrace alternatives), distributed tracing engines, continuous profiling & eBPF zero-code instrumentation tools, Real User Monitoring (RUM) & error tracking platforms, and commercial SaaS APM platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Full-Stack Open-Source APM & Observability Suites (Datadog / New Relic / Dynatrace Alternatives)](#full-stack-open-source-apm--observability-suites-datadog--new-relic--dynatrace-alternatives)

  - [Distributed Tracing Backends & Trace Visualization Engines](#distributed-tracing-backends--trace-visualization-engines)

  - [Continuous Profiling & eBPF Zero-Code APM Instrumentation](#continuous-profiling--ebpf-zero-code-apm-instrumentation)

  - [OpenTelemetry Collectors, SDKs & Instrumentation Agents](#opentelemetry-collectors-sdks--instrumentation-agents)

  - [Real User Monitoring (RUM), Frontend Performance & Error Tracking](#real-user-monitoring-rum-frontend-performance--error-tracking)

  - [Metrics Engines, Dashboards & Infrastructure Monitoring](#metrics-engines-dashboards--infrastructure-monitoring)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Full-Stack Open-Source APM & Observability Suites (Datadog / New Relic / Dynatrace Alternatives)



* [SigNoz](https://signoz.io) - Open-source APM, logs, metrics, and distributed tracing platform built natively on OpenTelemetry and ClickHouse for end-to-end service latency and error diagnostics. ([Source Code](https://github.com))

* [Apache SkyWalking](https://apache.org) - Mature open-source APM system designed specifically for microservices, cloud-native, and container-based architectures with automatic service topology mapping. ([Source Code](https://github.com))

* [Uptrace](https://uptrace.dev) - Open-source OpenTelemetry APM tool offering distributed tracing, metrics, logs, and SQL-like query exploration across polyglot applications. ([Source Code](https://github.com))

* [HyperDX](https://hyperdx.io) - Developer-friendly open-source observability platform built on ClickHouse and OpenTelemetry unifying session replays, logs, metrics, and traces. ([Source Code](https://github.com))

* [Pinpoint](https://github.io) - Enterprise-grade open-source APM tool for large-scale distributed systems written in Java/PHP/Python with code-level call-stack visibility. ([Source Code](https://github.com))

* [OpenObserve](https://openobserve.ai) - Cloud-native open-source observability platform written in Rust for logs, metrics, traces, and RUM with significantly lower storage overhead. ([Source Code](https://github.com))

* [OneUptime](https://oneuptime.com) - Complete open-source observability and incident management platform combining APM tracing, logs, metrics, status pages, and on-call alerts. ([Source Code](https://github.com))



### Distributed Tracing Backends & Trace Visualization Engines



* [Jaeger](https://jaegertracing.io) - CNCF graduated open-source distributed tracing platform for monitoring, troubleshooting, and root-cause analysis in complex microservice environments. ([Source Code](https://github.com))

* [Grafana Tempo](https://grafana.com) - High-scale, cost-efficient open-source distributed tracing backend requiring only object storage (S3, GCS, Azure Blob) and integrating tightly with Grafana, Prometheus, and Loki. ([Source Code](https://github.com))

* [Zipkin](https://zipkin.io) - Classic open-source distributed tracing system helping gather timing data needed to troubleshoot latency problems in service architectures. ([Source Code](https://github.com))



### Continuous Profiling & eBPF Zero-Code APM Instrumentation



* [Grafana Pyroscope](https://grafana.com) - Open-source continuous profiling platform for debugging CPU, memory, and lock contention bottlenecks down to the exact line of code in production. ([Source Code](https://github.com))

* [Parca](https://parca.dev) - Open-source eBPF-based continuous profiling system for analyzing infrastructure and application CPU/memory performance with minimal overhead. ([Source Code](https://github.com))

* [Grafana Beyla](https://grafana.com) - eBPF-based open-source application auto-instrumentation tool providing instant RED metrics and distributed traces without modifying application code. ([Source Code](https://github.com))

* [Pixie (CNCF)](https://px.dev) - Open-source Kubernetes observability tool using eBPF to automatically capture telemetry, full-body requests, and flamegraphs with zero manual instrumentation. ([Source Code](https://github.com))

* [Coroot](https://coroot.com) - Open-source eBPF-powered APM and observability platform featuring automated root-cause analysis, continuous profiling, and service maps. ([Source Code](https://github.com))



### OpenTelemetry Collectors, SDKs & Instrumentation Agents



* [OpenTelemetry (OTel)](https://opentelemetry.io) - CNCF vendor-neutral open-source observability framework providing standardized APIs, SDKs, auto-instrumentation agents, and collectors for traces, metrics, and logs. ([Source Code](https://github.com))

* [Grafana Alloy](https://grafana.com) - Open-source OpenTelemetry Collector distribution with built-in Prometheus pipelines, Pyroscope profiling, and Beyla eBPF support. ([Source Code](https://github.com))

* [Glowroot](https://glowroot.org) - Fast, lightweight, low-overhead open-source Java APM agent featuring transaction traces, slow trace profiling, and SQL capture. ([Source Code](https://github.com))



### Real User Monitoring (RUM), Frontend Performance & Error Tracking



* [Sentry (Self-Hosted)](https://sentry.io) - Open-source application monitoring platform offering frontend/backend error tracking, performance tracing, profiling, and session replay. ([Source Code](https://github.com))

* [GlitchTip](https://glitchtip.com) - Lightweight, open-source Sentry-compatible error tracking, uptime monitoring, and application performance monitoring platform. ([Source Code](https://gitlab.com))

* [Highlight.io](https://highlight.io) - Open-source full-stack monitoring platform combining session replay, error monitoring, logging, and distributed traces. ([Source Code](https://github.com))

* [OpenReplay](https://openreplay.com) - Self-hosted session replay and developer analytics suite capturing frontend network latency, console errors, and Core Web Vitals. ([Source Code](https://github.com))



### Metrics Engines, Dashboards & Infrastructure Monitoring



* [Grafana](https://grafana.com) - Industry-standard open-source visualization and observability console unifying APM traces, Prometheus metrics, Loki logs, and Pyroscope profiles. ([Source Code](https://github.com))

* [Prometheus](https://prometheus.io) - CNCF graduated open-source time-series monitoring system and alerting engine for application and microservice metrics. ([Source Code](https://github.com))

* [Netdata](https://netdata.cloud) - Real-time, per-second infrastructure and application monitoring tool with zero-configuration anomaly detection. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms



| Product | What it does | Pricing (entry paid tier) | Free tier limits |
| --- | --- | --- | --- |

| [Oracle Cloud Infrastructure (OCI) APM](https://oracle.com) | Enterprise cloud APM suite providing deep visibility into end-user experience, distributed tracing, synthetic monitoring, and Oracle ERP/database diagnostics. | $0.65 per billing unit of 100,000 tracing spans/hour (~$468/mo per unit if run 24×7), plus $0.02 per 10 synthetic monitor runs/hour | Always Free forever: 1 APM domain per region, 1,000 tracing spans/hour (excess spans throttled), 31-day trace retention, 10 synthetic monitor runs/hour. New accounts also get 30 days / $300 credit |

| [Datadog APM](https://datadoghq.com) | Cloud-scale application performance monitoring offering end-to-end distributed tracing, continuous profiler, database monitoring, Watchdog AI root-cause analysis, and RUM. | $31 per APM host/month billed annually ($36 on-demand); $35 Pro, $40 Enterprise. Includes 1M indexed spans + 150 GB ingested spans per host/month | No free APM tier. 14-day full-platform trial; the separate Datadog Free plan covers 5 infrastructure hosts only, with 1-day metric retention |

| [New Relic APM 360](https://newrelic.com) | Full-stack observability platform delivering code-level diagnostics, distributed tracing, browser/mobile monitoring, and New Relic AI troubleshooting. | $0.40/GB ingested data beyond the free allowance; Standard full-platform users $10 for the first seat + $99 per additional seat (max 5), Pro $349/user/yr | Free forever: 100 GB data ingest/month, 1 full-platform user (all 50+ capabilities incl. APM + distributed tracing), unlimited basic users, no credit card, no expiry |

| [Dynatrace](https://dynatrace.com) | AI-powered enterprise observability platform featuring OneAgent automatic instrumentation, Smartscape dependency mapping, and Davis AI causal root-cause analysis. | $58/month per 8 GiB host (Full-Stack Monitoring, billed at $0.01 per memory-GiB-hour); Infrastructure-only $29/month per host; containers $5 each, on an annual commitment | No perpetual free tier. 15-day free trial of the full platform (no credit card); trial ends and the environment is deactivated unless converted to a paid subscription |

| [Cisco AppDynamics](https://appdynamics.com) | Enterprise APM and business performance monitoring solution mapping application code execution directly to real-time business transactions. | Premium Edition (first tier with APM) from $33 per host (CPU core)/month billed annually; Enterprise Edition $50; Infrastructure-only $6/vCPU/month | No perpetual free tier. Free 15-day SaaS trial with full APM, database monitoring and transaction analytics, capped at 5 business transactions/minute and 1 agent per tier |

| [Elastic APM (Elastic Observability)](https://elastic.co) | Unified observability solution built on Elasticsearch combining OpenTelemetry-native APM, distributed tracing, logs, and AI Assistant diagnostics. | Elastic Cloud Hosted Standard from $99/month (120 GB storage, 2 availability zones); Serverless ingest from $0.09/GB and retention from $0.019/GB-month | No perpetual free cloud plan. 14-day Elastic Cloud trial: 1 hosted deployment with two 4 GB RAM instances + 240 GB storage (scale-down allowed) and 3 Serverless projects; self-managed Basic tier is free forever |

| [IBM Instana](https://ibm.com) | Automated real-time APM platform delivering 1-second metric granularity, end-to-end trace capture, and automated dependency mapping for microservices. | SaaS from $23.10 per Managed Virtual Server (MVS)/month with a 10-MVS minimum (~$231/mo); PayPerUse from $0.04 per MVS-hour; Standard full-stack list price $75/MVS/month | No perpetual free tier. 14-day free trial with full platform access (unlimited apps/users during the trial) plus a no-install demo sandbox with 2-minute onboarding |

| [Sentry](https://sentry.io) | Developer-first application monitoring platform uniting code-level error tracking, distributed performance tracing, profiling, and Seer AI debugging. | Team plan $26/month billed annually (or $29 monthly) for unlimited users, 50k errors, 5M spans, 5 GB logs and 50 replays/month; extra spans $2.00 per million | Free forever Developer plan: 1 user, 5,000 errors, 5M spans, 5 GB logs, 50 session replays, 1 uptime monitor, 1 cron monitor, 10 custom dashboards per month |
# Awesome-Application-Performance-Management-APM

# Awesome Application Performance Management (APM) [![Awesome](https://awesome.re)](https://awesome.re)

Top Application Performance Management APM (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source Application Performance Management (APM) & observability software, full-stack OpenTelemetry APM suites (Datadog / New Relic / Dynatrace alternatives), distributed tracing engines, continuous profiling & eBPF zero-code instrumentation tools, Real User Monitoring (RUM) & error tracking platforms, and commercial SaaS APM platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Full-Stack Open-Source APM & Observability Suites (Datadog / New Relic / Dynatrace Alternatives)](#full-stack-open-source-apm--observability-suites-datadog--new-relic--dynatrace-alternatives)
  - [Distributed Tracing Backends & Trace Visualization Engines](#distributed-tracing-backends--trace-visualization-engines)
  - [Continuous Profiling & eBPF Zero-Code APM Instrumentation](#continuous-profiling--ebpf-zero-code-apm-instrumentation)
  - [OpenTelemetry Collectors, SDKs & Instrumentation Agents](#opentelemetry-collectors-sdks--instrumentation-agents)
  - [Real User Monitoring (RUM), Frontend Performance & Error Tracking](#real-user-monitoring-rum-frontend-performance--error-tracking)
  - [Metrics Engines, Dashboards & Infrastructure Monitoring](#metrics-engines-dashboards--infrastructure-monitoring)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Full-Stack Open-Source APM & Observability Suites (Datadog / New Relic / Dynatrace Alternatives)

* [SigNoz](https://signoz.io) - Open-source APM, logs, metrics, and distributed tracing platform built natively on OpenTelemetry and ClickHouse for end-to-end service latency and error diagnostics. ([Source Code](https://github.com))
* [Apache SkyWalking](https://apache.org) - Mature open-source APM system designed specifically for microservices, cloud-native, and container-based architectures with automatic service dependency mapping. ([Source Code](https://github.com))
* [Uptrace](https://uptrace.dev) - Open-source OpenTelemetry APM tool offering distributed tracing, metrics, logs, and SQL-like query exploration across polyglot applications. ([Source Code](https://github.com))
* [HyperDX](https://hyperdx.io) - Developer-friendly open-source observability platform built on ClickHouse and OpenTelemetry unifying session replays, logs, metrics, and traces. ([Source Code](https://github.com))
* [Pinpoint](https://github.io) - Enterprise-grade open-source APM tool for large-scale distributed systems written in Java/PHP/Python with code-level call-stack visibility. ([Source Code](https://github.com))
* [OpenObserve](https://openobserve.ai) - Cloud-native open-source observability platform written in Rust for logs, metrics, traces, and RUM with significantly lower storage overhead. ([Source Code](https://github.com))
* [OneUptime](https://oneuptime.com) - Complete open-source observability and incident management platform combining APM tracing, logs, metrics, status pages, and on-call alerts. ([Source Code](https://github.com))

### Distributed Tracing Backends & Trace Visualization Engines

* [Jaeger](https://jaegertracing.io) - CNCF graduated open-source distributed tracing platform for monitoring, troubleshooting, and root-cause analysis in complex microservice environments. ([Source Code](https://github.com))
* [Grafana Tempo](https://grafana.com) - High-scale, cost-efficient open-source distributed tracing backend requiring only object storage (S3, GCS, Azure Blob) and integrating tightly with Grafana, Prometheus, and Loki. ([Source Code](https://github.com))
* [Zipkin](https://zipkin.io) - Classic open-source distributed tracing system helping gather timing data needed to troubleshoot latency problems in service architectures. ([Source Code](https://github.com))

### Continuous Profiling & eBPF Zero-Code APM Instrumentation

* [Grafana Pyroscope](https://grafana.com) - Open-source continuous profiling platform for debugging CPU, memory, and lock contention bottlenecks down to the exact line of code in production. ([Source Code](https://github.com))
* [Parca](https://parca.dev) - Open-source eBPF-based continuous profiling system for analyzing infrastructure and application CPU/memory performance with minimal overhead. ([Source Code](https://github.com))
* [Grafana Beyla](https://grafana.com) - eBPF-based open-source application auto-instrumentation tool providing instant RED metrics and distributed traces without modifying application code. ([Source Code](https://github.com))
* [Pixie (CNCF)](https://px.dev) - Open-source Kubernetes observability tool using eBPF to automatically capture telemetry, full-body requests, and flamegraphs with zero manual instrumentation. ([Source Code](https://github.com))
* [Coroot](https://coroot.com) - Open-source eBPF-powered APM and observability platform featuring automated root-cause analysis, continuous profiling, and service maps. ([Source Code](https://github.com))

### OpenTelemetry Collectors, SDKs & Instrumentation Agents

* [OpenTelemetry (OTel)](https://opentelemetry.io) - CNCF vendor-neutral open-source observability framework providing standardized APIs, SDKs, auto-instrumentation agents, and collectors for traces, metrics, and logs. ([Source Code](https://github.com))
* [Grafana Alloy](https://grafana.com) - Open-source OpenTelemetry Collector distribution with built-in Prometheus pipelines, Pyroscope profiling, and Beyla eBPF support. ([Source Code](https://github.com))
* [Glowroot](https://glowroot.org) - Fast, lightweight, low-overhead open-source Java APM agent featuring transaction traces, slow trace profiling, and SQL capture. ([Source Code](https://github.com))

### Real User Monitoring (RUM), Frontend Performance & Error Tracking

* [Sentry (Self-Hosted)](https://sentry.io) - Open-source application monitoring platform offering frontend/backend error tracking, performance tracing, profiling, and session replay. ([Source Code](https://github.com))
* [GlitchTip](https://glitchtip.com) - Lightweight, open-source Sentry-compatible error tracking, uptime monitoring, and application performance monitoring platform. ([Source Code](https://gitlab.com))
* [Highlight.io](https://highlight.io) - Open-source full-stack monitoring platform combining session replay, error monitoring, logging, and distributed traces. ([Source Code](https://github.com))
* [OpenReplay](https://openreplay.com) - Self-hosted session replay and developer analytics suite capturing frontend network latency, console errors, and Core Web Vitals. ([Source Code](https://github.com))

### Metrics Engines, Dashboards & Infrastructure Monitoring

* [Grafana](https://grafana.com) - Industry-standard open-source visualization and observability console unifying APM traces, Prometheus metrics, Loki logs, and Pyroscope profiles. ([Source Code](https://github.com))
* [Prometheus](https://prometheus.io) - CNCF graduated open-source time-series monitoring system and alerting engine for application and microservice metrics. ([Source Code](https://github.com))
* [Netdata](https://netdata.cloud) - Real-time, per-second infrastructure and application monitoring tool with zero-configuration anomaly detection. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Oracle Cloud Infrastructure (OCI) Application Performance Monitoring](https://oracle.com) - Enterprise cloud APM suite providing deep visibility into end-user experience, distributed tracing, synthetic monitoring, and Oracle ERP/database diagnostics.
* [Datadog APM](https://datadoghq.com) - Cloud-scale application performance monitoring offering end-to-end distributed tracing, continuous profiler, database monitoring, Watchdog AI root-cause analysis, and RUM.
* [New Relic APM 360](https://newrelic.com) - Full-stack observability platform delivering code-level diagnostics, distributed tracing, browser/mobile monitoring, and New Relic AI troubleshooting.
* [Dynatrace](https://dynatrace.com) - AI-powered enterprise observability platform featuring OneAgent automatic instrumentation, Smartscape dependency mapping, and Davis AI causal root-cause analysis.
* [Cisco AppDynamics](https://appdynamics.com) - Enterprise APM and business performance monitoring solution mapping application code execution directly to real-time business transactions.
* [Elastic APM (Elastic Observability)](https://elastic.co) - Unified observability solution built on Elasticsearch combining OpenTelemetry-native APM, distributed tracing, logs, and AI Assistant diagnostics.
* [IBM Instana](https://ibm.com) - Automated real-time APM platform delivering 1-second metric granularity, end-to-end trace capture, and automated dependency mapping for microservices.
* [Sentry](https://sentry.io) - Developer-first application monitoring platform uniting code-level error tracking, distributed performance tracing, profiling, and Seer AI debugging.
