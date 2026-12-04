# Space Usage Guide

Use `teable usage` for plan entitlements, quota/credit questions, or diagnosing a capacity-related failure. Select a Project in the intended space: the result describes the **whole space**, not just that Project. Use `record count/stats` for table-level data summaries instead.

## Interpret before recommending action

| Pitfall | Decision |
|---------|----------|
| Missing current usage or purchased add-ons | `usage`, `addOn`, and `credit.addOns` are space-owner-only; absence is not zero. Ask an owner for a full capacity assessment |
| Comparing only the plan limit | For rows, attachment bytes, and automation runs, effective capacity is `limit + addOn`; `-1` is unlimited, not a negative balance |
| Treating every limit as a numeric quota | Boolean limits indicate whether a feature is included |
| Row/storage totals disagree with recent edits | `usage.numRows` and `usage.attachmentSize` are cached and may lag; do not delete more data merely because the counters have not changed |
| Double-counting purchased credits | `credit` already includes the entries in `credit.addOns` |
| Comparing different time windows | Credits and automation/system-email run usage cover UTC `[periodStart, periodEnd)`; preserve that window in summaries |

Rows are counted across every table in the space; attachment limits are bytes. Automation runs and system emails are monthly quotas; revision-history and trash-read limits are retention days. Distinguish exhausted capacity from an excluded feature before suggesting an upgrade or cleanup. Reading usage does not authorize purchases or destructive cleanup.
