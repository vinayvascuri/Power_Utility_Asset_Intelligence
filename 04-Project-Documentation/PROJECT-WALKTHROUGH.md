
# Project Implementation Walkthrough

## 1. Business Problem

Power plants generate large volumes of operational and maintenance data. However, telemetry, equipment information, failure records and maintenance work orders may exist in separate systems.

The objective of this prototype is to bring these datasets together to provide asset reliability insights.

## 2. Project Scope

- 2 illustrative thermal power plants
- 750 MW combined installed capacity
- 8 critical assets
- 5,760 hourly telemetry records
- 8 failure events
- 16 maintenance work orders
- 12 anomaly scenario metadata records
- 30 days of synthetic data

## 3. Data Engineering

Implemented three Microsoft Fabric notebooks:

- Bronze: Ingested six CSV source datasets into Delta tables.
- Silver: Standardized timestamps, converted data types and performed data-quality checks.
- Gold: Created three dimensions and four fact tables using a fact constellation model.

## 4. Analytics and Reporting

Created a Direct Lake semantic model with DAX measures for:

- Total assets and telemetry records
- Total failures and downtime
- MTTR
- MTBF
- Availability percentage
- Maintenance work order analysis

Developed a Power BI dashboard for asset reliability, failure analysis, downtime and maintenance insights.

## 5. Business Value

The prototype demonstrates how operational and maintenance data can be consolidated to support:

- Asset performance monitoring
- Reliability analysis
- Maintenance planning
- Failure and downtime visibility
- Data-driven operational decisions

## 6. Future Enhancements

- Live SCADA and historian connectivity
- SAP PM integration
- Predictive maintenance using machine learning
- Real-time anomaly detection
- Enterprise governance and security

**Important:** All source data is synthetic and illustrative. MTBF and availability calculations use simplified assumptions and are not engineering-certified reliability metrics.
