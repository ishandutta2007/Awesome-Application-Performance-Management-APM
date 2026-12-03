<div align="center">
  <img src="assets/banner.svg" alt="Awesome Application Performance Management (APM) and Observability — open-source APM tools, OpenTelemetry tracing backends and SaaS APM platforms" width="100%" />
</div>

# Awesome Application Performance Management (APM) & Observability 🚀

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome list badge" /></a>
  <a href="https://creativecommons.org/publicdomain/zero/1.0/"><img src="https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg" alt="CC0 1.0 license" /></a>
  <a href="https://opentelemetry.io"><img src="https://img.shields.io/badge/OpenTelemetry-native-blue?logo=opentelemetry&logoColor=white" alt="OpenTelemetry native" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Application-Performance-Management-APM/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="Pull requests welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Application Performance Management (APM)** is the practice of monitoring, tracing and diagnosing the performance of applications and microservices. This list is a curated, continuously updated directory of the best **open-source APM and observability software**, full-stack **OpenTelemetry** APM suites positioned as **Datadog, New Relic and Dynatrace alternatives**, **distributed tracing** engines, **continuous profiling** and **eBPF zero-code instrumentation** tools, **Real User Monitoring (RUM)** and **error tracking** platforms, **metrics, logs and infrastructure monitoring** stacks, plus a pricing comparison of the leading **commercial SaaS APM platforms**.

Every entry answers the same questions: what the tool does, how much it costs at its entry paid tier, exactly what its free tier allows, and how big the vendor is. Open-source projects carry live GitHub star badges and are ordered by popularity inside each category.

## 📚 Contents

