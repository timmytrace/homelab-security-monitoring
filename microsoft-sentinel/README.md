# Microsoft Sentinel SOC Lab

Hands-on Azure monitoring track that complements the existing **Ubuntu Server + Docker + Wazuh** SOC homelab. The Microsoft Sentinel workspace is a **separate Azure cloud environment**, not an assertion that Wazuh and Sentinel are integrated with one another.

## Completed labs

| Lab | Outcome | Evidence |
| --- | --- | --- |
| [01 — Sentinel deployment](lab-01-sentinel-deployment/README.md) | Log Analytics workspace deployed, Sentinel onboarded, costs and deployment-policy constraints investigated | Deployment and portal verification |
| [02 — Azure Activity and KQL](lab-02-azure-activity-and-kql/README.md) | Subscription diagnostic export verified; AzureActivity events ingested; filtering, aggregation and correlation practiced | Four historical events, including three Success and one Start; joined rows |

**Next:** Lab 03 — controlled Azure resource-group activity, detection query, Sentinel analytics rule, and incident investigation. **Not yet performed**; do not represent it as a completed detection.

## High-level telemetry architecture

```text
Authorized Azure for Students subscription
       |
       | Subscription Activity Log / Azure Monitor
       | Diagnostic setting: subscriptionToLa
       v
Log Analytics workspace: law-soc-homelab
Resource group: rg-soc-homelab
Region: Germany West Central
       |
       v
AzureActivity table --> KQL investigation
       |
       v
Microsoft Sentinel (analytics and incident workflow to be tested in Lab 03)

Separate existing lab: Ubuntu Server / Docker / Wazuh / Microsoft 365
```

The deployment was performed against a **school-associated Azure for Students subscription** with Owner access. All actions and queries must stay within explicitly authorized lab resources. Avoid publishing university identifiers, tenant IDs, subscription IDs, tokens, client IPs and other account-specific details.

## Repository navigation

- [Lab 01: Deployment and configuration](lab-01-sentinel-deployment/README.md)
- [Lab 02: Activity logs, KQL and correlation](lab-02-azure-activity-and-kql/README.md)
- [Runnable KQL reference](queries/azure-activity.kql)

## Evidence handling

Screenshots discussed during the exercises are **not automatically available in this repository**. Before uploading, redact the Azure portal address bar (which may expose the school account, tenant and subscription IDs), caller identity, IP addresses and other identifiers. Label screenshots by the exact experiment and avoid claiming a screenshot exists until it has been uploaded and checked.

## Scope and limitations

This is a portfolio of **observed configuration and KQL results**, not a production deployment. Trial terms, pricing and Azure availability may change; verify them in the portal. No alert rule, security incident, deliberate tag change, or cross-SIEM forwarding is claimed as completed in this track.
