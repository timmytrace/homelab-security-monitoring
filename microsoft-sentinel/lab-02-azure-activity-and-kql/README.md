# Lab 02 — Azure Activity Integration, KQL and Event Correlation

**Status:** Completed for connector validation and foundational KQL; **detection-rule testing pending**  
**Observed sample:** December 30, 2026 (UTC)  
**Workspace:** `law-soc-homelab` in `rg-soc-homelab`

## Objective

Ingest administrative activity from the authorized Azure subscription, verify Log Analytics ingestion, and investigate events with KQL: projection, filtering, sorting, aggregation, relative time and correlation.

## 1. Connector and diagnostic configuration

1. Installed the **Azure Activity** solution from the Microsoft Sentinel Content hub (observed solution version **3.2.2**).
2. Opened the **Azure Activity** data connector (observed connector version **2.0.0**).
3. Followed the connector's **diagnostic settings / Azure Policy** deployment path rather than an older legacy connection approach.
4. In the policy assignment wizard, corrected an initial resource-group scope to the **Azure for Students subscription** scope. Set **remediation: Yes**, with a managed identity and destination workspace `law-soc-homelab`.
5. Assigned the built-in policy **Configure Azure Activity logs to stream to specified Log Analytics workspace**.
6. Verified successful assignment and remediation progression from **Evaluating** to **Complete**.
7. In Azure Monitor → **Activity log** → **Export Activity Logs**, verified subscription diagnostic setting `subscriptionToLa` exporting to `law-soc-homelab`.

**Important:** The diagnostic setting is already in place. Do not create a duplicate exporter merely because a portal pane shows a different connector count. Other connectors shown under “all workspaces” do not establish that they are yours.

## 2. Prove data ingestion

In Azure portal → Log Analytics workspaces → `law-soc-homelab` → Logs, KQL mode:

```kusto
AzureActivity
| take 10
```

The query returned **four** AzureActivity records. The following values were verified in the December 30, 2026 sample:

| TimeGenerated (UTC) | OperationNameValue | ActivityStatusValue |
| --- | --- | --- |
| 16:40:08.920 | `MICROSOFT.AUTHORIZATION/POLICIES/DEPLOYIFNOTEXISTS/ACTION` | Success |
| 16:36:09.204 | `MICROSOFT.RESOURCES/DEPLOYMENTS/WRITE` | Success |
| 16:36:08.924 | `MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/WRITE` | Success |
| 16:36:06.112 | `MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/WRITE` | Start |

These events are consistent with the known Azure Policy remediation and diagnostic setup. **No unauthorized activity was established.** A Start and several Success records can relate to one correlated administrative workflow; do not count them as four independent changes.

## 3. KQL progression

All runnable exercises are collected in [`../queries/azure-activity.kql`](../queries/azure-activity.kql).

| Operator / concept | What was practiced | Example |
| --- | --- | --- |
| `take` | Sample raw rows | `AzureActivity \| take 10` |
| `project` | Select useful fields | `project TimeGenerated, OperationNameValue, ActivityStatusValue` |
| `where` | Match `Success` or `Start` | `where ActivityStatusValue == "Start"` |
| `order by` | Sort by timestamp or count | `order by TimeGenerated desc` |
| `count` | Count all rows | `\| count` |
| `summarize` | Group counts by status or operation | `summarize TotalEvents = count() by ActivityStatusValue` |
| `ago()` | Relative lookback | `where TimeGenerated >= ago(7d)` |
| `join kind=inner` | Correlate records sharing a `CorrelationId` | Self-join on `CorrelationId` |
| Column aliases | Name investigation output columns | `StartedOperation = OperationNameValue` |

### Learning from query mistakes

- **Exact string matching matters.** The correct status in the sample was `"Success"`, not `"Successful"`. `==` is case-sensitive; `=~` is a case-insensitive equality operator.
- **`count` changes the shape of the data.** A standalone `| count` produces a count result, so later `where ActivityStatusValue ...` cannot use the original event column. Filter and group **before** a terminal count, or use `summarize count() by ...`.
- **A grouped query cannot sort by a discarded field.** After `summarize ... by OperationNameValue`, `TimeGenerated` is not available unless it was included in the grouping or aggregated. Sort by `TotalEvents` or an existing output column instead.
- **Portal time picker affects results.** The join returned zero records with a Last 24 hours time picker because the original events occurred December 30. Switching to **Last 7 days** restored the three correlated rows (at the time of testing). Explicit `ago()` filters and the portal time range both matter.

