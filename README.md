# Release Monitoring Dashboard Update (BOT-1189)

Updated Grafana JSON for the [Release Monitoring](https://grafana.monitoring.metabase.com/d/release-monitoring-v1/release-monitoring) dashboard.

## What changed

### New variables
- **Upgrade Day** (`cohort_day`) — dropdown of days instances were upgraded to the selected release, sourced from Harbormaster Postgres
- **Cohort Instances** (`cohort_ns`) — multi-select of instance namespaces for the selected day, used to filter Prometheus/Loki queries

### Updated panel queries
Added `namespace=~"$cohort_ns"` to all Prometheus metric selectors and the Loki error log query.

### Filter coverage documentation
Every panel description now clearly indicates whether it responds to the cohort filter:
- ✅ Most Prometheus panels: fully filtered by cohort + version
- ✅ Error Log Count: filtered by cohort (namespace) but NOT by version (Loki has no app_version label)
- ⚠️ AppDb Deadlock: NOT filtered (CloudWatch log groups don't map to k8s namespaces)
- ⚠️ Heap OOM by Version: NOT filtered by cohort (recording rule with complex cross-source joins)
- ⚠️ Instance Health by Upgrade Day: NOT filtered (queries HM directly, always shows all days)

A new text card in the Error Rates section summarizes this.

## How to apply

1. Open the dashboard: https://grafana.monitoring.metabase.com/d/release-monitoring-v1
2. Go to **Dashboard Settings** (gear icon) → **JSON Model**
3. Select all → paste the contents of `release-monitoring-v1.json`
4. Click **Save changes**
5. Use this save message:
   > Add cohort filtering by upgrade day (BOT-1189). Two new variables (cohort_day, cohort_ns) sourced from Harbormaster Postgres. Panels that can't be filtered are clearly documented.

## Rollback

Grafana keeps version history. Go to Dashboard Settings → Versions → select version 22 → Restore.
