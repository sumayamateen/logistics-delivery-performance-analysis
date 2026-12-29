<p align="center">
  <b style="font-size:2em;">Logistics Delivery Performance Analysis</b><br>
  <b style="font-size:1.2em;">Can FlowRoute Trust Its Numbers?</b>
</p>

**PostgreSQL · Excel · Power BI** | Business simulation by DataSimHQ | 1.8M shipments · 8 hubs in Nigeria · 2020–2024

![Raw vs corrected KPIs](PowerBI_Screenshot_06_kpis_analysis.png)

## Business problem
Operations and finance leaders needed to know whether rising complaints came from a weak hub, real delivery failures, financial leakage or bad reporting.

## Key findings
- **No hub stands out.** Delivery rates range only from 71.90% to 72.08%, and complaints from 35.7 to 36.5 per 1,000 shipments.
- **Failures are real.** An attempt-count defect (3,447 records) moves the failure rate only from 9.99% to 9.80%.
- **Weight under-declaration is widespread.** 323,752 shipments exceed declared weight by more than 20%, an estimated ₦760.9M in unbilled fees (₦152.25M in the latest 12 months). Business and individual senders do it at about the same rate (20.66% vs 20.72%).
- **Recorded COD was overstated by ₦313.9M.** 62,254 non-COD shipments carried a COD amount.
- **Delivery time is 61.90 hours** (median 61.86), after excluding 12,335 delivered records timestamped before pickup.

| Metric | System figure | Adjusted | Rule applied |
|---|---:|---:|---|
| Failure rate | 9.99% | 9.80% | Over-cap failures removed from the failed count |
| Weight shortfall | ₦1.02bn | ₦760.9M | Only differences above 20% |
| Recorded COD | ₦54.61bn | ₦54.30bn | COD-method shipments only |
| Avg delivery time | 61.29 hrs | 61.90 hrs | Negative durations removed |

**₦54.30bn is recorded COD, not cash outstanding:**

| Shipment status | Recorded COD |
|---|---:|
| Delivered | ₦39.09bn |
| Still open | ₦8.16bn |
| Failed or returned | ₦6.51bn |
| Cancelled | ₦0.54bn |

## Recommendations
1. Reconcile delivered COD against cash receipts and report only unremitted cash as exposure.
2. Investigate why deliveries fail across the network, not at one hub.
3. Verify weight at intake and adjust fees automatically.
4. Block COD amounts on non-COD shipments.
5. Validate attempt counts and timestamps when they are entered.

## Data grain
| Table | One row is |
|---|---|
| `shipments` | one shipment |
| `complaints` | one complaint, linked to a shipment |
| `payments` | one payment record |
| `hubs` | one hub |

## Validation and limitations
- Headline figures come from SQL on the full tables (`sql/06_executive_summary.sql`).
- The Excel workbooks use shorter windows (12 or 24 months) or extracts, so several of their totals differ from the figures above.
- The 20% weight threshold and the failure-rate adjustment are my assumptions. Estimated fees are not collected revenue.
- The cause of delivery failures has not been established.
- Data is simulated. The database is not included.

## Repository structure
```
sql/        six PostgreSQL scripts, numbered by business question
excel/      six audit workbooks
powerbi/    dashboard export (PDF)
reports/    business insights and recommendations
images/     dashboard and workbook screenshots
```

## Dashboard

### **Complaint Volume**
![Complaint volume](PowerBI_Screenshot_01_complaint_volume.png)

### **Delivery Failure Rate**
![Delivery failure rate](PowerBI_Screenshot_02_delivery_failure_rate.png)

### **Weight Shortfall**
![Weight shortfall](PowerBI_Screenshot_03_recoverable_revenue.png)

### **COD Audit**
![COD audit](PowerBI_Screenshot_04_cash_on_delivery_audit.png)

### **Delivery Time**
![Delivery time](PowerBI_Screenshot_05_service_time_audit.png)

[Full report](bussiness_insights_&_recommendations.pdf) · [Dashboard PDF](PowerBI_flowroute_logistics_analysis.pdf)