## 4. Verified event correlation

```kusto
AzureActivity
| where ActivityStatusValue == "Start"
| join kind=inner (
    AzureActivity
    | where ActivityStatusValue == "Success"
) on CorrelationId
| project TimeGenerated,
    StartedOperation = OperationNameValue,
    StartedStatus = ActivityStatusValue,
    SuccessfulOperation = OperationNameValue1,
    SuccessfulStatus = ActivityStatusValue1,
    CorrelationId
```

The preceding query was independently written during the learning exercise. The immediately prior self-join, using the same `CorrelationId` logic, was **verified returning three rows** after switching to Last 7 days. The final alias-only revision was **reviewed syntactically**; a separate post-alias screenshot/result was not provided.

### Observed relationship

The single `MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/WRITE` **Start** row at **16:36:06.112 UTC** joined to three **Success** rows sharing its `CorrelationId`:

1. `MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/WRITE`
2. `MICROSOFT.RESOURCES/DEPLOYMENTS/WRITE`
3. `MICROSOFT.AUTHORIZATION/POLICIES/DEPLOYIFNOTEXISTS/ACTION`

This demonstrates a **one-to-many join**, not three independent starting events. Shared correlation IDs are useful investigative pivots, but alone do not prove cause and effect or malicious intent. The results match the lab's authorized policy-remediation workflow.

## 5. Analyst interpretation

**Classification:** Observed true administrative telemetry; **benign / authorized lab activity** based on the known setup workflow.  
**Confidence boundary:** We observed event fields, statuses and correlation results, but did not independently prove each backend service's causal chain or perform a security alert investigation. No compromise or attack was identified.

## 6. Evidence and next steps

Seven redacted screenshots from the original exercise have now been uploaded **directly into this Lab 02 directory**, not a separate `screenshots/` folder. They were provided by the user and are presented below in workflow order. The uploaded files are:

| Screenshot | Evidence |
| --- | --- |
| `lab02-01-diagnostic-settings.png` | Subscription-to-Log-Analytics diagnostic export |
| `lab02-02-ingestion-four-events.png` | AzureActivity sample showing ingested events |
| `lab02-03-sorting-events.png` | Project and time sorting |
| `lab02-04-correlation-initial.png` | Initial join/correlation results |
| `lab02-05-correlation-three-rows.png` | Three-row correlated workflow |
| `lab02-06-time-picker-no-results.png` | Empty results with a restrictive time range |
| `lab02-07-policy-assignment.png` | Azure Policy assignment configuration |

### Visual evidence

**Diagnostic export**

![Subscription diagnostic settings export](lab02-01-diagnostic-settings.png)

**AzureActivity ingestion — four historical records**

![Azure Activity KQL ingestion verification](lab02-02-ingestion-four-events.png)

**KQL filtering and time sorting**

![AzureActivity sorting query](lab02-03-sorting-events.png)

**Initial correlation**

![AzureActivity initial correlation query](lab02-04-correlation-initial.png)

**Three correlated rows**

![AzureActivity correlated event results](lab02-05-correlation-three-rows.png)

**Troubleshooting the portal time range**

![No results with restricted time picker](lab02-06-time-picker-no-results.png)

**Azure Policy assignment**

![Azure Activity policy assignment](lab02-07-policy-assignment.png)

The screenshots document historical portal states; they do not establish live activity. The final alias-only query was reviewed syntactically but was not independently verified in a screenshot.



Before committing screenshots to a public repository, redact:
- Azure account or school email, tenant ID, subscription ID and sensitive portal URL parameters.
- Caller identity, public client IP and identifiable resource values.
- Secrets and keys (never include them at all).
- Correlation IDs where they reveal unnecessarily specific operational metadata.

### Next lab (not yet completed)

- Create a harmless **tag change** on an authorized lab resource group.
- Verify the resulting `AzureActivity` operation and field values.
- Develop, test and tune a KQL detection query based on **observed** records.
- Create a Sentinel analytics rule only after understanding costs, query behavior and scope.
- Generate an alert/incident if supported by the workspace, investigate and document its classification.

**No analytics rule, controlled resource change, security alert, or Sentinel incident is claimed in this document.**
