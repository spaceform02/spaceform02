<!-- Optional: Upload your custom banner image to this repo and uncomment the line below -->
<!-- <p align="center"><img src="./banner.png" alt="Babatunde Olawale John - Data Engineer" width="100%"/></p> -->

<h2 align="center">Data Engineer | Cloud Data Platforms | Mobility Analytics</h2>

<p align="center">
  I build cloud data infrastructure, idempotent data pipelines, dimensional warehouses, and geospatial analytics platforms that turn raw operational data into tested, analytics-ready products.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/babatundeolawalejohn/">
    <img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge" alt="LinkedIn" />
  </a>
  <a href="mailto:johnbabatunde1994@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-JOHNBABATUNDE1994%40GMAIL.COM-333333?style=for-the-badge" alt="Email" />
  </a>
</p>

<p align="center"><strong>Salzburg, Austria</strong></p>

---


## Selected Project
### 🚎 Real-Time Geospatial Data Pipeline for Trolleybus Reliability (MSc Thesis – Proposed)

**Real-Time Mobility & Spatiotemporal Analytics Platform**

`Python` `Apache Airflow` `AWS S3` `dbt` `PostGIS` `PySpark` `Apache Sedona` `Docker`

- **The Problem:** Public transport delays rarely stay isolated, a small 3–5 minute bus delay often cascades into missed bus or rail connections and lost commuter time, yet raw live transit feeds are noisy, unarchived, and disconnected from static timetables, road-network and environmental context.
- **The Solution:** Designing an automated, unified, fault-tolerant geospatial data pipeline that ingests and integrates four data sources: live GTFS-RT telemetry, static GTFS timetables, OpenStreetMap road/pedestrian networks, and weather/roadworks data—into a clean, tested PostGIS database.
- - **Method:**
  - **Ingestion & Archiving:** Poll live GTFS-RT Protobuf streams alongside static GTFS timetables, OpenStreetMap road/pedestrian networks, and weather/roadworks feeds via Airflow, landing immutable, partitioned raw snapshots in AWS S3.
  - **Cleaning & Spatial Modeling:** Deduplicate overlapping live vehicle updates and join actual vs. scheduled arrivals using Apache Sedona and PostGIS; map-match vehicle trajectories to road segments and calculate realistic platform-to-platform walking times using the OSM pedestrian graph.
  - **Spatial Analytics & Simulation:** Build Gold-layer delay and transfer-reliability tables to compute street-level delay hotspots, accessibility shrinkage, and counterfactual holding/recovery scenarios.
- **Core Insights Delivered:**
  - Pinpointing street-level bottlenecks along trolleybus corridors by map-matching live arrivals against static schedules
  - Correlating delays with peak/off-peak periods, weather, roadworks, and traffic conditions
  - Quantifying how delays shrink real-time passenger accessibility and reachable service areas
- **Operational Value for Transport Operators (e.g., Salzburg AG, ÖBB):** Provides the clean data foundation to evaluate targeted 1–2 minute connection holds (*Anschlusssicherung*) at major hubs without triggering downstream bus bunching, and to power proactive real-time recovery routing when a connection is at risk.

---

### 🍔 Food Delivery Data Platform (CDEBite) -- Ongoing

**Cloud Batch & Dimensional Data Platform**

`AWS S3` `Terraform` `Apache Airflow` `dbt` `Docker` `GitHub Actions`

An end-to-end, idempotent cloud data platform built to unify multi-source delivery operations and surface margin, delay, and retention metrics.

- **The Problem:** Operational systems, partner contracts, and manual spreadsheets evolved independently without unified modeling or governance, leaving leadership with blind spots across order profitability, delivery delays, promo ROI, and reconciliation discrepancies caused by duplicate GPS/payment retries and late-arriving data.
- **Method:**
  - **Infrastructure & CI/CD:** Provisioned AWS S3 and cloud resources with Terraform and containerized services with Docker, automating builds, tests, and deployments via GitHub Actions.
  - **Idempotent Ingestion:** Built Airflow pipelines ingesting 12 entities across 3 sources with partition-aware loads, composite-key deduplication for GPS and payment retries, late-arriving data handling, and automated failure alerts.
  - **Dimensional Modeling:** Transformed raw layers into tested staging and star-schema marts in dbt, incorporating SCD Type 2 logic for changing restaurant commission rates and courier bonus structures.
- **Core Insights Delivered:**
  - **Order Profitability:** Accurate net contribution margin per order across payment retries, promo discounts, changing restaurant commissions, courier bonuses, and support refunds.
  - **Delivery Delay Attribution:** Isolates restaurant prep times vs. courier transit delays, shift coverage gaps, and peak-hour congestion across 4 cities and cuisines.
  - **Marketing & Funnel Performance:** Separates promo codes driving repeat orders from one-time discount usage and pinpoints app-to-checkout drop-offs.
