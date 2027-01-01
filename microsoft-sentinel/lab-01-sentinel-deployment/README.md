# Lab 01 — Deploy Microsoft Sentinel with Log Analytics

**Status:** Completed and verified in the Azure portal (December 2026)  
**Platform:** Azure for Students subscription (school-associated)  
**Workspace:** `law-soc-homelab`  
**Resource group:** `rg-soc-homelab`  
**Region:** Germany West Central

## Objective

Deploy a cost-conscious Log Analytics workspace and enable Microsoft Sentinel for subsequent Azure administrative audit monitoring and KQL exercises.

## Deployment workflow

1. Confirmed access to the Azure for Students subscription and selected the authorized lab scope.
2. Created resource group `rg-soc-homelab`.
3. Attempted workspace deployment and encountered **`RequestDisallowedByAzure`** because an Azure Policy restricted allowed regions.
4. Reviewed the effective policy's allowed regions. The observed list was:
   ```json
   ["germanywestcentral", "brazilsouth", "spaincentral", "austriaeast", "denmarkeast"]
   ```
5. Retried deployment in **Germany West Central** instead of attempting to bypass or modify the policy.
6. Verified that Log Analytics workspace `law-soc-homelab` was active.
7. Enabled Microsoft Sentinel on the workspace. The portal redirected to the Microsoft Defender experience, and the workspace appeared connected.

## Costs and safety controls recorded during setup

- The Sentinel portal showed a trial beginning **December 30, 2026**, ending **January 30, 2027 at 23:59:59 UTC**, with up to **10 GB/day** free across the displayed Sentinel/Log Analytics trial allowance. These were **portal observations**, not a guarantee of future billing or eligibility.
- Workspace daily cap set to **0.100 GB/day** (reset observed at **20:00 UTC**). Daily caps are not exact spend ceilings and do not cover every possible Azure charge.
- The pricing screen at the time displayed **US$2.99/GB Analytics Logs**, **US$0.65/GB Basic**, and **US$0.07/GB Auxiliary/Lake**. These are historical observations, **not current price quotes**.
- Remaining Azure for Students credit and budget alerts were **not verified** in this exercise. Confirm them before introducing new billable data sources.

## Troubleshooting record

| Symptom | Investigation | Resolution |
| --- | --- | --- |
| `RequestDisallowedByAzure` during workspace creation | Reviewed Azure Policy allowed-location restriction | Selected the allowed `germanywestcentral` region |
| Microsoft Sentinel opened in Microsoft Defender portal | Confirmed workspace appeared connected | Treated redirect as portal experience, not a deployment failure |

## Verification and outcome

- `rg-soc-homelab` existed.
- `law-soc-homelab` was active in Germany West Central.
- Microsoft Sentinel was enabled for the workspace.
- Ingestion was **not assumed from workspace creation**; it was separately validated in [Lab 02](../lab-02-azure-activity-and-kql/README.md).

## Security and documentation notes

This lab uses an authorized educational environment. A subscription Owner role does not itself authorize broad inspection of school-wide identities or other people's resources. No credentials, tenant identifiers, subscription identifiers, or school account details belong in the public repository.

### Screenshot checklist (not yet uploaded)

- Resource group and workspace summary (redacted).
- Policy error and allowed-region investigation (redacted).
- Successfully deployed workspace / Sentinel connection (redacted).
- Historical cost settings and trial view (redacted, captioned with observation date).

Do not insert broken image links before these sanitized files are uploaded.
