# Awesome-Anomaly-Detection-Alerting

# Awesome-Anomaly-Detection-Alerting

# Awesome Anomaly Detection & Alerting [![Awesome](https://awesome.re)](https://awesome.re)

Top Anomaly Detection Alerting (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source anomaly detection & alerting software, AIOps alert correlation & routing engines, real-time infrastructure & APM monitoring tools with built-in ML anomaly detection, time-series & multivariate outlier detection libraries, log anomaly scanners, data observability platforms, and commercial SaaS anomaly detection & alerting platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [AIOps Alert Correlation, Routing & Incident Alerting Platforms](#aiops-alert-correlation-routing--incident-alerting-platforms)
  - [Infrastructure, APM & Log Observability Suites with Built-In Anomaly Detection](#infrastructure-apm--log-observability-suites-with-built-in-anomaly-detection)
  - [Time-Series & Multivariate Anomaly Detection Libraries](#time-series--multivariate-anomaly-detection-libraries)
  - [Log Anomaly Detection & Streaming Pattern Miners](#log-anomaly-detection--streaming-pattern-miners)
  - [Data Observability, Quality & Pipeline Anomaly Alerting (Monte Carlo Alternatives)](#data-observability-quality--pipeline-anomaly-alerting-monte-carlo-alternatives)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### AIOps Alert Correlation, Routing & Incident Alerting Platforms

* [Keep](https://keephq.dev) - Open-source AIOps and alert management platform featuring AI-driven alert correlation, deduplication, topology mapping, and automated multi-channel alerting workflows. ([Source Code](https://github.com))
* [Prometheus Alertmanager](https://prometheus.io) - Industry-standard open-source alert routing, grouping, silencing, inhibition, and deduplication engine for cloud-native observability stacks. ([Source Code](https://github.com))
* [Alerta](https://alerta.io) - Open-source monitoring system that consolidates, deduplicates, and correlates alerts from multiple monitoring tools into a single unified console. ([Source Code](https://github.com))
* [Grafana OnCall (OSS)](https://grafana.com) - Developer-friendly open-source incident response and on-call alerting tool with alert grouping, escalation chains, and Slack/Teams/SMS notifications. ([Source Code](https://github.com))
* [OneUptime](https://oneuptime.com) - Complete open-source observability and incident management platform combining status pages, on-call rotation, threshold/anomaly alerting, logs, and traces. ([Source Code](https://github.com))
* [ElastAlert 2](https://readthedocs.io) - Easy-to-use open-source framework for alerting on anomalies, spikes, flatlines, and other patterns of interest from data in Elasticsearch and OpenSearch. ([Source Code](https://github.com))

### Infrastructure, APM & Log Observability Suites with Built-In Anomaly Detection

* [Netdata](https://netdata.cloud) - Real-time, high-resolution infrastructure monitoring platform featuring built-in unsupervised machine learning anomaly detection across every collected metric out of the box. ([Source Code](https://github.com))
* [OpenSearch (Anomaly Detection Plugin)](https://opensearch.org) - Community-driven open-source search and log analytics suite featuring real-time Random Cut Forest (RCF) anomaly detection and automated alerting on streaming data. ([Source Code](https://github.com))
* [Zabbix](https://zabbix.com) - Enterprise-class open-source distributed monitoring solution supporting baseline anomaly detection functions (`trendavg`, `baselinewma`), predictive triggers, and automated escalations. ([Source Code](https://github.com))
* [SigNoz](https://signoz.io) - Open-source APM, logs, and distributed tracing platform built on OpenTelemetry and ClickHouse for detecting latency spikes, error anomalies, and alerting via Slack/PagerDuty/Webhooks. ([Source Code](https://github.com))
* [Grafana](https://grafana.com) - Leading open-source observability and dashboarding console supporting unified multi-source alerting, ML forecasting queries, and AI-assisted alert investigation. ([Source Code](https://github.com))
* [Cabot](https://cabotapp.com) - Self-hosted, easily deployable monitoring and alerting service tracking metrics and triggering phone, SMS, Slack, or email alerts on anomalies. ([Source Code](https://github.com))

### Time-Series & Multivariate Anomaly Detection Libraries

* [PyOD (Python Outlier Detection)](https://readthedocs.io) - Comprehensive open-source Python toolkit featuring 45+ algorithms (Isolation Forest, Autoencoders, ECOD, COPOD) for detecting multivariate outliers and anomalies. ([Source Code](https://github.com))
* [Merlion (Salesforce)](https://github.com) - Open-source machine learning framework for time-series intelligence providing end-to-end anomaly detection, forecasting, and ensemble models.
* [ADTK (Anomaly Detection Toolkit)](https://readthedocs.io) - Open-source Python package for unsupervised and rule-based time-series anomaly detection in operational metrics. ([Source Code](https://github.com))
* [River](https://riverml.xyz) - Open-source Python library for online/streaming machine learning, ideal for detecting real-time metric anomalies and adapting to concept drift. ([Source Code](https://github.com))
* [Alibi Detect](https://github.com) - Open-source Python library focused on outlier, adversarial, and drift detection for time-series, tabular, image, and text data.
* [STUMPY](https://readthedocs.io) - Powerful and scalable open-source Python library computing Matrix Profiles for time-series anomaly (discord) and motif discovery. ([Source Code](https://github.com))
* [Luminaire (Zillow)](https://github.com) - Open-source ML package providing automated anomaly detection and forecasting capabilities for high-frequency and batch time-series data.

### Log Anomaly Detection & Streaming Pattern Miners

* [LogAI (Salesforce)](https://github.com) - Open-source library for log analytics and intelligence supporting deep-learning log anomaly detection, clustering, and summarization.
* [Drain3 (IBM)](https://github.com) - Open-source online log template mining and streaming log parser used in AIOps pipelines to cluster millions of raw logs into structured events.
* [Loglizer (LogPAI)](https://github.com) - Open-source machine learning toolkit for automated log-based anomaly detection featuring PCA, Invariants Mining, and DeepLog implementations.

### Data Observability, Quality & Pipeline Anomaly Alerting (Monte Carlo Alternatives)

* [Elementary Data](https://elementary-data.com) - Open-source data observability and dbt-native anomaly detection platform monitoring volume, freshness, schema changes, and alerting via Slack/Teams. ([Source Code](https://github.com))
* [Soda Core](https://soda.io) - Open-source data reliability and testing framework featuring automated anomaly detection checks and alerting for data pipelines and warehouses. ([Source Code](https://github.com))
* [Great Expectations](https://greatexpectations.io) - Leading open-source Python framework for validating, documenting, and profiling data to catch pipeline anomalies and trigger notifications before bad data reaches production. ([Source Code](https://github.com))
* [Evidently AI](https://evidentlyai.com) - Open-source ML and data monitoring framework for detecting data drift, target drift, and statistical anomalies in production pipelines. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Dynatrace Performance Anomalies Detection (Davis AI)](https://dynatrace.com) - Hypermodal AI engine combining causal, predictive, and generative AI with Smartscape topology to automatically detect performance anomalies without static thresholds.
* [Anodot](https://anodot.com) - Autonomous AI-driven business and operational monitoring platform specializing in real-time multivariate time-series anomaly detection and instant alerting.
* [Datadog Watchdog](https://datadoghq.com) - Always-on algorithmic observability engine inside Datadog that automatically detects performance anomalies, correlates faulty deployments, and triggers smart alerts.
* [BigPanda](https://bigpanda.io) - AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights.
* [Moogsoft (Dell Technologies)](https://moogsoft.com) - Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, algorithmic correlation, and early anomaly detection.
* [New Relic AI](https://newrelic.com) - Full-stack observability platform offering proactive anomaly detection, alert correlation, and generative AI incident diagnostics.
* [Splunk IT Service Intelligence (ITSI)](https://splunk.com) - AIOps and service monitoring solution leveraging machine learning for adaptive thresholding, predictive health scores, and automated event alerting.
* [Monte Carlo](https://montecarlodata.com) - End-to-end Data Observability platform using machine learning to automatically detect data downtime, freshness, volume, and schema anomalies across warehouses.
