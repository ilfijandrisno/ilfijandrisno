<div align="center">
  <img src="img/github-header-image.png" alt="Ilfi Jandrisno - Senior Data Engineer & Data Architecture" width="100%" />

  # Ilfi Jandrisno
  ### Senior Data Engineer · Data Architecture & Cloud Data Platforms

  **8+ Years in Banking & Financial Services · Legacy-to-Cloud Modernization · AWS · CDC & Event Streaming**

  Bridging enterprise on-premises data platforms and modern AWS cloud architectures—delivering reliable, metadata-driven pipelines, analytical warehouses, and real-time CDC systems.

  [Portfolio](https://ilfijandrisno.github.io/) · [LinkedIn](https://www.linkedin.com/in/ilfijandrisno/) · [Resume (PDF)](files/Ilfi_Jandrisno_Senior_Data_Engineer_Resume.pdf) · [Flagship Architecture ↓](#flagship-architecture)

</div>

---

## 👋 About Me

I am a **Senior Data Engineer** with **8+ years of experience in banking and financial services**, focused on **Data Architecture and Cloud Platform Modernization**.

Having worked across both **mission-critical on-premises enterprise platforms** (MPP architectures, Master Data Management, HA/HADR, and financial regulatory reporting) and **modern AWS cloud data platforms**, I bridge high-level architectural design—system boundaries, cost/SLA trade-offs, and migration strategy—with hands-on, production-grade implementation.

My core engineering & architectural focus includes:

- **Legacy-to-Cloud Modernization:** Blueprinting and executing zero-data-loss migrations from on-premises relational workloads (MySQL, SQL Server, SSIS) to scalable AWS data platforms.
- **Metadata-Driven Platform Architecture:** Designing configuration-driven orchestration frameworks that scale across dozens of enterprise pipelines without duplicating workflow code.
- **CDC & Real-Time Event Parity:** Architecting dual-path Change Data Capture (AWS DMS) and WAL-based event streaming (Debezium + Apache Kafka) to serve both analytical warehouses and operational consumers.
- **Technical Leadership & Operational Rigor:** Driving technology R&D/PoCs, authoring implementation guidelines, and embedding idempotent merges, atomic reconciliation, CI/CD, and observability into platform design.

---

<a id="flagship-architecture"></a>
## 🏆 Flagship Architecture Showcase

### Enterprise Data Platform Modernization (AWS · Spark · CDC · Kafka)

> **Independently authored reference architecture blueprint and hardened implementation** demonstrating how legacy on-premises workloads (**Core Banking MySQL** + **SQL Server / SSIS**) are modernized into a **metadata-driven, dual-path CDC, multi-engine AWS cloud data platform** with real-time downstream event distribution.

<a href="https://github.com/ilfijandrisno/enterprise-data-platform-modernization">
  <img src="img/enterprise-data-platform-modernization-arch.png" alt="Enterprise Data Platform Modernization — End-to-End AWS & Kafka Architecture" width="100%" />
</a>

| Architectural Dimension | Design & Production Proof |
| :--- | :--- |
| **Zero-Code Pipeline Scaling** | Single metadata-driven **AWS Step Functions** master controller (`00-master`) dispatching **4 pluggable execution engines** (EMR Spark, AWS Glue/Hudi, Serverless Lambda S3 Housekeeping, DMS + SP Migration)—scaling across **46+ enterprise pipelines** on 5-minute, hourly, and daily **BMC Control-M** SLAs. |
| **Cost-Optimized Dual-Path CDC** | Replicates Core Banking MySQL via **AWS DMS** simultaneously to **Amazon Redshift (`core_stream`)** for fast current-state joins and to **S3 Parquet → Redshift Spectrum (`core_ext`)** for low-cost incremental delta detection governed by dynamic time-of-day windows. |
| **Decoupled Analytical vs. Serving** | Executes heavy MPP transformations in **Redshift** and transfers deltas via **Amazon EMR (Spark)** (with UTF-8 NUL-byte sanitization) into **Amazon Aurora PostgreSQL** using checksum-driven idempotent merges and atomic row-count/max-ID reconciliation. |
| **Zero-Data-Loss Cutover & Streaming** | Migrates legacy SQL Server databases (`hist → public`) via versioned SPs with sequence resets, then captures Aurora PostgreSQL WAL changes (`REPLICA IDENTITY FULL`) via **Debezium + Apache Kafka** to preserve real-time event contracts for downstream squads. |
| **Production Hardening & Rigor** | Identifies and fixes **8 real-world production defects** (concurrent S3 report overwrites, swallowed SMTP failures, SQL interpolation, over-permissive IAM, etc.), backed by **ADRs**, **CloudFormation + Liquibase CI/CD**, and **13 automated unit & ASL tests**. |

**Core Stack:**  
`AWS Step Functions` `Amazon EMR (Spark)` `AWS Glue (Hudi)` `AWS DMS` `Amazon Redshift` `Redshift Spectrum` `Aurora PostgreSQL` `Debezium` `Apache Kafka` `AWS Lambda` `Liquibase` `CloudFormation` `BMC Control-M`

🚀 [**Explore Repository**](https://github.com/ilfijandrisno/enterprise-data-platform-modernization) ·
🧭 [**Executive Brief** *(Leaders & Recruiters)*](https://github.com/ilfijandrisno/enterprise-data-platform-modernization/blob/main/docs/architecture/executive-overview.md) ·
⚖️ [**ADR & Cost/SLA Trade-Offs** *(Architects)*](https://github.com/ilfijandrisno/enterprise-data-platform-modernization/blob/main/docs/architecture/adr-tradeoffs.md) ·
🧪 [**Reference Code & Tests** *(Engineers)*](https://github.com/ilfijandrisno/enterprise-data-platform-modernization/tree/main/src) ·
🇮🇩 [**Versi Bahasa Indonesia**](https://github.com/ilfijandrisno/enterprise-data-platform-modernization/blob/main/README.id.md)

---

## 📂 Additional Data Platform & Engineering Work

| Project | Architectural Focus & Problem Solved | Key Technologies | Repository |
| :--- | :--- | :--- | :--- |
| **Hybrid Enterprise Data Platform** | End-to-end hybrid data platform reference showcasing CDC, metadata-driven incremental ETL, AWS orchestration, IaC, CI/CD, reconciliation, and failure handling. | `Python` `SQL` `AWS` `CDC` `IaC` `CI/CD` | [View Repo →](https://github.com/ilfijandrisno/hybrid-enterprise-data-platform) |
| **FinTech Export & Reconciliation Platform** | AWS lakehouse architecture designed for high-volume financial transaction exports, multi-channel reconciliation, and auditable analytical serving. | `Python` `S3` `AWS Glue` `Redshift` `PostgreSQL` | [View Repo →](https://github.com/ilfijandrisno/fintech-export-reconciliation-platform) |
| **Enterprise FinOps Data Platform** | Medallion lakehouse platform for AWS cloud cost intelligence, combining open table formats with operational financial reporting. | `AWS` `Apache Iceberg` `Glue` `Athena` `Redshift` `Terraform` | [View Repo →](https://github.com/ilfijandrisno/enterprise-finops-data-platform) |
| **FinReg Intelligence RAG** *(Exploration)* | Independent engineering exploration into grounded retrieval-augmented generation, document processing, and evaluation for Indonesian financial regulations. | `Python` `RAG` `LLM Evaluation` `Document Pipelines` | [View Repo →](https://github.com/ilfijandrisno/finreg-intelligence-rag) |

---

## 🧭 Career Trajectory (8+ Years in Banking & Financial Services)

| Period | Role & Domain | Key Platform & Architectural Scope |
| :--- | :--- | :--- |
| **2022 – Present** | **Senior Data Engineer** · *Banking (BTPN Syariah)* | Designing and operating scalable AWS ETL/ELT & CDC platforms (`S3`, `Glue`, `Redshift`, `DMS`, `Step Functions`, `Lambda`, `Athena`, `CloudFormation`), `SSIS`, `Python`, `Tableau`, and `GitLab CI/CD`; leading R&D PoCs, technical backlogs, implementation guidelines, and Agile production reliability. |
| **2019 – 2022** | **Data Engineer (Data Platform & Integration)** · *Tier-1 Banking & Insurance (Optus Solution)* | Delivered enterprise data platform modernization for **Bank Mandiri, BRI, Bank Mandiri Taspen, and Adira Insurance**—spanning **IBM InfoSphere / DataStage (MPP)**, **Master Data Management (MDM)**, **Data Quality**, and **IBM Db2 HA/HADR** on **RHEL**. |
| **2018 – 2019** | **ETL Developer** · *Financial Services & Regulatory Reporting* | Built enterprise Data Warehouse, BI/MIS, and financial regulatory compliance reporting (**SLIK OJK**, **LHBU**) using **SSIS**, **Pentaho (PDI)**, **SQL Server**, and **PostgreSQL**. |

---

## 🏛️ Data Architecture & Engineering Expertise

| Capability Area | Core Architectural & Engineering Focus |
| :--- | :--- |
| **Data Architecture & Modernization** | Legacy-to-Cloud Migration Blueprints · Target-State Design · ADRs & Cost/SLA Trade-Offs · Medallion & Lakehouse Architecture · Dimensional Modeling |
| **Ingestion, CDC & Event Streaming** | Dual-Path CDC (AWS DMS) · Incremental Processing · PostgreSQL Logical WAL CDC (Debezium + Apache Kafka) · Multi-Source Integration |
| **Orchestration & Distributed Compute** | Metadata-Driven Control Planes (Step Functions) · Amazon EMR (Apache Spark) · AWS Glue (Hudi) · AWS Lambda · BMC Control-M Scheduling |
| **Enterprise Platforms & Resilience** | IBM InfoSphere / DataStage (MPP) · Master Data Management (MDM) · IBM Db2 HA/HADR · Red Hat Enterprise Linux (RHEL) · Regulatory Compliance (SLIK OJK / LHBU) |
| **Warehousing & Serving Tiers** | Amazon Redshift & Spectrum · Amazon Aurora PostgreSQL · SQL Server & SSIS · Analytical vs. Operational Workload Decoupling |
| **Performance, Quality & DevOps** | SQL & MPP Query Tuning · Checksum Idempotent Merges · Atomic Reconciliation · GitLab CI/CD · Azure DevOps · CloudFormation · Liquibase · Secrets Manager & KMS |

---

## 🛠️ Technology Stack

- **Core Data, Cloud & Modernization:** `Python` · `SQL` · `AWS` · `Amazon Redshift` · `Redshift Spectrum` · `Amazon Aurora PostgreSQL` · `SQL Server` · `SSIS` · `AWS DMS` · `CDC`
- **Compute, Orchestration & Streaming:** `Amazon EMR (Spark)` · `AWS Glue (Hudi)` · `AWS Step Functions` · `AWS Lambda` · `Debezium` · `Apache Kafka` · `BMC Control-M`
- **Enterprise Platforms & Resilience:** `IBM InfoSphere / DataStage (MPP)` · `Pentaho (PDI)` · `Master Data Management (MDM)` · `IBM Db2 (HADR)` · `Red Hat Enterprise Linux (RHEL)`
- **Storage, IaC & Delivery:** `Amazon S3` · `Amazon Athena` · `PostgreSQL` · `MySQL` · `GitLab CI/CD` · `Azure DevOps` · `GitHub Actions` · `CloudFormation` · `Terraform` · `Liquibase` · `Docker` · `CloudWatch` · `KMS / Secrets Manager`
- **BI & Analytics:** `Tableau`

---

## ⚙️ Architecture & Engineering Principles

- **Architecture before implementation** — Define data contracts, system boundaries, failure modes, and SLA/cost trade-offs before optimizing individual components.
- **Metadata over repetition** — Build configuration-driven control planes so onboarding new sources scales without multiplying operational debt.
- **Reliability over unnecessary complexity** — Favor designs that are observable, idempotent, recoverable, and clear to operate under production pressure.
- **Data quality & reconciliation by design** — Treat validation, MDM standards, audit logging, and row/checksum reconciliation as first-class platform components, never afterthoughts.
- **Optimize with evidence** — Ground architectural and performance decisions in execution plans, workload profiles, benchmarks, and written ADRs.

---

## 📜 Certifications & Continuous Exploration

- ☁️ **AWS Certified Data Engineer – Associate** — *In Progress*
- 📊 **Google via Coursera** — *Go Beyond the Numbers: Translate Data into Insights (2026)* · *Get Started with Python (2025)* · *Foundations of Data Science (2025)*

While **Data Engineering and Data Architecture** remain my primary specialization, I actively explore adjacent modern data technologies:

`Apache Iceberg` · `Apache Airflow` · `OpenMetadata` · `DuckDB` · `AI-Ready Data Pipelines & RAG Systems`

---

## 📄 Resume & 🤝 Let's Connect

For full professional experience, enterprise banking delivery history, and education:

📄 [**Download Senior Data Engineer Resume (PDF)**](files/Ilfi_Jandrisno_Senior_Data_Engineer_Resume.pdf)

I am open to conversations and opportunities around:

- **Senior Data Engineering & Data Architecture**
- **Legacy-to-Cloud Data Platform Modernization (AWS)**
- **Enterprise CDC, Lakehouse & Event-Driven Data Systems**
- **Data Quality, MDM, Reconciliation & Platform Governance**

💼 [LinkedIn](https://www.linkedin.com/in/ilfijandrisno/) · 🌐 [Portfolio](https://ilfijandrisno.github.io/) · 🐙 [GitHub](https://github.com/ilfijandrisno)

---

<div align="center">

**Architecture → Platforms → Reliable Data**

</div>
