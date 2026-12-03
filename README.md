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

* [Oracle Cloud Infrastructure (OCI) Application Performance Monitoring](https://oracle.com) - Enterprise cloud APM suite providing deep visibility into end-user experience, distributed tracing, synthetic monitoring, and Oracle ERP/database diagnostics.
* [Datadog APM](https://datadoghq.com) - Cloud-scale application performance monitoring offering end-to-end distributed tracing, continuous profiler, database monitoring, Watchdog AI root-cause analysis, and RUM.
* [New Relic APM 360](https://newrelic.com) - Full-stack observability platform delivering code-level diagnostics, distributed tracing, browser/mobile monitoring, and New Relic AI troubleshooting.
* [Dynatrace](https://dynatrace.com) - AI-powered enterprise observability platform featuring OneAgent automatic instrumentation, Smartscape dependency mapping, and Davis AI causal root-cause analysis.
* [Cisco AppDynamics](https://appdynamics.com) - Enterprise APM and business performance monitoring solution mapping application code execution directly to real-time business transactions.
* [Elastic APM (Elastic Observability)](https://elastic.co) - Unified observability solution built on Elasticsearch combining OpenTelemetry-native APM, distributed tracing, logs, and AI Assistant diagnostics.
* [IBM Instana](https://ibm.com) - Automated real-time APM platform delivering 1-second metric granularity, end-to-end trace capture, and automated dependency mapping for microservices.
* [Sentry](https://sentry.io) - Developer-first application monitoring platform uniting code-level error tracking, distributed performance tracing, profiling, and Seer AI debugging.
