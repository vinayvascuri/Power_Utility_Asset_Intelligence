

# Data Dictionary

## Source Datasets

| Dataset | Purpose |
|---|---|
| plant_master.csv | Power plant reference information |
| asset_master.csv | Equipment and asset characteristics |
| scada_telemetry.csv | Hourly operational measurements |
| failure_events.csv | Equipment failure records |
| maintenance_work_orders.csv | Preventive and corrective maintenance |
| anomaly_scenarios.csv | Synthetic anomaly scenario metadata |

## Gold Layer Tables

| Table | Type | Purpose |
|---|---|---|
| dim_plant | Dimension | Plant reference attributes |
| dim_asset | Dimension | Equipment reference attributes |
| dim_date | Dimension | Calendar attributes |
| fact_telemetry | Fact | Operational measurements |
| fact_failure | Fact | Failure and downtime records |
| fact_work_order | Fact | Maintenance activities |
| fact_anomaly | Fact | Anomaly scenario records |

## Key Reliability KPIs

- MTTR: Average recorded downtime per failure.
- MTBF: Simplified estimate of operating hours between failures.
- Availability: Simplified percentage of observed time excluding recorded downtime.

**Note:** KPI calculations are illustrative and use simplified assumptions. All datasets are synthetic.
