<p align="center">
  <img src="assets/banner.svg" alt="Awesome Anomaly Detection & Alerting Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Anomaly-Detection-Alerting/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Anomaly-Detection-Alerting?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚨 Awesome Anomaly Detection & Alerting [![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)

> **The definitive curated list of open-source and SaaS anomaly detection, AIOps alert correlation, real-time observability, and time-series outlier detection tools.** 🌟 Star this repository if you find it useful!

Whether you are building a **cloud-native observability stack**, reducing **alert fatigue with AIOps**, monitoring **data pipeline freshness and quality**, or detecting **multivariate time-series outliers** in Python, this guide brings together the best production-ready platforms and libraries.

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [🤖 AIOps Alert Correlation, Routing & Incident Alerting Platforms](#-aiops-alert-correlation-routing--incident-alerting-platforms)
  - [📊 Infrastructure, APM & Log Observability Suites with Built-In Anomaly Detection](#-infrastructure-apm--log-observability-suites-with-built-in-anomaly-detection)
  - [📈 Time-Series & Multivariate Anomaly Detection Libraries](#-time-series--multivariate-anomaly-detection-libraries)
  - [📜 Log Anomaly Detection & Streaming Pattern Miners](#-log-anomaly-detection--streaming-pattern-miners)
  - [🧪 Data Observability, Quality & Pipeline Anomaly Alerting](#-data-observability-quality--pipeline-anomaly-alerting)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📉 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 🛠️ Open-Source Software

> All open-source repositories below are sorted by GitHub Stars_Count (descending).

### 🤖 AIOps Alert Correlation, Routing & Incident Alerting Platforms

* [Keep](https://github.com/keephq/keep) [![Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers) - Open-source AIOps and alert management platform featuring AI-driven alert correlation, deduplication, topology mapping, and automated multi-channel alerting workflows.
* [Prometheus Alertmanager](https://github.com/prometheus/alertmanager) [![Stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers) - Industry-standard open-source alert routing, grouping, silencing, inhibition, and deduplication engine for cloud-native observability stacks.
* [OneUptime](https://github.com/OneUptime/oneuptime) [![Stars](https://img.shields.io/github/stars/OneUptime/oneuptime?style=social&color=white)](https://github.com/OneUptime/oneuptime/stargazers) - Complete open-source observability and incident management platform combining status pages, on-call rotation, threshold/anomaly alerting, logs, and traces.
* [Grafana OnCall](https://github.com/grafana/oncall) [![Stars](https://img.shields.io/github/stars/grafana/oncall?style=social&color=white)](https://github.com/grafana/oncall/stargazers) - Developer-friendly open-source incident response and on-call alerting tool with alert grouping, escalation chains, and Slack/Teams/SMS notifications.
* [Alerta](https://github.com/alerta/alerta) [![Stars](https://img.shields.io/github/stars/alerta/alerta?style=social&color=white)](https://github.com/alerta/alerta/stargazers) - Open-source monitoring system that consolidates, deduplicates, and correlates alerts from multiple monitoring tools into a single unified console.
* [ElastAlert 2](https://github.com/jertel/elastalert2) [![Stars](https://img.shields.io/github/stars/jertel/elastalert2?style=social&color=white)](https://github.com/jertel/elastalert2/stargazers) - Easy-to-use open-source framework for alerting on anomalies, spikes, flatlines, and other patterns of interest from data in Elasticsearch and OpenSearch.

### 📊 Infrastructure, APM & Log Observability Suites with Built-In Anomaly Detection

* [Netdata](https://github.com/netdata/netdata) [![Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) - Real-time, high-resolution infrastructure monitoring platform featuring built-in unsupervised machine learning anomaly detection across every collected metric out of the box.
* [Grafana](https://github.com/grafana/grafana) [![Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) - Leading open-source observability and dashboarding console supporting unified multi-source alerting, ML forecasting queries, and AI-assisted alert investigation.
* [SigNoz](https://github.com/SigNoz/signoz) [![Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) - Open-source APM, logs, and distributed tracing platform built on OpenTelemetry and ClickHouse for detecting latency spikes, error anomalies, and alerting via Slack/PagerDuty/Webhooks.
* [Zabbix](https://github.com/zabbix/zabbix) [![Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers) - Enterprise-class open-source distributed monitoring solution supporting baseline anomaly detection functions (`trendavg`, `baselinewma`), predictive triggers, and automated escalations.
* [Cabot](https://github.com/arachnys/cabot) [![Stars](https://img.shields.io/github/stars/arachnys/cabot?style=social&color=white)](https://github.com/arachnys/cabot/stargazers) - Self-hosted, easily deployable monitoring and alerting service tracking metrics and triggering phone, SMS, Slack, or email alerts on anomalies.
* [OpenSearch Anomaly Detection](https://github.com/opensearch-project/anomaly-detection) [![Stars](https://img.shields.io/github/stars/opensearch-project/anomaly-detection?style=social&color=white)](https://github.com/opensearch-project/anomaly-detection/stargazers) - Community-driven open-source search and log analytics plugin featuring real-time Random Cut Forest (RCF) anomaly detection and automated alerting on streaming data.

### 📈 Time-Series & Multivariate Anomaly Detection Libraries

* [PyOD (Python Outlier Detection)](https://github.com/yzhao062/pyod) [![Stars](https://img.shields.io/github/stars/yzhao062/pyod?style=social&color=white)](https://github.com/yzhao062/pyod/stargazers) - Comprehensive open-source Python toolkit featuring 45+ algorithms (Isolation Forest, Autoencoders, ECOD, COPOD) for detecting multivariate outliers and anomalies.
* [NuPIC (Numenta)](https://github.com/numenta/nupic) [![Stars](https://img.shields.io/github/stars/numenta/nupic?style=social&color=white)](https://github.com/numenta/nupic/stargazers) - Open-source machine intelligence platform based on Hierarchical Temporal Memory (HTM) for real-time streaming time-series anomaly detection.
* [River](https://github.com/online-ml/river) [![Stars](https://img.shields.io/github/stars/online-ml/river?style=social&color=white)](https://github.com/online-ml/river/stargazers) - Open-source Python library for online/streaming machine learning, ideal for detecting real-time metric anomalies and adapting to concept drift.
* [Merlion (Salesforce)](https://github.com/salesforce/Merlion) [![Stars](https://img.shields.io/github/stars/salesforce/Merlion?style=social&color=white)](https://github.com/salesforce/Merlion/stargazers) - Open-source machine learning framework for time-series intelligence providing end-to-end anomaly detection, forecasting, and ensemble models.
* [STUMPY](https://github.com/TDAmeritrade/stumpy) [![Stars](https://img.shields.io/github/stars/TDAmeritrade/stumpy?style=social&color=white)](https://github.com/TDAmeritrade/stumpy/stargazers) - Powerful and scalable open-source Python library computing Matrix Profiles for time-series anomaly (discord) and motif discovery.
* [Twitter AnomalyDetection](https://github.com/Twitter/AnomalyDetection) [![Stars](https://img.shields.io/github/stars/Twitter/AnomalyDetection?style=social&color=white)](https://github.com/Twitter/AnomalyDetection/stargazers) - Open-source R package using Seasonal Hybrid ESD (S-H-ESD) to detect both global and local anomalies in time-series data.
* [Alibi Detect](https://github.com/SeldonIO/alibi-detect) [![Stars](https://img.shields.io/github/stars/SeldonIO/alibi-detect?style=social&color=white)](https://github.com/SeldonIO/alibi-detect/stargazers) - Open-source Python library focused on outlier, adversarial, and drift detection for time-series, tabular, image, and text data.
* [Skyline (Etsy)](https://github.com/etsy/skyline) [![Stars](https://img.shields.io/github/stars/etsy/skyline?style=social&color=white)](https://github.com/etsy/skyline/stargazers) - Real-time anomaly detection system built to enable passive monitoring of hundreds of thousands of metrics without manually configured thresholds.
* [Luminol (LinkedIn)](https://github.com/linkedin/luminol) [![Stars](https://img.shields.io/github/stars/linkedin/luminol?style=social&color=white)](https://github.com/linkedin/luminol/stargazers) - Lightweight Python library for time-series anomaly detection and root-cause correlation across metrics.
* [ADTK (Anomaly Detection Toolkit)](https://github.com/arundo/adtk) [![Stars](https://img.shields.io/github/stars/arundo/adtk?style=social&color=white)](https://github.com/arundo/adtk/stargazers) - Open-source Python package for unsupervised and rule-based time-series anomaly detection in operational metrics.
* [Luminaire (Zillow)](https://github.com/zillow/luminaire) [![Stars](https://img.shields.io/github/stars/zillow/luminaire?style=social&color=white)](https://github.com/zillow/luminaire/stargazers) - Open-source ML package providing automated anomaly detection and forecasting capabilities for high-frequency and batch time-series data.
* [Surus (Netflix)](https://github.com/Netflix/surus) [![Stars](https://img.shields.io/github/stars/Netflix/surus?style=social&color=white)](https://github.com/Netflix/surus/stargazers) - Open-source toolkit providing Robust PCA (RPCA) implementations in Pig/Hive/R for scalable anomaly detection in large datasets.

### 📜 Log Anomaly Detection & Streaming Pattern Miners

* [Loglizer (LogPAI)](https://github.com/logpai/loglizer) [![Stars](https://img.shields.io/github/stars/logpai/loglizer?style=social&color=white)](https://github.com/logpai/loglizer/stargazers) - Open-source machine learning toolkit for automated log-based anomaly detection featuring PCA, Invariants Mining, and DeepLog implementations.
* [Drain3](https://github.com/logpai/Drain3) [![Stars](https://img.shields.io/github/stars/logpai/Drain3?style=social&color=white)](https://github.com/logpai/Drain3/stargazers) - Open-source online log template mining and streaming log parser used in AIOps pipelines to cluster millions of raw logs into structured events.

### 🧪 Data Observability, Quality & Pipeline Anomaly Alerting

* [Great Expectations](https://github.com/great-expectations/great_expectations) [![Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers) - Leading open-source Python framework for validating, documenting, and profiling data to catch pipeline anomalies and trigger notifications before bad data reaches production.
* [Evidently AI](https://github.com/evidentlyai/evidently) [![Stars](https://img.shields.io/github/stars/evidentlyai/evidently?style=social&color=white)](https://github.com/evidentlyai/evidently/stargazers) - Open-source ML and data monitoring framework for detecting data drift, target drift, and statistical anomalies in production pipelines.
* [Soda Core](https://github.com/sodadata/soda-core) [![Stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers) - Open-source data reliability and testing framework featuring automated anomaly detection checks and alerting for data pipelines and warehouses.
* [Elementary Data](https://github.com/elementary-data/elementary) [![Stars](https://img.shields.io/github/stars/elementary-data/elementary?style=social&color=white)](https://github.com/elementary-data/elementary/stargazers) - Open-source data observability and dbt-native anomaly detection platform monitoring volume, freshness, schema changes, and alerting via Slack/Teams.

---

## ☁️ SaaS / Hosted Platforms

### 📉 Sector Overview & Market Dynamics

The global AIOps, anomaly detection, and observability software market is estimated at **$8.5 billion to $15 billion** (growing at ~24%–32% CAGR). The sector is **moderately fragmented with strong consolidation tendencies**: while hundreds of specialized startups and open-source tools compete in niche pillars (such as data observability or log parsing), a handful of large platform vendors (including Datadog, Dynatrace, and Cisco/Splunk) command a substantial share of enterprise spend and actively acquire point solutions.

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Moogsoft (Dell Technologies)](https://moogsoft.com) | Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, algorithmic correlation, and early anomaly detection. | Enterprise quote-based (bundled via Dell ISG/AIOps portfolios; no public list price) | No self-serve free tier; custom enterprise PoC / demo coordinated via Dell sales | ~$200B–$230B+ market cap (parent Dell Technologies; $113.5B FY26 revenue; Moogsoft raised $94.6M pre-acquisition) |
| [Datadog Watchdog](https://datadoghq.com) | Always-on algorithmic observability engine inside Datadog that automatically detects performance anomalies, correlates faulty deployments, and triggers smart alerts. | Starts at **$15/host/month** (Infrastructure Pro, billed annually; $18/month on-demand) | **Free forever:** up to 5 hosts, 1-day metric retention (excludes APM & Watchdog) | ~$56B–$60B market cap (~$4.28B TTM revenue) |
| [Splunk IT Service Intelligence (ITSI)](https://splunk.com) | AIOps and service monitoring solution leveraging machine learning for adaptive thresholding, predictive health scores, and automated event alerting. | Premium add-on on top of Splunk Enterprise/Cloud (ingest-based per GB/day or workload-based SVCs/vCPUs) | No public self-serve free tier; temporary developer/trial license (up to 6 months, ingest-capped) via sales | $28B acquisition valuation (acquired by Cisco) |
| [Dynatrace Performance Anomalies Detection (Davis AI)](https://dynatrace.com) | Hypermodal AI engine combining causal, predictive, and generative AI with Smartscape topology to automatically detect performance anomalies without static thresholds. | Starts at **$7/month per host** (Foundation & Discovery) / **$29/month per host** (Infrastructure) / **$58/month** per 8 GiB host (Full-Stack) | **15-day free trial:** capped at 200,000 Davis Data Units (DDUs) & ~381 metrics at 1-min intervals; no permanent free tier | ~$12.5B–$13.6B market cap (~$2.02B annual revenue) |
| [New Relic AI](https://newrelic.com) | Full-stack observability platform offering proactive anomaly detection, alert correlation, and generative AI incident diagnostics. | Standard tier: **$10/month** for 1st full user ($99/month additional); overages **$0.40/GB** | **Free forever:** 100 GB/month data ingest (hard stop), 1 full platform user, unlimited basic users, 8-day retention, 500 synthetic checks/month | ~$6.5B acquisition valuation (taken private in 2023; ~$900M+ ARR) |
| [Monte Carlo](https://montecarlodata.com) | End-to-end Data Observability platform using machine learning to automatically detect data downtime, freshness, volume, and schema anomalies across warehouses. | Starts at **~$30,000–$50,000/year** (entry-level credit tier, ~1,000 monitors) | No self-serve free tier; **2-to-4 week PoC** scoped to a limited subset of data sources/tables | ~$1.6B valuation (Series D) |
| [BigPanda](https://bigpanda.io) | AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights. | Starts at **20,000 universal credits** minimum on 1–3 year enterprise contracts | No self-serve free tier; guided **Proof of Value (PoV)** on a subset of live incident streams | ~$1.2B valuation (~$67M–$80M est. ARR) |
| [Anodot](https://anodot.com) | Autonomous AI-driven business and operational monitoring platform specializing in real-time multivariate time-series anomaly detection and instant alerting. | Starts at **~$2,000/month** (~$24,000+/year) for baseline business/metric monitoring | No self-serve free tier; **30-to-60 day scoped PoC / pilot** connected to primary data sources | ~$65M–$69M total funding (~$1.5M–$14M est. ARR; valuation undisclosed) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Anomaly-Detection-Alerting&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Anomaly-Detection-Alerting&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Anomaly Detection & Alerting**! 🙏

If this curated list helped you discover a new tool or saved you research time:
- ⭐ **Star** this repository
- 🍴 **Fork** it to build your own reference
- 📢 **Share** it with your team and community
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)
