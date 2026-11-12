---
title: "Storm-0940 Abuses ConnectWise App Credentials to Reach Microsoft 365 Tenants with ARTEX"
date: "2026-10-25"
updated: "2026-11-12"
severity: "CRITICAL"
confidence: "MODERATE"
classification: "TLP:CLEAR"
description: "Storm-0940 used stolen ConnectWise app credentials and the ARTEX AI framework to reach M365 tenants and plant persistence. Who is exposed and what to check."
tags:
  - storm-0940
  - artex
  - connectwise
  - skykick
  - supply-chain
  - microsoft-365
  - entra-id
  - service-principal
  - agentic-ai
sources_count: 20
core_reports_count: 11
context_reports_count: 9
research_window_start: "2026-07-25"
research_window_end: "2026-11-12"
audience: ["soc", "cert", "ciso"]
author: "TI Mindmap HUB"
---

# Storm-0940 Abuses ConnectWise App Credentials to Reach Microsoft 365 Tenants with ARTEX

> **Bottom line:** China-state-aligned Storm-0940 used stolen ConnectWise (SkyKick) app credentials to enter Microsoft 365 tenants that had consented to those apps, and in some tenants it planted secrets that survive the vendor's fix. If you ever consented to a ConnectWise or SkyKick app, audit every service principal for credentials and roles added since September 2026.
>
> **Period covered:** 2026-07-25 to 2026-11-12 · **Overall confidence:** Moderate · **Sources:** 20 (18 primary, 2 secondary)

## Key Judgments