**Repository:** [Food Delivery Data Platform](https://github.com/spaceform02/food_delivery_data_platform)

---

### 📊 Cross-Platform Marketing Data Platform

**Automated Lakehouse ELT Pipeline**

`Databricks` `dbt` `Apache Airflow` `Elementary` `Docker` `GitHub Actions`

- **The Problem:** Marketing performance data was scattered across ad platforms and compiled via manual Excel exports, causing duplicate daily records, mismatched currencies and country codes, late-arriving attribution shifts, and inconsistent KPI definitions across teams.
- **Method:**
  - **Automated Ingestion & Orchestration:** Replaced manual spreadsheet exports with scheduled Airflow pipelines landing cross-platform ad data into Databricks, deduplicating daily runs on composite keys.
  - **Incremental Transformation:** Built modular dbt models using a 3-day rolling lookback window to capture late-arriving attribution updates, while standardizing currencies and country codes across channels.
  - **Observability & CI/CD:** Containerized workflows with Docker, automated deployments via GitHub Actions, and integrated Elementary freshness and data-quality checks.
- **Core Insights Delivered:**
  - **Unified Cross-Channel KPIs:** Pre-calculated, consistent spend, CTR, CPC, and CPM metrics ready for self-service Power BI dashboards and SQL analysis.
  - **Reliable Attribution Reporting:** Eliminated manual reporting lag and currency mismatches so marketing teams can compare campaign ROI accurately across regions.

**Repository:** [Cross-Platform Marketing Data Platform](https://github.com/spaceform02/marketing_advertisement)

---

### 🧾 E-Commerce Revenue Reconciliation Pipeline (Lumen & Loom)

**Financial Data Quality & Reconciliation Platform**

`dbt` `Snowflake` `SQL` `Power BI`

- **The Problem:** Finance and Operations reported a persistent 8–12% monthly revenue discrepancy due to disconnected order, fulfillment, and payment records—creating reporting friction and hiding revenue leakage.
- **Method:**
  - **Single-Source-of-Truth Modeling:** Built a structured dbt and Snowflake transformation layer unifying order, payment, fulfillment, and refund tables into governed financial marts.
  - **Reconciliation Bridge:** Engineered SQL reconciliation logic that explicitly maps and quantifies variance drivers between operational order totals and recognized financial revenue.
  - **Automated Data Contracts:** Enforced reconciliation integrity and balance checks with automated dbt tests on every run before metrics reach Power BI.
- **Core Insights Delivered:**
  - **Variance Resolution:** Eliminated the 8–12% monthly reporting gap between Finance and Operations with full auditability.
  - **Leakage & Liability Detection:** Isolated exact euro/dollar impacts from delivery timing gaps, duplicate payment liabilities, and unrefunded cancellation leakage.

**Repository:** [Lumen & Loom Reconciliation Pipeline](https://github.com/spaceform02/Lumen_loom_ecommerce_project)

---

## Engineering Toolkit

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, SQL, Shell |
| **Warehouses & Databases** | Databricks, Snowflake, PostGIS, PostgreSQL |
| **Orchestration & Processing** | Apache Airflow, dbt, Apache Spark, Apache Sedona, Apache Kafka, Airbyte |
| **Data Quality & Observability** | dbt tests, Elementary |
| **Cloud & DevOps** | AWS (EC2, S3, IAM, Athena), Docker, Terraform (IaC), GitHub Actions |
| **Engineering Practices** | SCD Type 1 & 2, CDC, Medallion Architecture, Dimensional Modeling, CI/CD |
| **GIS & Reporting** | QGIS, Power BI, ArcGIS Dashboards |

---

## Geospatial & Data Operations Background

My primary focus is Data Engineering, and my background in **Applied Geoinformatics (MSc, University of Salzburg)** and **Urban and Regional Planning (BTech)** helps me design data systems grounded in real-world spatial and operational constraints.

- **FTTH Network Migration (GIS Ltd / ipNX):** Migrated unscaled, non-georeferenced CAD fibre plans, Excel manhole coordinate sheets, and 10,000+ geocoded addresses into a unified, scaled GIS network model in QGIS and LibreCAD.
- **Clinical Data Quality Leadership (54gene):** Led a team of 4 cleaning and deduplicating 50,000+ diagnostic records and delivering daily/weekly operational manifests.

---

## Engineering Principles

- **Defensive Engineering:** I anticipate data and pipeline failures early and guard against them upstream before bad inputs, duplicates, can break downstream models or reports.
- **Separation of Concerns:** I keep ingestion, transformation, orchestration, infrastructure, and analytics layers cleanly decoupled so each component stays modular, maintainable, and easy to change independently.
- **Production-Grade Discipline:** Every workflow is built to production standards: idempotent pipelines, automated testing, and reliable retry mechanisms rather than quick, one-off scripts.
- **Reproducible, Cost-Conscious Infrastructure:** I rely on open-source tooling, containerization, and Infrastructure as Code to deliver reproducible systems that run reliably at close to zero cost.

---

<h3 align="center">Let's connect</h3>

<p align="center">
  🔗 <a href="https://www.linkedin.com/in/babatundeolawalejohn/">LinkedIn</a><br/>
  📧 <a href="mailto:johnbabatunde1994@gmail.com">johnbabatunde1994@gmail.com</a>
</p>

<p align="center">
  <strong>Currently open to Data Engineering & Mobility Analytics roles and MSc thesis opportunities in the DACH region.</strong>
</p>
