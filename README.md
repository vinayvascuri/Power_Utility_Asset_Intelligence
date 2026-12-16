# Power & Utility Asset Intelligence Platform

### An End-to-End Digital Transformation Project Using Microsoft Fabric

[![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-Data%20Platform-blueviolet)](https://www.microsoft.com/en-us/microsoft-fabric)
[![PySpark](https://img.shields.io/badge/PySpark-Data%20Engineering-orange)](https://spark.apache.org/docs/latest/api/python/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-yellow)](https://powerbi.microsoft.com/)
[![Delta Lake](https://img.shields.io/badge/Delta%20Lake-Storage-blue)](https://delta.io/)

## 1. Project Overview

The Power & Utility Asset Intelligence Platform is an end-to-end digital transformation prototype developed using Microsoft Fabric to demonstrate how operational data from power generation facilities can be transformed into actionable engineering and business insights.

Power plants generate large volumes of operational data through SCADA systems, equipment historians, asset management systems and maintenance applications. These datasets are often distributed across different systems, making it difficult for engineering and maintenance teams to obtain a consolidated view of equipment health and reliability.

This project addresses that challenge by integrating synthetic SCADA telemetry, equipment master data, historical failure events and maintenance work orders into a unified Lakehouse architecture.

The solution implements a Medallion architecture using Bronze, Silver and Gold layers, with PySpark transformations, Delta Lake storage, a Direct Lake semantic model and interactive Power BI reporting.

## 2. Business Objectives

- Consolidate operational and maintenance data from multiple sources.
- Establish a unified analytical foundation for power plant assets.
- Monitor equipment health using operational telemetry.
- Analyze equipment failures and downtime.
- Calculate reliability indicators such as MTBF and MTTR.
- Evaluate preventive and corrective maintenance performance.
- Provide engineering and management teams with interactive asset intelligence dashboards.

## 3. Project Scope and Synthetic Dataset

The prototype represents two thermal power plants with a combined illustrative installed capacity of 750 MW.

| Parameter | Project Scope |
|---|---:|
| Power plants | 2 |
| Plant capacities | 250 MW and 500 MW |
| Critical equipment assets | 8 |
| Telemetry records | 5,760 |
| Failure events | 8 |
| Maintenance work orders | 16 |
| Anomaly scenario records | 12 |
| Observation period | 30 days |

### Equipment Covered

- Boiler Feedwater Pump (BFP)
- Induced Draft Fan (IDF)
- Generator Step-Up Transformer (GSU)
- Turbine Generator (TG)

### Source Datasets

1. `plant_master.csv`
2. `asset_master.csv`
3. `scada_telemetry.csv`
4. `failure_events.csv`
5. `maintenance_work_orders.csv`
6. `anomaly_scenarios.csv`

All datasets are synthetic and created for demonstration and portfolio purposes. They do not represent actual plant operating records.

## 4. Solution Architecture

The project follows the Microsoft Fabric Medallion architecture.

### Bronze Layer – Raw Data Ingestion

- Ingested six source datasets into Microsoft Fabric Lakehouse.
- Created Bronze Delta tables using PySpark.
- Preserved the original source data for downstream processing.

### Silver Layer – Data Cleansing and Transformation

- Standardized timestamps and data types.
- Converted numeric fields into appropriate data types.
- Performed duplicate checks and data-quality validation.
- Handled missing and non-applicable measurements.
- Prepared standardized datasets for analytical modeling.

### Gold Layer – Business-Ready Data Modeling

Created a dimensional Fact Constellation model consisting of:

**Dimension tables**
- `dim_plant`
- `dim_asset`
- `dim_date`

**Fact tables**
- `fact_telemetry`
- `fact_failure`
- `fact_work_order`
- `fact_anomaly`

The shared dimensions support consistent analysis across telemetry, failure, maintenance and anomaly scenario datasets.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Fabric | Unified analytics platform |
| Fabric Lakehouse | Centralized data storage |
| PySpark | Data engineering and transformations |
| Delta Lake | Transactional analytical storage |
| Fabric Notebooks | Data ingestion and processing |
| Direct Lake | Semantic model connectivity |
| Power BI | Interactive dashboards and reporting |
| DAX | Reliability KPI calculations |
| GitHub | Source control and project documentation |

## 6. Reliability Analytics and KPIs

The platform demonstrates several asset reliability indicators.

| KPI | Description |
|---|---|
| MTBF | Mean Time Between Failures |
| MTTR | Mean Time to Repair |
| Availability | Estimated equipment availability |
| Total Failures | Recorded failure events |
| Total Downtime | Cumulative recorded downtime |
| Preventive Maintenance % | Preventive work orders as a share of total work orders |

Illustrative fleet-level results from the synthetic dataset:

- MTTR: 5.38 hours
- Estimated MTBF: 714.63 hours
- Estimated availability: 99.25%
- Preventive maintenance work orders: 50%

These are simplified prototype calculations based on the assumed observation period and recorded downtime. They are not validated operational reliability measurements.

## 7. Power BI Dashboard

The interactive dashboard provides:

- Plant-level filtering.
- Asset reliability and risk register.
- Failure analysis by equipment.
- Downtime analysis by asset.
- Average vibration trend monitoring.
- Preventive versus corrective maintenance analysis.
- Reliability KPI cards.

## 8. Implementation Status

**Implemented**
- Synthetic source datasets.
- Bronze, Silver and Gold Lakehouse layers.
- PySpark ingestion and transformation notebooks.
- Dimensional data model.
- Direct Lake semantic model.
- DAX reliability measures.
- Interactive Power BI dashboard.

**Proposed Future Enhancements**
- Live SCADA and historian integration.
- SAP PM or enterprise asset management integration.
- Real-time telemetry ingestion.
- Machine-learning-based anomaly detection.
- Predictive maintenance models.
- Automated equipment risk scoring.
- Enterprise data governance and security implementation.

These future capabilities are architectural extensions and have not been implemented in the current prototype.

## 9. Project Value

This project demonstrates how operational technology data and enterprise analytics can be brought together to support:

- Improved equipment health visibility.
- Data-driven maintenance planning.
- Equipment failure and downtime analysis.
- Reliability-centered maintenance initiatives.
- A foundation for predictive maintenance.
- Better engineering and management decision-making.

## 10. Author's Perspective

This project combines power plant engineering domain knowledge with modern cloud data engineering and analytics.

The objective is to demonstrate how digital transformation can bridge operational technology (OT) and information technology (IT), helping power generation organizations move from disconnected operational data toward integrated, data-driven asset management.

---

**Project:** Power & Utility Asset Intelligence Platform  
**Platform:** Microsoft Fabric  
**Focus:** Energy & Utilities | Digital Transformation | Data Engineering | Asset Reliability Analytics

What we have achieved
- Bronze: Raw CSV data ingested into Delta tables.
- Silver: Data types standardized, timestamps converted, numeric fields cast, and datasets prepared for analytics.
- Next: Gold layer — business-ready data models, relationships, KPIs, and asset intelligence.