1. Storm-0940 almost certainly used stolen ConnectWise app credentials to reach downstream tenants: confirmed compromise in the wild, with at least 162 tenants accessed and more than 2,250 targeted. *(Confidence: High; [#1][#2][#3][#4][#7])*
2. Tenants where the actor got privileged access are very likely still exposed after the vendor's rotation: secrets it added to other apps, some valid until 2028, do not depend on the ConnectWise credential. *(Confidence: High; [#3][#7][#10])*
3. The attribution is likely corroborated outside Microsoft: Google's UNC7228 overlaps Storm-0940, while CrowdStrike keeps VAPOR PANDA separate. ARTEX alone identifies no actor. *(Confidence: Moderate; [#1][#8][#12])*
4. Data theft remains unproven, not ruled out: most victims lacked Graph activity logs. *(Confidence: Moderate; [#2][#4][#7])*
5. How ConnectWise lost the credential is unknown. A ScreenConnect/Automate pivot claimed by one secondary source is very unlikely. *(Confidence: Moderate; [#1][#2][#9])*

Severity is CRITICAL: compromise is confirmed in the wild, through a supply-chain trust path that reaches thousands of tenants.

## Am I Affected?

| Check | How to verify | If yes |
|---|---|---|
| ConnectWise or SkyKick app consented, now or in the past | Entra admin center > Enterprise applications, filter by the App IDs in section 7.2 (search by App ID, not display name) | Actions 1 and 2 |
| Sign-ins by those apps from the IPs in section 8 | `AADServicePrincipalSignInLogs` query in section 7.2, from 2026-09-01 | Action 2, open an incident |
| New secrets or certificates on any app since September 2026 | `AuditLogs` for "Add service principal credentials" / "Update application – Certificates and secrets management" | Action 3 |
| A service principal granted itself a directory role | `AuditLogs` "Add member to role" where initiator equals target (section 7.2) | Action 3, treat as Global Admin compromise |
| Your MSP uses ConnectWise Cloud Backup or Cloud Management for your tenant | Ask the MSP; check its delegated or consented apps | Action 5 |

## Priority Actions

| When | Action | Owner |
|---|---|---|
| Now (24h) | 1. Disable or revoke consent for unused ConnectWise/SkyKick apps; follow ConnectWise restoration guidance for the ones you need | IAM / IT Ops |
| Now (24h) | 2. Export service-principal sign-ins, audit logs and app configs before you change anything, then hunt from 2026-09-01 (section 7.1) | SOC / CERT |
| 7 days | 3. Review every app in the tenant for unexpected secrets, certificates, owners, grants and roles; remove the confirmed rogue ones and rotate the affected apps' credentials | IAM / CERT |
| 7 days | 4. Turn on Microsoft Graph activity logs and Conditional Access for workload identities where licensing allows | Cloud / SOC |
| 30 days | 5. Inventory every multi-tenant vendor app and its permissions, require incident-notification terms from vendors and MSPs, and replace long-lived secrets with certificates or federated credentials | CISO |

## Briefing by Role

- **CISO / leadership:** An identity supply-chain breach: the vendor app was trusted, so user MFA did not apply. Fund an audit of all third-party apps and a standing control on vendor consents. Confirmed access to personal data triggers a NIS2 or GDPR notification assessment.
- **SOC:** Watch `AADServicePrincipalSignInLogs`, `AuditLogs` and `MicrosoftGraphActivityLogs`. Expect noise from legitimate vendor automation: the normal ConnectWise user agent is `kiota-dotnet` [#7], and some role assignments on 2026-10-15 may have been vendor-made [#3].
- **CERT / Incident Response:** Rotating or disabling the ConnectWise app does not remove secrets added to other apps. Preserve the logs before you delete anything. Scope data access separately: ConnectWise's statement covers backup archives only, not mail or files [#2].

---

## 1. Situation Overview

On 2026-10-15 an attacker used ConnectWise (formerly SkyKick) multi-tenant application credentials to request app-only Microsoft Graph tokens across customer tenants [#3][#4][#7]. Tenants were exposed through permissions they had already granted to the vendor's apps. No Microsoft vulnerability and no poisoned software update were involved [#1]. Microsoft attributes the activity to Storm-0940, a China-state-aligned actor active since 2021. It reports that the actor used the open-source agentic framework ARTEX to automate scanning, password spraying and OAuth application abuse [#1].

Scale differs by vantage point. Microsoft counts more than 2,250 tenants targeted [#1]. Huntress confirmed unauthorized sign-ins in 162 tenants by 2026-10-16 19:00 UTC [#3], and later saw the stolen credential tested against nearly 1,000 tenants in one sweep [#7]. These figures measure different things (targeting, testing, confirmed access) and must not be combined into a single compromise rate.

In the tenants where it got privileged access, the actor moved from first enumeration at about 01:05 UTC to Global Administrator self-assignment by about 03:50 UTC, in under three hours [#7]. It then planted secrets in other trusted applications [#3]. ConnectWise disabled seven identities from about 05:00 UTC on 2026-10-17, finished credential resets on 10-19 and began a phased restoration on 10-21 [#2].

**New since the first edition (2026-10-25):** Huntress published a timing analysis that shows a hybrid of scripts and an adaptive operator [#7]. Google linked its UNC7228 cluster to Storm-0940 [#8]. CrowdStrike reported a separate China-nexus ARTEX campaign (VAPOR PANDA) [#12], and Microsoft reported a financially motivated one (Storm-3358) [#13]. Sophos published ARTEX host artifacts and recommends a review back to September 2026 [#10].

## 2. Timeline

| Date (UTC) | Event | Source |
|---|---|---|
| 2026-07-26 | ARTEX published on GitHub by developer Autumn-27 | [#11] |
| 2026-09 | Storm-0940 is using ARTEX "since at least September" | [#1][#7] |
| 2026-10-08 | ARTEX moves to closed source; forks and variants (ScopeWeaver, ARTEX PRO) remain | [#8][#14] |
| 2026-10-10 to 10-14 | More than 151,000 failed sign-ins against 327 accounts in 8 organizations from `144.172.64[.]99`; no successes observed | [#1][#7] |
| 2026-10-13 to 10-14 | Failed spraying against four law-firm tenants from `144.172.64[.]128` | [#3] |
| 2026-10-15 01:05 | First enumeration with the compromised credential | [#7] |
| 2026-10-15 03:42-03:57 | Secrets added, certificate upload fails, Global Admin self-assigned; same sequence in a second tenant 47 s later | [#3][#7] |
| 2026-10-15 06:13-08:46 | Sequential token sweep of nearly 1,000 tenants, `Python-urllib/3.12` | [#7] |
| 2026-10-15 07:11-08:47 | Cross-tenant token sweep in Sophos telemetry | [#4] |
| 2026-10-16 19:00 | 162 tenants with confirmed unauthorized sign-ins (Huntress view) | [#3] |
| 2026-10-17 05:00 | ConnectWise mitigation begins; seven identities disabled | [#2] |
| 2026-10-19 | ConnectWise completes credential resets | [#2] |
| 2026-10-21 | Microsoft attribution to Storm-0940; phased restoration starts | [#1][#2] |
| 2026-11-01 | Google: UNC7228 overlaps Storm-0940 | [#8] |
| 2026-11-03 | CrowdStrike: VAPOR PANDA ARTEX campaign, assessed separate from Storm-0940 | [#12] |

## 3. Attack Flow

```mermaid
flowchart TD
    A["1. Credential theft at the vendor<br/>method unknown"] --> B["2. Initial access<br/>ConnectWise app-only tokens T1078.004"]
    S["Parallel: password spraying<br/>no successes observed T1110.003"] -.-> B
    B --> C["3. Discovery<br/>tenant sweep, Graph probes T1526"]
    C --> D["4. Privilege escalation<br/>app self-assigns Global Admin T1098.003"]
    D --> E["5. Persistence<br/>secrets in other trusted apps T1098.001"]
    E --> F["6. Access survives<br/>vendor credential rotation"]
    C --> G["Failed tenants<br/>no effective permission"]
```

## 4. Technical Analysis

### 4.1 Access method: the vendor application identity

The abused identities were ConnectWise multi-tenant apps (Cloud Backup, Cloud Management, Cloud Management-MS Teams and others) [#3][#4]. Each token request used the client-credentials flow, so no user signed in and no user MFA prompt fired [#1][#9]. Access in each tenant depended on the permissions the customer had granted, which can include directory, Exchange, SharePoint, OneDrive and Teams. These permissions describe what the actor could reach, not what it collected [#3].

Sophos saw one app-only token request per tenant, including tenants with historical consents and no active backup subscription [#4]. Huntress client-assertion evidence places the abused credential in the vendor environment [#3]. How ConnectWise lost it is still unknown [#1][#2][#7].

### 4.2 Tooling and operator behavior

Huntress separates three modes in the 2026-10-15 activity [#7]:
- **Scripted sweeps:** a thread-pool tool sent about 100 token requests in ten seconds, then a sorted sweep of nearly 1,000 tenants. Later, a single-tenant secret was fired at 13 to 21 attempts per second against 100 tenants where it could not work.
- **Adaptive runs:** after a failed certificate upload, a new run started 55 seconds later with exponential-backoff retries (3.5 s, then 7.1 s). The actor followed a pilot-then-batch pattern three times.
- **Unattended loops:** requests through a deleted Teams service principal continued for 22 minutes without adjustment.

Huntress puts its confidence that an LLM drove the escalation tooling at low-to-medium from its own telemetry, and medium-to-high once Microsoft's ARTEX attribution is taken into account [#7]. ARTEX uses a planner agent and worker agents over a shared asset graph [#10][#11]. Its observed fingerprints include rapid bursts, retries with small variations and structured verification markers [#8][#10][#14].

### 4.3 Post-exploitation and impact

In one Huntress tenant, the Cloud Management-MS Teams app granted itself Global Administrator and added secrets to a legitimate MSP management app and to a tenant-specific Huntress app. Some secrets expire in 2028 [#3][#7]. Sophos found no new credentials, grants or follow-on activity in the tenants it reviewed [#4]. Expel saw related Okta self-registration from overlapping infrastructure, with no ConnectWise app involved [#6]. Wiz describes wider probing of software vendors' identity systems [#5].

ConnectWise reports no evidence of access to encrypted backup archives [#2]. That statement does not cover mail, files or directory data reached through Graph. Most affected organizations known to Huntress had no Graph activity logging, so read access is unknown rather than absent [#7].

## 5. Cross-Source Assessment

### 5.1 Where sources converge

- The access path was ConnectWise application credentials used against consenting tenants, not a Microsoft flaw [#1][#2][#3][#4].
- `144.172.64[.]128` is the central infrastructure. It appears in eight platform reports, from Huntress, Sophos, Microsoft, ConnectWise, Wiz, Expel and Censys [#1][#2][#3][#4][#5][#6][#7][#11].
- The operation was fast and noisy, and it made many errors, yet the trusted credential still gave it privileged access quickly [#1][#7][#8].
- Defense must target app-credential additions and role changes, not tool fingerprints [#7][#8][#10][#15].

### 5.2 Where sources diverge

| Claim | Source A | Source B | Our assessment |
|---|---|---|---|
| Tenant counts | Microsoft: more than 2,250 targeted [#1] | Huntress: 162 confirmed, about 1,000 tested [#3][#7] | Different measures (targeted, tested, confirmed); do not combine them |
| Window of the 10-15 privileged changes | 03:44-03:49, nine changes [#3] | 03:42-03:57, two tenants [#7] | The later analysis widens the window; use 03:42-03:57 |
| Follow-on persistence | Huntress: secrets and roles planted [#3] | Sophos: none in reviewed tenants [#4] | Different tenant sets; not a contradiction |
| Entry vector | Primary sources: application credential, acquisition unknown [#1][#2][#3] | Security Arsenal: ScreenConnect/Automate/Manage pivot [#9] | Single secondary claim with no primary support; very unlikely |
| Who reported the South Korean ARTEX campaign | Zscaler, Recorded Future [#16][#17][#19] | Censys cites CrowdStrike [#11] | Attribution of the reporting does not affect this incident; treat it as a separate campaign |
| Review look-back | Microsoft: from 2026-10-01 [#1] | Sophos: since September 2026 [#10]; Security Arsenal: 45 days [#9] | Use 2026-09-01, the widest window that is evidence-based |

### 5.3 Intelligence gaps

- How and when ConnectWise's credential was stolen. An answer would set the true start of the hunt window.
- Whether data was read or exfiltrated through Graph in any tenant.
- Whether the secondary secrets planted in MSP apps were used against the MSPs' own customers.
- The full UNC7228 overlap criteria: Google does not publish them in the retrieved summary [#8].

## 6. Attribution

- **Reported by Microsoft:** Storm-0940, China-state-aligned, active since 2021, historically known for password spraying, exploiting internet-facing apps and adding credentials to OAuth apps [#1][#7].
- **Corroboration:** Google GTIG says its UNC7228 campaign overlaps Storm-0940. UNC7228 moved from first compromised account to deep access in about four hours, and in one case in about 15 minutes [#8]. Wiz describes a "Storm-0940-linked" actor targeting software vendors [#5]. Huntress telemetry is consistent with Microsoft but cannot confirm the attribution by itself [#7].
- **Kept separate:** VAPOR PANDA (CrowdStrike assesses it as distinct from Storm-0940) [#12], Storm-3358 (Cambodia-based, financial) [#13], TAG-217 and the Chinese-speaking operator behind the South Korean bank attacks [#16][#17][#19][#20], and the Japanese incidents [#18].
- **Assessed by TI Mindmap HUB:** the Storm-0940 attribution is likely, with moderate confidence. It rests on Microsoft plus an independent overlap from Google, but no overlap evidence has been published. ARTEX has more than 1,400 exposed consoles and many unrelated users, so its presence alone attributes nothing [#11][#15].

## 7. Detection & Hunting

### 7.1 Retrospective hunt window

Hunt from **2026-09-01** (Storm-0940 has used ARTEX since September [#1][#10]) to today. Look most closely at 2026-10-10 to 10-17: the sprays, the 10-15 token sweep and the period before mitigation [#1][#2][#7]. Keep hunting until every secondary app credential has been explained. Nothing in this report was run against a live tenant.

### 7.2 Detection rules

Application identifiers to hunt for. They belong to legitimate ConnectWise apps, so treat them as exposure identifiers, not malicious indicators [#3][#6]:

| Application | App ID |
|---|---|
| ConnectWise Cloud Backup | `506e08f9-6e9a-4da4-942b-a099a03644ae` |
| Cloud Management-MS Teams | `24205314-2b89-4e07-a2a4-579e898a5640` |
| Cloud Management | `2399d300-6fca-4e6a-a686-399fefe75b83` |
| Exchange Online integration | `b78f6a77-d4e5-46fb-87e5-d1648bd02519` |
| Microsoft Graph integration | `0de14c77-b9b0-4137-9360-34878a929827` |
| Partner Center integration | `412dcf96-176d-4b3a-a1b0-4981ad66971e` |
| SharePoint Online integration | `b2b55f5b-7758-4719-8d8f-88ae172e6bdb` |
| Additional App ID (Expel, name not resolved) | `c921256f-04a7-44e8-9b2a-69c33929ba19` |

Vendor tenant for correlation (Huntress): `3f9cd7a0-127a-4ed4-bf06-2f830d5616b7`. These eight identifiers do not match the seven identities ConnectWise disabled one-to-one [#2][#3][#6].

```yaml
title: Service Principal Adds Credentials to an Application
id: 3c9e5b2a-7f41-4d8e-9a6b-2e1f0c7d5a94
status: experimental
description: Detects an application identity (not a user) adding a secret or certificate to an app or service principal, as seen in the Storm-0940 ConnectWise intrusions.
references:
  - https://ti-mindmap-hub.com/report/26c1786f-dfb2-43d1-9280-61681d670479
  - https://ti-mindmap-hub.com/report/5ad1dd90-ddd8-49d3-8741-6f44553f6d12
logsource:
  product: azure
  service: auditlogs
detection:
  selection:
    properties.message:
      - 'Add service principal credentials'
      - 'Update application - Certificates and secrets management'
  filter_user:
    properties.initiatedBy.user.userPrincipalName|contains: '@'
  condition: selection and not filter_user
falsepositives:
  - Automation that rotates its own credentials; baseline per app
level: high
tags:
  - attack.persistence
  - attack.t1098.001
```

Microsoft Sentinel (KQL), sign-ins by ConnectWise apps from campaign infrastructure:

```kql
let cwApps = dynamic(["506e08f9-6e9a-4da4-942b-a099a03644ae","24205314-2b89-4e07-a2a4-579e898a5640",
  "2399d300-6fca-4e6a-a686-399fefe75b83","b78f6a77-d4e5-46fb-87e5-d1648bd02519",
  "0de14c77-b9b0-4137-9360-34878a929827","412dcf96-176d-4b3a-a1b0-4981ad66971e",
  "b2b55f5b-7758-4719-8d8f-88ae172e6bdb","c921256f-04a7-44e8-9b2a-69c33929ba19"]);
let badIps = dynamic(["144.172.64.128","144.172.64.99","144.172.64.60",
  "187.15.88.186","187.15.90.217","187.15.89.186","194.165.16.21"]);
AADServicePrincipalSignInLogs
| where TimeGenerated > datetime(2026-09-01)
| where AppId in (cwApps) or IPAddress in (badIps)
| summarize Attempts=count(), Successes=countif(ResultType == "0"),
    First=min(TimeGenerated), Last=max(TimeGenerated) by AppId, ServicePrincipalName, IPAddress
| order by Successes desc
```

Microsoft Sentinel (KQL), a service principal that adds itself to a directory role:

```kql
AuditLogs
| where TimeGenerated > datetime(2026-09-01)
| where OperationName == "Add member to role"
| extend InitiatorSpId = tostring(InitiatedBy.app.servicePrincipalId)
| extend TargetId = tostring(TargetResources[0].id)
| extend Role = tostring(TargetResources[0].modifiedProperties[1].newValue)
| where isnotempty(InitiatorSpId) and InitiatorSpId == TargetId
| project TimeGenerated, InitiatorSpId, Role, Result
```

Microsoft Sentinel (KQL), Graph reads by ConnectWise apps (only where Graph activity logs are enabled):

```kql
MicrosoftGraphActivityLogs
| where TimeGenerated > datetime(2026-09-01)
| where AppId in ("506e08f9-6e9a-4da4-942b-a099a03644ae","24205314-2b89-4e07-a2a4-579e898a5640","2399d300-6fca-4e6a-a686-399fefe75b83")
| where UserAgent !startswith "kiota-dotnet"
| summarize Calls=count(), Uris=make_set(RequestUri, 20) by AppId, IPAddress, UserAgent
```

User agents reported for this activity (correlate them; do not alert on them alone): `Python-urllib/3.12`, `python-requests/2.31` (non-default string), `python-requests/2.31.0`, `python-requests/2.34.2`, `curl/7.88.1`, `azure-toolkit/1.0` [#1][#3][#7]. Wiz adds `ReconProbe/1.0` and `norma/0.4` from the wider vendor probing [#5].

Generic ARTEX host artifacts (any ARTEX user, not only Storm-0940): files or folders starting with `artx` under `C:\Windows\Temp`, temporary scripts like `i12345_b2.ps1`, markers such as `ARTX123` in command lines [#10], probe files `artex-probe-*` and accounts containing `ArtexProbe` [#8], and the HTTP header `WWW-Authenticate: Basic realm="ARTEX"` on hosts that connect to you [#14].

### 7.3 Detection limitations

- App-only audit events often lack a source IP, so some credential and role changes cannot be tied to infrastructure [#7].
- Without Graph activity logs, data reads are invisible. A lack of Entra directory changes does not mean nothing was read [#7].
- User agents and IPs are easy to change, and ARTEX adapts quickly. Behavioral rules (credential additions, role self-assignment) last longer [#7][#13][#15].
- On 2026-10-15 about 50 tenants showed ConnectWise Cloud Management role assignments with `kiota-dotnet`. These may be vendor activity, so validate them before you call them malicious [#3].

## 8. Indicators of Compromise

> Network indicators are defanged. All values come from the cited sources; machine-readable versions are available as STIX 2.1 bundles in TI Mindmap HUB. All of them are time-bound: treat them as investigative leads for 2026-10, not as permanent blocklists.

**Storm-0940 / ConnectWise incident**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `144.172.64[.]128` | Spraying (10-13/14), ConnectWise app sign-ins and Graph activity, token sweep (10-15) | High | [#1][#3][#4][#7] |
| IPv4 | `144.172.64[.]99` | Password spray 2026-10-10 to 10-14 and later app activity; Okta case | High | [#1][#6][#7] |
| IPv4 | `144.172.64[.]60` | Listed by ConnectWise and Microsoft; first-seen time not given | Moderate | [#1][#2][#7] |
| IPv4 | `187.15.88[.]186` | VPN exit used for Graph access through compromised apps, 10-15/16 | Moderate | [#1] |
| IPv4 | `187.15.90[.]217` | Same Microsoft context | Moderate | [#1] |
| IPv4 | `187.15.89[.]186` | Same Microsoft context | Moderate | [#1] |
| IPv4 | `194.165.16[.]21` | Possible link: reused the `python-requests/2.31` agent in spraying during the same period | Low | [#7] |

**Storm-0940-linked vendor probing (not shown to be token-sweep sources)**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `104.194.150[.]21` | Probing of software vendors' identity systems | Moderate | [#5] |
| IPv4 | `167.88.172[.]97` | Same | Moderate | [#5] |

**Separate ARTEX financial campaign (context only, not Storm-0940)**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `23.248.226[.]250`, `23.248.226[.]251`, `23.248.226[.]252`, `23.248.226[.]253`, `23.248.226[.]254` | Work servers in the South Korean financial campaign | Moderate | [#16] |
| IPv4 | `38.244.50[.]120` | ARTEX jump server for the same campaign | High | [#11][#16][#20] |
| IPv4 | `154.201.79[.]246` | Proxy API, port 443 | Moderate | [#11][#16] |
| IPv4 | `205.214.59[.]31` | SOCKS endpoint, port 443 | Moderate | [#11][#16] |
| IPv4 | `161.8.161[.]140` | SOCKS endpoint, port 11005 | Moderate | [#16] |

Indicators for VAPOR PANDA (BLOODALCHEMY) and Storm-3358 (WISP C2) are in their own platform reports [#12][#13] and are left out here on purpose so that the campaigns are not merged. No file hashes are attributed to Storm-0940 in the corpus, and none are invented here.

## 9. MITRE ATT&CK

| Tactic | Technique | Evidence | Source |
|---|---|---|---|
| Resource Development | T1588.007 Obtain Capabilities: Artificial Intelligence | ARTEX use reported by Microsoft; Huntress partly corroborates it | [#1][#7] |
| Resource Development | T1583.003 Acquire Infrastructure: Virtual Private Server | `144.172.64[.]0/24` hosting | [#7] |
| Initial Access | T1199 Trusted Relationship | Access through vendor apps that customers had consented to | [#3][#7] |
| Initial Access | T1078.004 Valid Accounts: Cloud Accounts | App-only tokens with stolen ConnectWise credentials | [#1][#3][#4] |
| Credential Access | T1110.003 Password Spraying | 10-10 to 10-14 sprays; no successes observed | [#1][#3] |
| Discovery | T1526 Cloud Service Discovery | Six-resource Graph probes per tenant | [#7] |
| Discovery | T1087.004 Account Discovery: Cloud Account | Tenant sweep and directory reconnaissance | [#7] |
| Privilege Escalation | T1098.003 Additional Cloud Roles | Teams app self-assigns Global Administrator | [#3][#7] |
| Persistence | T1098.001 Additional Cloud Credentials | Secrets added to MSP and security-vendor apps | [#3][#7] |
| Defense Evasion | T1036 Masquerading | Hand-built user agents imitating libraries and browsers | [#7] |

Microsoft also lists T1528 (Steal Application Access Token) [#1]. We leave it out because getting tokens with a stolen credential is not token theft, and the way the credential was obtained is unknown. We assert no exfiltration technique, because no source shows data leaving a tenant.

## 10. Sources

| # | Title | Source | Published | TI Mindmap HUB |
|---|---|---|---|---|
| 1 | AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise | microsoft.com (primary) | 2026-10-21 | [Open](https://ti-mindmap-hub.com/report/7f3a36c2-537d-425e-8388-299e0a88d53c) |
| 2 | ConnectWise Cloud Backup Issue Investigation | connectwise.com (primary, vendor) | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/f6401972-1d84-4e22-b87a-2f4efdb44493) |
| 3 | ConnectWise (SkyKick) Vendor Credentials Abused in M365 Attacks | huntress.com (primary) | 2026-10-17 | [Open](https://ti-mindmap-hub.com/report/26c1786f-dfb2-43d1-9280-61681d670479) |
| 4 | ConnectWise Cloud Backup application abused in cross-tenant token sweep | sophos.com (primary) | 2026-10-20 | [Open](https://ti-mindmap-hub.com/report/8a4bfa32-9405-4803-a091-9eb4874599f9) |
| 5 | ARTEX in the Wild: Storm-0940 Expands Targeting of IT and Software Vendors | wiz.io (primary) | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/48a0a433-52bb-401e-9e72-bdf5cc264534) |
| 6 | Storm-0940 ARTEX attacks: ConnectWise app abuse and Okta sign-ups | expel.com (primary) | 2026-10-24 | [Open](https://ti-mindmap-hub.com/report/a881039b-93e7-4b3f-9006-131b668e18e9) |
| 7 | AI, Scripts, Operator - Inside the ConnectWise Attack | huntress.com (primary) | 2026-10-26 | [Open](https://ti-mindmap-hub.com/report/5ad1dd90-ddd8-49d3-8741-6f44553f6d12) |
| 8 | ARTEX and Friends: Enter Agentic Offensive Frameworks | cloud.google.com (primary) | 2026-11-01 | [Open](https://ti-mindmap-hub.com/report/f4a52e8f-2e00-4c15-8d7c-f162dca645c6) |
| 9 | Storm-0940 ConnectWise Supply Chain Compromise: Detecting and Remediating ARTEX-Driven M365 Credential Abuse | securityarsenal.com (secondary) | 2026-11-01 | [Open](https://ti-mindmap-hub.com/report/bb5cee7f-18ad-4834-bcbe-2034c33fe84f) |
| 10 | ARTEX: Attackers apply agentic AI | sophos.com (primary) | 2026-11-10 | [Open](https://ti-mindmap-hub.com/report/f820dd7e-d01b-4127-8115-9f4f56fde795) |
| 11 | ARTEX: Agentic Asbestos | censys.com (primary) | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/74ee39ce-8a70-4978-b6fd-70173176fbcb) |
| 12 | Context: VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign | crowdstrike.com (primary) | 2026-11-03 | [Open](https://ti-mindmap-hub.com/report/e3ec0068-1306-44be-9a22-6442c85aca4d) |
| 13 | Context: ARTEX abuse expands as cybercriminals target financial sector | microsoft.com (primary) | 2026-11-06 | [Open](https://ti-mindmap-hub.com/report/2c53d8c7-d9e7-484e-94d0-0b84970e0c0c) |
| 14 | Context: ARTEX Agentic AI Framework Used to Abuse Exposed APIs and Probe Identity Providers | unit42.paloaltonetworks.com (primary) | 2026-10-30 | [Open](https://ti-mindmap-hub.com/report/c5d03bb1-0346-45dc-8876-034b286da219) |
| 15 | Context: ARTEX and AI-Powered Red Teaming Tools: What Defenders Need to Know | unit42.paloaltonetworks.com (primary) | 2026-11-12 | [Open](https://ti-mindmap-hub.com/report/066ed659-f823-4f50-a18f-fba3be93f0d0) |
| 16 | Context: Inside a Global AI-Assisted Hacking Campaign | zscaler.com (primary) | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/1d8e6d83-935d-4938-87cc-db67ad318f34) |
| 17 | Context: Threat Actor Abuses Agentic AI Pentesting Framework to Target South Korean Financial Institutions | zscaler.com (primary) | 2026-10-19 | [Open](https://ti-mindmap-hub.com/report/9e26b04a-52d1-4ad5-8ec9-bcb2128ba51f) |
| 18 | Context: Confirmed that many of the sources of the successive unauthorized access attacks are AI | gmo-cybersecurity.com (primary) | 2026-10-19 | [Open](https://ti-mindmap-hub.com/report/d0059ddb-9e0c-4414-bf22-f1f3cd132da6) |
| 19 | Context: TAG-217 Targets South Korean Financial Services with ARTEX | recordedfuture.com (primary) | 2026-10-16 | [Open](https://ti-mindmap-hub.com/report/58b51a75-88a5-48f4-b435-b302eb5a4b14) |
| 20 | Context: AI-Driven tool ARTEX used in attacks against South Korean Banks | securityaffairs.com (secondary) | 2026-10-11 | [Open](https://ti-mindmap-hub.com/report/39ec7424-4b79-4e3c-b22d-9c3ba47b2064) |

Dates are platform ingestion dates, except #1, whose original URL is dated 2026-10-21.

## 11. Pivot in TI Mindmap HUB

- **Read the sources with their mindmaps:** every row of the Sources table opens the platform report, with its summary, mindmap and extracted entities.
- **Search these indicators across all reports:** [IoC Search](https://ti-mindmap-hub.com/ioc-search) · [CVE Search](https://ti-mindmap-hub.com/cve-search). For example, `144.172.64[.]128` links eight reports from seven publishers.
- **Load them into your TIP or SIEM:** [STIX 2.1 bundles](https://ti-mindmap-hub.com/stix-bundles)
- **Ask your AI assistant about this campaign:** [MCP integration](https://ti-mindmap-hub.com/mcp-integration)

---

## Methodology & Changelog

- **Method:** cross-source synthesis of 20 reports collected by TI Mindmap HUB between 2026-07-25 and 2026-11-12, retrieved through the TI Mindmap HUB MCP server (keyword searches on Storm-0940, ConnectWise, SkyKick, ARTEX and UNC7228, plus an IoC pivot on `144.172.64[.]128`; the knowledge graph returned no related reports). Duplicates and rewrites removed: 2 (a second ingestion of the badbyte.io ARTEX Docker article and a Spanish-language rewrite of the CrowdStrike report). Another 9 ARTEX articles (Datadog, Trend, GitGuardian, Cybrani x2, Wiz "Black October", badbyte.io, PolySwarm, Dark Reading) were triaged by summary and left out because they add nothing about this incident. ScreenConnect abuse reporting from 2026-08-29 and 2026-09-30 covers different attack chains and is excluded.
- **2026-11-12:** restructured to the current template (bottom line, Key Judgments, Am I Affected, Priority Actions, Mermaid flow, Sigma/KQL). Added 9 sources: Huntress timing analysis, Google GTIG (UNC7228 overlap), CrowdStrike VAPOR PANDA, Microsoft Storm-3358, Sophos ARTEX artifacts, Censys, Unit 42 x2 and Security Arsenal. Widened the hunt window to 2026-09-01, added `194.165.16[.]21` (low confidence), refined the 10-15 escalation window and recorded the unsupported ScreenConnect-pivot claim as a divergence.
- **2026-10-25:** first publication.

*This report is derived from publicly available sources. It is provided for defensive purposes, as is, without warranty.*