- [🛠️ Open-Source Software](#open-source-software)
  - [🏆 Full-Stack APM & Observability Suites](#suites)
  - [🕸️ Distributed Tracing Backends](#tracing)
  - [⚡ Continuous Profiling & eBPF Instrumentation](#profiling)
  - [📡 OpenTelemetry Collectors & Agents](#otel)
  - [🖥️ RUM, Frontend Performance & Error Tracking](#rum)
  - [📊 Metrics, Dashboards & Infrastructure Monitoring](#metrics)
- [📈 Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms (with pricing)](#saas--hosted-platforms)
- [🤝 Contributing](#contributing)
- [💖 Support](#support)
- [📄 License](#license)
- [⭐ Star History](#star-history)

---

<a id="open-source-software"></a>

## 🛠️ Open-Source Software

Self-hostable and free-to-run APM, tracing, profiling and observability software. Each project is sorted by its GitHub star count (highest first), and the star badge links straight to the repository's stargazers page.

<a id="suites"></a>

### 🏆 Full-Stack Open-Source APM & Observability Suites (Datadog / New Relic / Dynatrace Alternatives)

* [SigNoz](https://signoz.io) [![GitHub stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) - Open-source APM, logs, metrics and distributed tracing platform built natively on OpenTelemetry and ClickHouse for end-to-end service latency and error diagnostics. ([Source Code](https://github.com/SigNoz/signoz))
* [Apache SkyWalking](https://skywalking.apache.org) [![GitHub stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers) - Mature Apache open-source APM system for microservices, cloud-native and container architectures, with automatic service topology mapping. ([Source Code](https://github.com/apache/skywalking))
* [OpenObserve](https://openobserve.ai) [![GitHub stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers) - Cloud-native observability platform written in Rust for logs, metrics, traces and RUM, with dramatically lower storage overhead than Elasticsearch. ([Source Code](https://github.com/openobserve/openobserve))
* [Apache Pinpoint](https://pinpoint-apm.github.io/pinpoint/) [![GitHub stars](https://img.shields.io/github/stars/pinpoint-apm/pinpoint?style=social&color=white)](https://github.com/pinpoint-apm/pinpoint/stargazers) - Enterprise-grade APM for large-scale distributed Java, PHP and Python systems with code-level call-stack visibility and server-map topology. ([Source Code](https://github.com/pinpoint-apm/pinpoint))
* [HyperDX](https://hyperdx.io) [![GitHub stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers) - Developer-friendly observability platform on ClickHouse and OpenTelemetry that unifies session replays, logs, metrics and traces. ([Source Code](https://github.com/hyperdxio/hyperdx))
* [OneUptime](https://oneuptime.com) [![GitHub stars](https://img.shields.io/github/stars/OneUptime/oneuptime?style=social&color=white)](https://github.com/OneUptime/oneuptime/stargazers) - Complete open-source observability and incident management platform combining APM tracing, logs, metrics, status pages and on-call alerts. ([Source Code](https://github.com/OneUptime/oneuptime))
* [Uptrace](https://uptrace.dev) [![GitHub stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers) - Open-source OpenTelemetry APM offering distributed tracing, metrics, logs and SQL-like query exploration across polyglot applications. ([Source Code](https://github.com/uptrace/uptrace))

<a id="tracing"></a>

### 🕸️ Distributed Tracing Backends & Trace Visualization Engines

* [Jaeger](https://www.jaegertracing.io) [![GitHub stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) - CNCF-graduated open-source distributed tracing platform for monitoring, troubleshooting and root-cause analysis in microservice environments. ([Source Code](https://github.com/jaegertracing/jaeger))
* [Zipkin](https://zipkin.io) [![GitHub stars](https://img.shields.io/github/stars/openzipkin/zipkin?style=social&color=white)](https://github.com/openzipkin/zipkin/stargazers) - Classic open-source distributed tracing system that gathers the timing data needed to troubleshoot latency problems in service architectures. ([Source Code](https://github.com/openzipkin/zipkin))
* [Grafana Tempo](https://grafana.com/oss/tempo/) [![GitHub stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers) - High-scale, cost-efficient tracing backend that needs only object storage (S3, GCS, Azure Blob) and integrates tightly with Grafana, Prometheus and Loki. ([Source Code](https://github.com/grafana/tempo))

<a id="profiling"></a>

### ⚡ Continuous Profiling & eBPF Zero-Code APM Instrumentation

* [Grafana Pyroscope](https://grafana.com/oss/pyroscope/) [![GitHub stars](https://img.shields.io/github/stars/grafana/pyroscope?style=social&color=white)](https://github.com/grafana/pyroscope/stargazers) - Open-source continuous profiling platform for debugging CPU, memory and lock-contention bottlenecks down to the exact line of code in production. ([Source Code](https://github.com/grafana/pyroscope))
* [Coroot](https://coroot.com) [![GitHub stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers) - eBPF-powered APM and observability platform with automated root-cause analysis, continuous profiling and live service maps. ([Source Code](https://github.com/coroot/coroot))
* [Pixie (CNCF)](https://px.dev) [![GitHub stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers) - Kubernetes observability tool using eBPF to capture telemetry, full-body requests and flamegraphs with zero manual instrumentation. ([Source Code](https://github.com/pixie-io/pixie))
* [Parca](https://www.parca.dev) [![GitHub stars](https://img.shields.io/github/stars/parca-dev/parca?style=social&color=white)](https://github.com/parca-dev/parca/stargazers) - eBPF-based continuous profiling system for analysing infrastructure and application CPU and memory performance with minimal overhead. ([Source Code](https://github.com/parca-dev/parca))
* [DeepFlow](https://deepflow.io) [![GitHub stars](https://img.shields.io/github/stars/deepflowio/deepflow?style=social&color=white)](https://github.com/deepflowio/deepflow/stargazers) - Zero-code eBPF observability platform delivering distributed tracing, network performance monitoring and continuous profiling for cloud-native workloads. ([Source Code](https://github.com/deepflowio/deepflow))
* [Grafana Beyla](https://grafana.com/oss/beyla-ebpf/) [![GitHub stars](https://img.shields.io/github/stars/grafana/beyla?style=social&color=white)](https://github.com/grafana/beyla/stargazers) - eBPF auto-instrumentation agent that produces instant RED metrics and distributed traces without touching application code. ([Source Code](https://github.com/grafana/beyla))

<a id="otel"></a>

### 📡 OpenTelemetry Collectors, SDKs & Instrumentation Agents

* [OpenTelemetry Collector](https://opentelemetry.io) [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) - CNCF vendor-neutral observability framework with standard APIs, SDKs, auto-instrumentation agents and collectors for traces, metrics and logs. ([Source Code](https://github.com/open-telemetry/opentelemetry-collector))
* [OpenTelemetry Collector Contrib](https://opentelemetry.io/docs/collector/) [![GitHub stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers) - Community collector distribution bundling hundreds of receivers, processors, exporters and connectors for production telemetry pipelines. ([Source Code](https://github.com/open-telemetry/opentelemetry-collector-contrib))
* [Grafana Alloy](https://grafana.com/oss/alloy/) [![GitHub stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers) - OpenTelemetry Collector distribution with built-in Prometheus pipelines, Pyroscope profiling and Beyla eBPF support. ([Source Code](https://github.com/grafana/alloy))
* [Glowroot](https://glowroot.org) [![GitHub stars](https://img.shields.io/github/stars/glowroot/glowroot?style=social&color=white)](https://github.com/glowroot/glowroot/stargazers) - Fast, lightweight, low-overhead open-source Java APM agent with transaction traces, slow-trace profiling and SQL capture. ([Source Code](https://github.com/glowroot/glowroot))
* [Elastic APM Server](https://www.elastic.co/observability/apm) [![GitHub stars](https://img.shields.io/github/stars/elastic/apm-server?style=social&color=white)](https://github.com/elastic/apm-server/stargazers) - Open-source intake server that receives data from Elastic APM agents and OpenTelemetry, enriches spans and writes them to Elasticsearch. ([Source Code](https://github.com/elastic/apm-server))
* [inspectIT Ocelot](https://www.inspectit.rocks) [![GitHub stars](https://img.shields.io/github/stars/inspectIT/inspectit-ocelot?style=social&color=white)](https://github.com/inspectIT/inspectit-ocelot/stargazers) - Zero-config Java agent built on OpenTelemetry that supports dynamic runtime instrumentation without restarting the application. ([Source Code](https://github.com/inspectIT/inspectit-ocelot))

<a id="rum"></a>

### 🖥️ Real User Monitoring (RUM), Frontend Performance & Error Tracking

* [Sentry (Self-Hosted)](https://sentry.io) [![GitHub stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers) - Open-source application monitoring platform with frontend and backend error tracking, performance tracing, profiling and session replay. ([Source Code](https://github.com/getsentry/sentry))
* [OpenReplay](https://openreplay.com) [![GitHub stars](https://img.shields.io/github/stars/openreplay/openreplay?style=social&color=white)](https://github.com/openreplay/openreplay/stargazers) - Self-hosted session replay and developer analytics suite capturing frontend network latency, console errors and Core Web Vitals. ([Source Code](https://github.com/openreplay/openreplay))
* [Highlight.io](https://highlight.io) [![GitHub stars](https://img.shields.io/github/stars/highlight-run/highlight?style=social&color=white)](https://github.com/highlight-run/highlight/stargazers) - Full-stack monitoring platform combining session replay, error monitoring, logging and distributed traces. ([Source Code](https://github.com/highlight-run/highlight))
* [Grafana Faro](https://grafana.com/oss/faro/) [![GitHub stars](https://img.shields.io/github/stars/grafana/faro-web-sdk?style=social&color=white)](https://github.com/grafana/faro-web-sdk/stargazers) - Frontend observability SDK that instruments web apps and ships Core Web Vitals, errors, logs and traces to any OpenTelemetry backend. ([Source Code](https://github.com/grafana/faro-web-sdk))
* [GlitchTip](https://glitchtip.com) [![GitLab stars](https://img.shields.io/gitlab/stars/glitchtip%2Fglitchtip-backend?style=social&color=white)](https://gitlab.com/glitchtip/glitchtip-backend/-/stargazers) - Lightweight, Sentry-compatible error tracking, uptime monitoring and application performance monitoring platform. ([Source Code](https://gitlab.com/glitchtip/glitchtip-backend))

<a id="metrics"></a>

### 📊 Metrics Engines, Dashboards & Infrastructure Monitoring

* [Netdata](https://www.netdata.cloud) [![GitHub stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) - Real-time, per-second infrastructure and application monitoring with zero-configuration anomaly detection. ([Source Code](https://github.com/netdata/netdata))
* [Grafana](https://grafana.com) [![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) - Industry-standard visualization and observability console unifying APM traces, Prometheus metrics, Loki logs and Pyroscope profiles. ([Source Code](https://github.com/grafana/grafana))
* [Prometheus](https://prometheus.io) [![GitHub stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers) - CNCF-graduated time-series monitoring system and alerting engine for application and microservice metrics. ([Source Code](https://github.com/prometheus/prometheus))
* [Grafana Loki](https://grafana.com/oss/loki/) [![GitHub stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers) - Horizontally scalable, label-indexed log aggregation system built to be cheap to run and correlated with Grafana metrics and traces. ([Source Code](https://github.com/grafana/loki))
* [VictoriaMetrics](https://victoriametrics.com) [![GitHub stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers) - High-performance, low-cost time-series database compatible with Prometheus, Graphite and OpenTelemetry ingest. ([Source Code](https://github.com/VictoriaMetrics/VictoriaMetrics))
* [Apache HertzBeat](https://hertzbeat.apache.org) [![GitHub stars](https://img.shields.io/github/stars/apache/hertzbeat?style=social&color=white)](https://github.com/apache/hertzbeat/stargazers) - Agentless real-time monitoring platform with threshold alerting, status pages and 100+ out-of-the-box integration templates. ([Source Code](https://github.com/apache/hertzbeat))
* [Zabbix](https://www.zabbix.com) [![GitHub stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers) - Enterprise-grade monitoring platform for networks, servers and applications with distributed polling and flexible alerting. ([Source Code](https://github.com/zabbix/zabbix))

---

<a id="sector-overview--market-dynamics"></a>

## 📈 Sector Overview & Market Dynamics

The global **Application Performance Management (APM)** market is estimated at roughly **$10.3B in 2026** and projected to pass **$24B by 2034** (≈11% CAGR), while the wider **observability tools and platforms** market — APM plus logs, tracing, profiling and AIOps — sits near **$14.2B in 2026** and is tracking toward **$53B by 2035** at ≈16% CAGR. Definitions vary widely, and some analysts put APM alone as high as **$15.9B in 2026**.

The sector is **moderately fragmented, tilting toward concentration**. Datadog ($3.43B FY2025 revenue), Dynatrace (~$2.05B ARR) and Splunk/AppDynamics inside Cisco hold a large share of paid APM spend and sit consistently in the leaders' quadrant — yet no vendor is close to winner-take-all, and the top three still account for well under half of total spend. Below them sit Elastic, IBM Instana, New Relic, Oracle and dozens of regional and niche vendors, while OpenTelemetry plus mature open-source projects (Grafana, Prometheus, SigNoz, Jaeger) keep downward pressure on price and make switching costs unusually low for enterprise software.

<a id="saas--hosted-platforms"></a>

## ☁️ SaaS / Hosted Platforms

Commercial APM and observability platforms, sorted by **company size (revenue, largest first)**. Private vendors show the last disclosed revenue and their latest valuation. Prices are published US list prices as of December 2026 and exclude tax and volume discounts.

| Product | What it does | Pricing (entry paid tier) | Free tier limits | Company size (revenue) |
| --- | --- | --- | --- | --- |
| [IBM Instana](https://www.ibm.com/products/instana/observability-as-a-service) | Automated real-time APM with 1-second metric granularity, end-to-end trace capture and automatic dependency mapping. | SaaS from $23.10 per Managed Virtual Server (MVS)/month with a 10-MVS minimum (~$231/mo); PayPerUse from $0.04 per MVS-hour; Standard full-stack list price $75/MVS/month | No perpetual free tier. 14-day free trial with full platform access (unlimited apps and users during the trial), plus a no-install demo sandbox | ≈$67.5B annual revenue (IBM, parent) |
| [Oracle Cloud Infrastructure (OCI) APM](https://www.oracle.com/manageability/application-performance-monitoring/) | Cloud APM with distributed tracing, synthetic monitoring and Oracle ERP/database diagnostics. | $0.65 per billing unit of 100,000 tracing spans/hour (~$468/mo per unit run 24×7), plus $0.02 per 10 synthetic monitor runs/hour | Always Free forever: 1 APM domain per region, 1,000 tracing spans/hour (excess throttled), 31-day trace retention, 10 synthetic monitor runs/hour; new accounts also get 30 days / $300 credit | ≈$67.4B annual revenue (Oracle, parent) |
| [Cisco AppDynamics](https://www.appdynamics.com) | Enterprise APM that maps code execution directly to real-time business transactions. | Premium Edition (first tier with APM) from $33 per host (CPU core)/month billed annually; Enterprise Edition $50; Infrastructure-only $6/vCPU/month | No perpetual free tier. Free 15-day SaaS trial with full APM, database monitoring and transaction analytics, capped at 5 business transactions/minute and 1 agent per tier | ≈$63.3B annual revenue (Cisco, parent) |
| [Datadog APM](https://www.datadoghq.com/product/apm/) | Cloud-scale APM with distributed tracing, continuous profiler, database monitoring, Watchdog AI root-cause analysis and RUM. | $31 per APM host/month billed annually ($36 on-demand); $35 Pro, $40 Enterprise. Includes 1M indexed spans + 150 GB ingested spans per host/month | No free APM tier. 14-day full-platform trial; the separate Datadog Free plan covers 5 infrastructure hosts only, with 1-day metric retention | ≈$3.43B annual revenue (FY2025) |
| [Dynatrace](https://www.dynatrace.com) | AI-powered observability with OneAgent auto-instrumentation, Smartscape dependency mapping and Davis AI root cause. | $58/month per 8 GiB host (Full-Stack Monitoring, billed at $0.01 per memory-GiB-hour); Infrastructure-only $29/month per host; containers $5 each, annual commitment | No perpetual free tier. 15-day free trial of the full platform, no credit card; the environment is deactivated unless converted to a paid subscription | ≈$2.02B annual revenue (FY2026) |
| [Elastic APM (Elastic Observability)](https://www.elastic.co/observability/application-performance-monitoring) | OpenTelemetry-native APM, distributed tracing and logs on Elasticsearch, with AI Assistant diagnostics. | Elastic Cloud Hosted Standard from $99/month (120 GB storage, 2 availability zones); Serverless ingest from $0.09/GB and retention from $0.019/GB-month | No perpetual free cloud plan. 14-day Elastic Cloud trial: 1 hosted deployment with two 4 GB RAM instances + 240 GB storage and 3 Serverless projects; self-managed Basic tier is free forever | ≈$1.74B annual revenue (FY2026) |
| [New Relic APM 360](https://newrelic.com/platform/application-performance-monitoring) | Full-stack observability with code-level diagnostics, distributed tracing and New Relic AI troubleshooting. | $0.40/GB ingested data beyond the free allowance; Standard full-platform users $10 for the first seat + $99 per additional seat (max 5), Pro $349/user/yr | Free forever: 100 GB data ingest/month, 1 full-platform user (all 50+ capabilities incl. APM and distributed tracing), unlimited basic users, no credit card, no expiry | ≈$1.0B annual revenue (last public, FY2023; private) |
| [Sentry](https://sentry.io) | Developer-first error tracking, distributed performance tracing, profiling and Seer AI debugging. | Team plan $26/month billed annually (or $29 monthly) for unlimited users, 50k errors, 5M spans, 5 GB logs and 50 replays/month; extra spans $2.00 per million | Free forever Developer plan: 1 user, 5,000 errors, 5M spans, 5 GB logs, 50 session replays, 1 uptime monitor, 1 cron monitor, 10 custom dashboards per month | ≈$100M+ annual revenue ($3B Series E valuation) |

<a id="contributing"></a>

## 🤝 Contributing

Contributions are welcome! Please open a Pull Request with new open-source or SaaS APM tools, corrected pricing, or clearer descriptions. Keep entries alphabetical-independent but star-sorted within a section, and cite a public source for any price you change.

<a id="support"></a>

## 💖 Support

Thank you for reading **Awesome Application Performance Management (APM)** 🙏 — it exists because people like you keep it accurate. If it saved you a vendor evaluation, please:

- ⭐ **Star** this repository so other engineers can find it
- 🍴 **Fork** it and send back the tools you use in production
- 📢 **Share** it with your team, on your blog or in your community
- ☕ **[Buy a coffee / sponsor the project](https://github.com/sponsors/ishandutta2007)** via the Sponsor Dashboard

<a id="license"></a>

## 📄 License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

Released under CC0 1.0 — public domain, use it however you like.

<a id="star-history"></a>

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Application-Performance-Management-APM&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Application-Performance-Management-APM&type=date&legend=top-left)
