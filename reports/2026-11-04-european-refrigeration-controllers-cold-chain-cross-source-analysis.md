---
title: "Threat Intelligence Report: European Refrigeration Controllers & Cold-Chain Sabotage Campaign"
date: "2026-11-09"
updated: "2026-11-09"
severity: "CRITICAL"
classification: "TLP:WHITE"
description: "Cross-source analysis of cyberattacks targeting internet-exposed Danfoss, Copeland, and Dixell refrigeration controllers across European supermarkets, food distribution networks, cold-chain facilities, and U.S. military commissaries."
tags:
  - refrigeration-controllers
  - cold-chain
  - food-distribution
  - supermarket-freezers
  - danfoss
  - storeview
  - ak-sm-800a
  - copeland
  - dixell
  - xweb
  - ot-ics
  - cve-2025-41450
  - cve-2025-41451
  - cve-2025-41452
  - critical-infrastructure
sources_count: 15
author: "TI Mindmap HUB"
---

# 🛡️ Threat Intelligence Report: European Refrigeration Controllers & Cold-Chain Sabotage Campaign

> **Report Date:** 2026-11-09 (updated; first published 2026-11-04)  
> **Period Covered:** August 2026 – November 8, 2026  
> **Classification:** TLP:WHITE  
> **Severity:** CRITICAL  
> **Platform:** TI Mindmap HUB — [ti-mindmap-hub.com](https://ti-mindmap-hub.com)

---

## 1. Reports Summary Table

The following table lists all 15 TI Mindmap HUB reports analyzed for this cross-source assessment, covering national CERT alerts (CERT-FR, CSIRT-ITA/ACN), vendor security advisories (Copeland/Dixell), OT vulnerability & AI-exploitation research (Claroty Team82), internet exposure telemetry (Censys ARC, Unit 42 Cortex Xpanse), and threat intelligence assessments (SentinelOne SentinelLABS, Palo Alto Networks Unit 42, BlackFog, Recorded Future / The Record, Nextgov/FCW, Aviatrix). Rows #12–#14 (🆕) were added in the 2026-11-07 update and row #15 (🆕) in the 2026-11-09 update; all were published after the original 2026-11-04 edition.

| # | Title | Publication / Update Date | Source | Platform Link |
|---|-------|---------------------------|--------|---------------|
| 1 | Security Advisory Regarding XWEB Monitoring Systems | 2026-10-14 (ingested 2026-11-03) | dixell.fr / Copeland Controls | [View Report](https://ti-mindmap-hub.com/report/3e1e60fc-ac0f-4347-9e75-56f8df9177f9) |
| 2 | Security Incident Targeting Remote Controllers of Refrigeration Facilities (`CERTFR-2026-ALE-012`) | 2026-10-12 (updated 2026-10-16) | cert.cyber.gouv.fr (CERT-FR / ANSSI) | [View Report](https://ti-mindmap-hub.com/report/657b6de9-2240-495a-8c27-04bb7867be73) |
| 3 | Urgent Verification and Mitigation Measures for Food Distribution Operators and the Cold Chain (`BL01/261013/CSIRT-ITA`) | 2026-10-13 (republished 2026-11-03) | www.acn.gov.it (CSIRT Italia / ACN) | [View Report](https://ti-mindmap-hub.com/report/d8757e59-26c7-4829-a158-2a7e621a9d25) |
| 4 | Second wave of suspected cyberattacks hits supermarket freezers across Europe | 2026-11-03 | therecord.media | [View Report](https://ti-mindmap-hub.com/report/41a098cb-a091-4c18-8432-21d39d9b1f56) |
| 5 | Frostbitten in France: A Danfoss StoreView Internet Exposure Report | mid-October 2026 (data to 2026-10-14; ingested 2026-11-03) | censys.com | [View Report](https://ti-mindmap-hub.com/report/6e1481ba-1abb-4ead-996c-2edc86204c02) |
| 6 | European refrigerator controller redux: A new wave of refrigeration attacks | 2026-11-03 | censys.com | [View Report](https://ti-mindmap-hub.com/report/3169c7e6-f808-4230-9e13-7bbc2b41ecdd) |
| 7 | Officials suspect Iran in series of cyberattacks on military base freezers | 2026-10-29 (ingested 2026-11-03) | www.nextgov.com | [View Report](https://ti-mindmap-hub.com/report/ddc7aea0-f90e-48c2-b4d7-6e604d9145aa) |
| 8 | Defrost and Disrupt \| An Assessment of Europe’s Refrigeration Attacks | 2026-11-03 | www.sentinelone.com (SentinelLABS) | [View Report](https://ti-mindmap-hub.com/report/a601037c-2fb5-4096-b306-4a692af2677b) |
| 9 | Firmware to Root in 30 Minutes: How AI is Changing Threat Intelligence | 2026-10-13 (ingested 2026-11-03) | claroty.com (Team82) | [View Report](https://ti-mindmap-hub.com/report/85b68a19-c3d0-46ae-9835-6a0fa35af837) |
| 10 | Freeze the Controller, Defrost the Food: Uncovering Vulnerabilities in Danfoss Refrigeration Controllers | 2026-08-09 (ingested 2026-11-03) | claroty.com (Team82) | [View Report](https://ti-mindmap-hub.com/report/72d34263-1eda-48b2-b409-ad6bca2a3083) |
| 11 | European Supermarket Cyberattacks: Hackers Target Freezers | 2026-11-03 | www.blackfog.com | [View Report](https://ti-mindmap-hub.com/report/4d009c0c-ba49-4996-a41d-df0a47d6130d) |
| 12 🆕 | European Refrigeration Controller Exposure: A Second Attack Wave | 2026-11-07 | censys.com | [View Report](https://ti-mindmap-hub.com/report/5afbe45b-45af-4e51-83f5-4366e44f11a9) |
| 13 🆕 | Turning Up the Heat: Inside the Attacks on Europe’s Refrigeration System | 2026-11-07 | unit42.paloaltonetworks.com | [View Report](https://ti-mindmap-hub.com/report/c637aff5-b04f-4bef-a48c-a4984564d286) |
| 14 🆕 | The French Supermarket Attack Is Another Wake-Up Call for Every Critical Industry | 2026-11-07 | www.paloaltonetworks.com | [View Report](https://ti-mindmap-hub.com/report/24311b13-709f-4e33-8351-a5b01321a53b) |
| 15 🆕 | Week 45 2026 Threat Roundup: OT Refrigeration Disruptions, AD CS Domain Hijacking, and the Limits of Password-Based Recovery | 2026-11-08 | aviatrix.ai | [View Report](https://ti-mindmap-hub.com/report/8fe1b04c-7983-41de-a6aa-44ea2e16c3a1) |

---

## 2. Executive Summary

### 2.0a 🆕 Update Highlights (2026-11-09)

A new report ingested on 2026-11-08 (Aviatrix, #15 — a weekly roundup, i.e. a secondary source) was added; the 2026-11-09 TI Mindmap HUB weekly briefing does not cover this topic and no other new relevant articles were found. It reinforces the credential-abuse hypothesis and adds a healthcare angle:

- **No new vulnerability required:** Aviatrix states a "hacktivist campaign" compromised exposed Danfoss and Copeland/Dixell interfaces **protected by weak or default credentials** (MITRE `T1078.001` Default Accounts), with setpoints raised up to 50°C across Belgium, Estonia, Ireland, Luxembourg, the Netherlands, and Sweden; exposure of admin interfaces, weak authentication, insecure remote maintenance, and insufficient IT/OT segmentation formed the attack path. This is consistent with ANSSI's assessment for France and weighs against the CVE chain (`CVE-2025-41450/41451`) as the main driver — though no source has confirmed the entry method for Wave 2.
- **Healthcare / blood supply:** The roundup says French **blood-supply operations were placed at risk** via attacks involving **Coolworld Rentals** and facilities associated with the **French Blood Establishment**. Unit 42 (#13) separately reports French authorities confirmed effects on medical facilities with no evidence of spoiled blood products at the time. Treat the Aviatrix wording as "at risk", not as confirmed product loss; the Coolworld Rentals / Blood Establishment details appear only in this source.
- **Attribution:** Aviatrix does not name the actor and gives no technical evidence; it does not alter the unverified NoName057(16)/Z-Pentest claim reported by Unit 42.
- **New technique mapping:** `T1078.001` (Default Accounts) and `T1565.001` (Stored Data Manipulation — setpoint changes) added to the MITRE table. The other Week 45 topics (AD CS ESC1/ESC8 hijacking, VasyGrek, cryptojacking) are unrelated to refrigeration and are not analyzed here.

### 2.0 🆕 Update Highlights (2026-11-07)

Three newer reports ingested on 2026-11-07 change or extend the original assessment:

- **Claim of responsibility (unverified):** Unit 42 (#13) reports that on **2026-11-03** the pro-Russian hacktivist groups **NoName057(16)** and **Z-Pentest** claimed the attacks via Telegram. No technical evidence links either group to the intrusions, so attribution remains **tentative** — this upgrades the Russian-aligned hypothesis (SentinelLABS, #8) from "credible lead" to "claimed but unverified". Earlier statements that "no actor has claimed responsibility" (#4, #5, #6, #11) predate this claim.
- **Wider Wave 2 scope and medical sector impact:** Unit 42 counts Wave 2 (Nov 1–2) as **100–115 retail locations in at least 10 additional European countries**, and French authorities confirmed effects on refrigeration at **medical facilities** (no evidence of spoiled blood products at the time of reporting).
- **Third-party / supply-chain access path:** Palo Alto Networks (#14) reports that **one victim indicated access originated through a refrigeration equipment supplier** (MITRE `T1199` Trusted Relationship), consistent with the shared-maintainer lead already raised by SentinelLABS for Portugal and Germany. Many refrigeration systems were installed or remotely maintained by third parties and were invisible to internal security teams.
- **Exposure telemetry:** Censys (#12) measured a **53% global decline** in exposed Danfoss StoreView + Copeland/Dixell XWEB hosts (6,695 → 3,124, Oct 9 – Nov 5), but warns that disappearance from scan data does not prove remediation. Unit 42 (#13) identified **>5,000** exposed devices from CERT-FR-named vendors, and Palo Alto (#14) cites **>4,500** management interfaces still reachable a day after the French attack. Copeland/Dixell XWEB exposure (2,420 hosts on Nov 5) is now **3× larger** than Danfoss StoreView (708).
- **Cross-sector read-across:** Palo Alto links the incident to attacks that reportedly locked operators out of water systems in **30+ Minnesota communities** (summer 2026) and cites research that **29% of vulnerabilities are weaponized within 24 hours** of disclosure. Source #14 is vendor-authored; product-specific claims should be validated independently.

### 2.1 Overview

Between October and early November 2026, two major waves of cyber-physical attacks struck commercial refrigeration controllers, supermarket freezers, and food-distribution cold-chain facilities across Europe, following earlier suspected intrusions against U.S. military base commissaries in August 2026. Rather than deploying ransomware or exfiltrating corporate IT data, threat actors directly targeted internet-exposed Operational Technology (OT) and Building Management System (BMS) supervisory controllers—specifically **Danfoss AK-SM 800A / AK-SM 8xxA / AK-SC Series (Danfoss StoreView)**, **Copeland XWEB EVO / XWEB PRO**, and **Dixell XWEB** units.

By accessing remote administration interfaces during overnight and early-morning hours, attackers manipulated operational parameters, forced refrigeration cabinets and walk-in cold rooms into prolonged **defrost cycles**, suppressed temperature alarms, locked out local administrators, and drove freezer temperatures up to **50°C (122°F)**. The resulting thermal excursions caused tens of millions of euros in spoiled meat, dairy, and frozen inventory, forced store closures, triggered localized equipment fires in France, and necessitated physical hardware modifications on legacy controllers in Belgium.

Cross-source correlation across all 15 TI Mindmap HUB reports reveals a systemic OT security crisis in the food distribution and cold-chain sector:

1. **Wave 1 — French Supermarket Sabotage (October 10–13, 2026):** Between 350 and 700 retail locations in France (including Intermarché, Carrefour, Coopérative U, Monoprix, Leclerc, and Netto) suffered overnight refrigeration sabotage; Palo Alto Networks reports temperatures reaching ~50°C within six hours at some sites, and French authorities confirmed effects on medical facilities. Prior to the attack on October 11, France hosted **61% (1,825 hosts)** of all internet-exposed Danfoss StoreView interfaces worldwide, with **63.5% (1,158 hosts)** running firmware older than v4.2.
2. **Inter-Wave Reconnaissance (October 20–30, 2026):** Threat deception provider Lupovis recorded a surge of automated access attempts and default-credential spraying against Danfoss refrigeration controller sensors between October 20 and October 30, peaking on **October 26, 2026**, alongside active enumeration of controller components.
3. **Wave 2 — Pan-European Cold-Chain Expansion (November 1–3, 2026):** Over 100 supermarkets, butcher chains, and grocery stores (Unit 42: 100–115 locations in at least 10 additional countries)—**Belgium** (>50 stores), **Sweden**, **the Netherlands**, **Luxembourg**, **Ireland**, **Estonia**, **Italy**, **Portugal**, **Germany**, and anomalies under investigation in **Finland**—experienced identical overnight temperature manipulation up to 50°C. Affected chains included ICA, Coop, Delhaize, Carrefour, Spar, SuperValu, Selver, and Kesko.
4. **Converging Vectors (Weak/Default Credentials vs. Unpatched CVEs & Shared Maintainers):** While Claroty Team82 disclosed a critical unauthenticated-to-root exploit chain in Danfoss AK-SM 800A controllers (`CVE-2025-41450` + `CVE-2025-41451`) and demonstrated that an AI coding agent could reproduce the full root exploit in **28 minutes for $6**, ANSSI Director Vincent Strubel stated that the French intrusions primarily abused **internet-exposed management interfaces, discontinued End-of-Life (EoL) hardware, and weak or factory-default credentials** (such as `Admin`/`Admin` on XWEB systems), alongside potential **shared third-party HVAC/R maintenance access** observed in Germany and Portugal and a victim-reported **refrigeration-supplier access path** (Palo Alto Networks, 2026-11-07). Censys (2026-11-07) still rates the `CVE-2025-41450` → `CVE-2025-41451` chain a credible mechanism, but none of the sources confirms it was used.

### 2.2 Diagram: Attack & Cold-Chain Sabotage Flow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│           EUROPEAN REFRIGERATION & COLD-CHAIN SABOTAGE ATTACK FLOW           │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. RECONNAISSANCE & TARGET DISCOVERY (Shodan / Censys / Scanning)           │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ • Locate internet-exposed OT supervisory panels (~2,765 → 1,000+ hosts)│  │
│  │ • HTTP Title: "Danfoss StoreView" / "Danfoss – StoreView Web" / "XWEB" │  │
│  │ • Fingerprint firmware via HTTP Last-Modified header & Lupovis probes  │  │
│  └───────────────────────────────────┬────────────────────────────────────┘  │
│                                      │                                       │
│  2. INITIAL ACCESS (3 Parallel Paths)▼                                       │
│  ┌────────────────────────┐ ┌──────────────────────┐ ┌────────────────────┐  │
│  │ Path A: Credential     │ │ Path B: Vulnerability│ │ Path C: Third-Party│  │
│  │ Abuse (Primary in Wild)│ │ Exploitation Chain   │ │ Maintenance Pivot  │  │
│  │ • Exposed Web / SSH    │ │ • CVE-2025-41450     │ │ • Shared HVAC/R    │  │
│  │ • Default "Admin/Admin"│ │   (xml.cgi date code)│ │   contractor VPNs, │  │
│  │ • Weak passwords on    │ │ • CVE-2025-41451     │ │   cellular routers,│  │
│  │   EoL XWEB EVO / AK-SC │ │   (SMTP 0x1be1 RCE)  │ │   AnyDesk/jump host│  │
│  └───────────┬────────────┘ └──────────┬───────────┘ └─────────┬──────────┘  │
│              └─────────────────────────┼───────────────────────┘             │
│                                        │                                     │
│  3. INHIBIT RESPONSE & DEFENSE EVASION ▼                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ • Execute overnight / early morning (00:00–05:00) to delay response    │  │
│  │ • Change administrator passwords / lock out local store staff (T1531)  │  │
│  │ • Create rogue local profiles & modify alarm routing/thresholds (T0838)│  │
│  │ • Suppress email/SMS notifications & manipulate telemetry view (T0878) │  │
│  │ • Optional DoS via Nginx headers.conf crash of sm_app (CVE-2025-41452) │  │
│  └───────────────────────────────────┬────────────────────────────────────┘  │
│                                      │                                       │
│  4. IMPAIR PROCESS CONTROL           ▼                                       │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ • Force refrigeration racks & cold rooms into continuous DEFROST mode  │  │
│  │ • Override temperature setpoints up to +50°C (+122°F) (T0836 / T0855)  │  │
│  │ • Alter relay activation rules, compressor schedules & fan controls    │  │
│  └───────────────────────────────────┬────────────────────────────────────┘  │
│                                      │                                       │
│  5. PHYSICAL & ECONOMIC IMPACT       ▼                                       │
│  ┌────────────────────────┐ ┌──────────────────────┐ ┌────────────────────┐  │
│  │ Cold-Chain Breakdown   │ │ Financial & Retail   │ │ Safety & Hardware  │  │
│  │ • Spoiled meat, dairy, │ │ Disruption           │ │ Consequences       │  │
│  │   and frozen stock     │ │ • 700+ French stores │ │ • Localized store  │  │
│  │ • Mandatory food-safety│ │ • 100+ stores in 9+  │ │   fires in France  │  │
│  │   disposal across EU   │ │   EU nations         │ │ • Physical hardware│  │
│  │ • 6 U.S. military base │ │ • Tens of millions € │ │   rewiring needed  │  │
│  │   commissaries hit     │ │   in inventory loss  │ │   on legacy units  │  │
│  └────────────────────────┘ └──────────────────────┘ └────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Attribution & Threat Actor Landscape

Across the analyzed reports, **no government or law-enforcement agency has attributed** the October–November 2026 European supermarket attacks (the Paris Prosecutor's Office and Belgium's Federal Prosecutor have not issued formal attribution). 🆕 **Update (2026-11-07):** Unit 42 (Report #13) reports that on **2026-11-03** the pro-Russian hacktivist groups **NoName057(16)** and **Z-Pentest** claimed responsibility via Telegram; the claim is **unverified** and no technical evidence ties either group to the intrusions. Reports #4, #5, #6, and #11 (published before or without reference to the claim) state that no actor had claimed responsibility. Cross-source intelligence highlights three distinct investigative clusters and historical precedents:

| Cluster / Hypothesis | Suspected Actors | Target Scope | Evidence & Analytical Assessment |
|---|---|---|---|
| **Cluster 1: Russian-Aligned OT Hacktivists / GRU-Linked Proxies** | **CyberArmyofRussia_Reborn (CARR)**, **Z-Pentest**, **NoName057(16)** | European supermarkets & Western OT/ICS infrastructure | **🆕 Unit 42 (Report #13):** NoName057(16) and Z-Pentest **claimed responsibility on Telegram on 2026-11-03** (unverified; no technical evidence provided; motive tentatively ideological disruption and economic impact during the holiday shopping period). **SentinelLABS (Report #8)** identifies CARR, Z-Pentest, and NoName057(16) as credible leads. Z-Pentest and NoName057(16) previously claimed a joint refrigeration intrusion against a Spanish supermarket. In November 2024, the U.S. DOJ attributed an attack on a Los Angeles meat-processing facility (causing meat spoilage and an ammonia leak) to CARR. Targeting everyday civilian infrastructure in Ukraine-supporting European states aligns with Russian hybrid disruption doctrine. Hacktivist claims are frequently opportunistic and can overstate access. |
| **Cluster 2: Iran-Linked Cyber Actors** | **Unnamed Iran-Nexus Actors** | U.S. Military Base Commissaries (~6 bases, late August 2026) | **Nextgov/FCW (Report #7)** and **SentinelLABS (Report #8)** report that U.S. Cyber Command and DoD law enforcement suspect Iran-linked hackers in late-August 2026 freezer disruptions at six U.S. military commissaries, paralleling Iranian targeting of water-treatment OT. French authorities are cooperating with U.S. investigators, though no direct link to the European retail waves is confirmed. |
| **Cluster 3: Opportunistic / Copycat / Multi-Actor Convergence** | **Unidentified Refrigeration Controller Attackers** | Global internet-exposed Danfoss, Copeland & Dixell panels | **Censys (Reports #5, #6)**, **The Record (Report #4)**, and **BlackFog (Report #11)** note that because thousands of legacy controllers sit exposed online with default credentials or public CVEs—and AI tools can weaponize firmware in under 30 minutes (**Claroty Report #9**)—multiple independent actors or copycats may be exploiting the same weak attack surface simultaneously. |

**Historical Lineage of Refrigeration Attacks:**
- **2022 (Russia & Israel):** Danfoss documented cyberattacks affecting **16 supermarkets in Russia** (shortly after the invasion of Ukraine) and **~40 supermarkets in Israel**, where devices lacked firewall or VPN protection.
- **November 2024 (United States):** CARR compromised refrigeration controls at a Los Angeles meat-processing plant, spoiling inventory and triggering a hazardous **ammonia leak**.
- **Late August 2026 (United States):** Freezers malfunctioned at **six U.S. military base commissaries** in suspected Iran-linked intrusions.
- **October 10–13, 2026 (France — Wave 1):** **350 to 700 French retail stores** hit overnight; units forced into defrost mode up to 50°C, causing widespread food spoilage and localized fires.
- **November 1–3, 2026 (Pan-Europe — Wave 2):** **100+ stores across 9+ European countries** (Belgium, Sweden, Netherlands, Luxembourg, Ireland, Estonia, Italy, Portugal, Germany, and anomalies in Finland) hit overnight with identical 50°C temperature manipulation.

---

## 3. Detailed Cross-Source Analysis

### 3.1 Converging Intelligence Across All 11 Sources

- **Living-off-the-Land in OT (No Custom Malware Required):** All sources agree that attackers did not need bespoke OT wiper malware. Commercial refrigeration supervisory controllers are designed to centralize temperature setpoints, defrost schedules, compressor relays, and alarm routing. Once administrative access is obtained, legitimate built-in web functions are sufficient to turn cooling units into heaters (up to 50°C) and silence alarms.
- **Overnight Execution Timing:** Both Wave 1 (Sunday night October 11–12) and Wave 2 (Sunday/Monday night November 1–3) were executed during overnight or early-morning hours when stores were unstaffed, maximizing thermal soak time and ensuring perishable stock crossed food-safety thresholds before morning shifts arrived.
- **Multi-Vendor Legacy Debt:** While early press coverage focused solely on Danfoss, official alerts from **CERT-FR (`CERTFR-2026-ALE-012`)**, **CSIRT Italia (`BL01/261013/CSIRT-ITA`)**, **Copeland (`XWEB Advisory`)**, and **The Record** confirm that **Danfoss (AK-SM / AK-SC / StoreView)**, **Copeland (XWEB EVO / PRO)**, and **Dixell (XWEB)** controllers were all impacted or at high risk due to End-of-Life (EoL) status and direct internet exposure.
- **Irreversible Physical & Food-Safety Impact:** **CSIRT Italia (Report #3)** and **Copeland (Report #1)** emphasize a critical cold-chain principle: restoring display temperatures to normal does **not** render food safe once thermal limits have been breached, and manipulated supervisory displays (`T0832 Manipulation of View`) cannot be trusted without physical thermometer verification. Furthermore, Belgian contractor **Sabcobel (Report #4)** revealed that around 20 affected legacy units in Belgium could not be secured via software alone and required **physical on-site hardware modifications**.

### 3.2 Diverging Perspectives & Nuances

- **Exploited CVEs vs. Weak Passwords:** Early technical commentary pointed to Claroty Team82's August 2026 disclosure of Danfoss AK-SM 800A vulnerabilities (`CVE-2025-41450`, `CVE-2025-41451`, `CVE-2025-41452`). However, **SentinelLABS (Report #8)** highlights that ANSSI Director Vincent Strubel attributed the French compromises primarily to **exposed administration interfaces combined with weak or default passwords** rather than zero-day or complex exploit chains. Conversely, **Censys (Reports #5, #6)** notes that **63.5% of exposed French Danfoss hosts** on October 11 were running firmware below v4.2, leaving them simultaneously vulnerable to the trivial date-based `CVE-2025-41450` authentication bypass.
- **Direct Internet Exposure vs. Third-Party Contractor Pivot:** While **Censys**, **CERT-FR**, and **Copeland** focus on controllers exposed directly via port forwarding, DMZ placement, or public IPv4 addresses, **SentinelLABS (Report #8)** and **CSIRT Italia (Report #3)** surface a second critical vector: **shared third-party maintenance providers**. Operators in **Germany and Portugal** reported that affected refrigeration systems were managed by external contractors with remote access across multiple retail chains, raising the possibility of supply-chain/contractor-gateway compromise alongside direct Shodan/Censys scanning. 🆕 **Palo Alto Networks (Report #14)** adds that one victim indicated access originated via a refrigeration equipment supplier, but provides no technical evidence; no common compromised provider has been established.
- 🆕 **Which vendor family is the larger remaining exposure?** Earlier reports centered on Danfoss StoreView. Censys' 2026-11-07 sitrep (Report #12) shows that after the 53% drop, **Copeland/Dixell XWEB (2,420 hosts) outnumbers Danfoss StoreView (708 hosts) roughly 3:1**, and that XWEB exposure stayed flat through October and only fell after November 2. XWEB EVO is end-of-service with no patch path, so residual risk is concentrated in XWEB and legacy AK-SC units rather than in patchable AK-SM firmware.
- 🆕 **Exposure decline ≠ remediation:** Censys notes the first (France, Oct 13–15) and second (Nov 2 onward, ~30% across 32–36 countries) declines align with attacks and alerts, but devices may have been firewalled, powered down, or readdressed while still vulnerable. Censys' Oct-11 global figure for Danfoss StoreView (3,004) differs slightly from the 2,991 derived from the earlier Censys reports (#5/#6) because of differing measurement windows and host de-duplication; both are cited as published.
- 🆕 **Attribution confidence:** The Telegram claim by NoName057(16)/Z-Pentest (Report #13) coexists with SentinelLABS' caution that public descriptions of CARR, Z-Pentest, and NoName057(16) are inconsistent (a multinational advisory describes Z-Pentest as a separate group; a DOJ announcement describes CARR as also known as Z-Pentest) and that similar outcomes do not prove a single campaign. Aviatrix (Report #15) labels Wave 2 a "hacktivist campaign" without naming an actor or providing evidence.
- 🆕 **Vulnerability chain vs. default credentials (Wave 2):** Aviatrix (#15) states no novel software vulnerability was needed and cites weak/default credentials on exposed Danfoss and Copeland/Dixell interfaces, which matches ANSSI's French assessment and Lupovis' observed default-credential spraying (#11). Censys (#12) and Claroty (#9/#10) still regard `CVE-2025-41450` + `CVE-2025-41451` as a plausible path. No source has confirmed the actual Wave 2 entry method; the credential-abuse hypothesis currently has the most supporting statements.

---

## 4. Technical Details

### 4.1 Affected Platforms & Architecture

| Vendor | Product Family | Role in Cold Chain | Support & Vulnerability Status |
|---|---|---|---|
| **Danfoss** | **AK-SM 800A / AK-SM 8xxA Series** (`Danfoss StoreView` / `StoreView Web`) | Centralized supermarket & warehouse refrigeration rack, cabinet, cold-room, and lighting/HVAC controller | Supported; vulnerable prior to firmware **R4.3.1** (`CVE-2025-41450` fixed in `4.2`; `CVE-2025-41451` & `CVE-2025-41452` fixed in `4.3.1`; current release **5.3.2**) |
| **Danfoss** | **AK-SC Series** (e.g., AK-SC 255 / 355) & legacy **SMG09** builds | Legacy system managers and supervisory refrigeration controllers | **End-of-Life (EoL)**; no security patches available; requires immediate network isolation or hardware replacement |
| **Copeland / Dixell** | **XWEB EVO Series** (e.g., XWEB 300D / 500D / 500B / 3000 / 5000 EVO) | Supervisory controller for commercial refrigeration, setpoint management, defrost scheduling, and alarm routing | **End-of-Service (EoL)**; vulnerable to undisclosed remote access flaw + ships with factory default credentials **`Admin` / `Admin`** and no password-policy enforcement |
| **Copeland / Dixell** | **XWEB PRO Series** | Active generation of XWEB refrigeration and HVAC supervisory controllers | Actively maintained (recommended migration target for XWEB EVO), but also ships with factory default **`Admin` / `Admin`** credentials if unconfigured |

#### Danfoss AK-SM 800A Internal Web Architecture (per Claroty Team82, Report #10)
When an HTTP/HTTPS request reaches an exposed Danfoss AK-SM 800A controller:
1. **External Nginx Reverse Proxy:** Terminates external HTTP/S connections and routes `.cgi` requests to the FastCGI binary `sm_fcgi_app`.
2. **FastCGI Handler (`sm_fcgi_app`):** Parses request routing rules from `sm_fcgi_app.conf` and forwards XML API payloads via `forward_xml_request` to an internal loopback Nginx listener.
3. **Core Application Binary (`sm_app` — 67 MB binary):** Hosts the `Task_Web` service, which parses XML actions (such as `xml.cgi` with `action="getauth"` or `action="load_nginx_headers"`), manages user authentication, updates configuration items (such as item `0x1be1`), and issues physical control commands to connected refrigeration cabinets and compressors.

### 4.2 Vulnerability Analysis (Danfoss & Copeland/Dixell)

| Identifier | Affected Product | Type / CWE | CVSS / Risk | Technical Root Cause & Exploitation Mechanism | Fixed Version |
|---|---|---|---|---|---|
| **CVE-2025-41450** | Danfoss AK-SM 8xxA Series (`< 4.2`) | Authentication Bypass (`CWE-305`) | **8.2 HIGH** (EPSS: 61st pct) | Undocumented **"code-of-the-day"** backdoor mechanism in `xml.cgi` (`action="getauth"`). Supplying specific request attributes diverts authentication from password verification to `check_code_of_day()`, which validates a predictable daily code computed solely from the controller's current calendar date. Allows unauthenticated attackers to obtain a full administrator session. | Firmware **4.2+** (Recommended: **R4.3.1+**) |
| **CVE-2025-41451** | Danfoss AK-SM 8xxA Series (`< 4.3.1`) | OS Command Injection (`CWE-77`) | **HIGH / CRITICAL** (EPSS: 91st pct) | Post-authenticated command injection in the alarm-to-mail (SMTP) configuration feature. The email authentication password field (internal item ID **`0x1be1`**) is concatenated directly into an OS shell command without sanitization. Chaining `CVE-2025-41450` + `CVE-2025-41451` yields **unauthenticated root Remote Code Execution (RCE)**. | Firmware **R4.3.1+** |
| **CVE-2025-41452** | Danfoss AK-SM 8xxA Series (`< 4.3.1`) | External Control of Configuration / DoS (`CWE-15`) | **MEDIUM / HIGH** (EPSS: 60th pct) | Post-authenticated Nginx configuration injection via `action="load_nginx_headers"`. Allows an authenticated user to overwrite `headers.conf` and reload the external Nginx server at runtime with arbitrary routing directives. Requests to a crafted route trigger an unhandled exception in `sm_app`, crashing the web service (repeatable DoS). | Firmware **R4.3.1+** |
| **Copeland Bulletin (Oct 14, 2026)** | Copeland / Dixell **XWEB EVO** (All versions) | Unspecified Auth / Exposure Flaw + Default Credentials | **HIGH / CRITICAL** (EoL — Unpatched) | Discontinued XWEB EVO supervisory controllers suffer from an undisclosed vulnerability allowing unauthorized remote access when exposed to the internet, compounded by factory default credentials (`Admin` / `Admin`), lack of configurable password complexity policies, and only a 5-minute lockout after 5 failed attempts. | **No patch (EoL)** — Migrate to **XWEB PRO** & isolate immediately |

### 4.3 AI-Accelerated Exploit Reproduction (Claroty Team82 Experiment, Report #9)

Following the October 11–12 French supermarket attacks, Claroty Team82 conducted a landmark experiment to measure how quickly modern AI coding agents could weaponize public OT vulnerability disclosures:
- **Setup:** Researchers used **Anthropic Claude Sonnet 4.6** (in medium-reasoning mode) inside the **Cursor** IDE, providing only public CVE descriptions (`CVE-2025-41450`, `CVE-2025-41451`, `CVE-2025-41452`), publicly downloadable Danfoss firmware (available from Danfoss's website without login or encryption), and a **Ghidra MCP** integration to decompile the 67 MB `sm_app` binary.
- **Outcome:** After a single human correction when the agent initially misidentified the `CVE-2025-41450` code-of-the-day path, the AI agent reverse-engineered the daily code algorithm, reproduced all three CVEs, and chained `CVE-2025-41450` + `CVE-2025-41451` to achieve **unauthenticated root RCE on a physical lab controller in 28 minutes at a total API cost of ~$6**.
- **Strategic Implication:** Security-by-obscurity in industrial and building-control firmware is obsolete. Once firmware and CVE summaries are public, low-resourced threat actors can generate working OT exploits in minutes.

### 4.4 Internet Exposure & Firmware Telemetry (Censys ARC Analysis, Reports #5 & #6)

Censys researchers tracked global internet exposure of `Danfoss StoreView` and `Danfoss – StoreView Web` interfaces across both attack waves, fingerprinting exact firmware versions by matching the HTTP `Last-Modified` header of `html/index.html` against official Danfoss `.spk` firmware build timestamps:

#### French & Global Exposure Drop (Wave 1 to Wave 2)
- **August 2026 Baseline (Claroty / Censys):** **2,765** publicly exposed Danfoss StoreView hosts globally.
- **October 11, 2026 (Wave 1 Outbreak):** **2,991** exposed hosts globally, with **France hosting 61% (1,825 hosts)**—of which **1,158 (63.5%)** ran firmware `< 4.2` (vulnerable to all 3 CVEs), **191 (10.5%)** ran `4.2.4` (vulnerable to RCE/DoS), and only **475 (26.0%)** ran patched `>= 4.3.1`.
- **October 14, 2026 (Post-CERT-FR Alert):** French exposure dropped by **71%** to **537 hosts** (while rest-of-world dropped only 17%, from 1,166 to 966). Because patched and unpatched hosts disappeared at identical rates, Censys concluded operators **disconnected controllers from the internet** rather than patching them in place.
- **November 2, 2026 (Wave 2 Outbreak):** Global exposure stood at **~1,000+ hosts**, with France down to **220 hosts** (88% reduction from October 11).

#### Country-by-Country Firmware Posture (November 2, 2026 — Censys Report #6)

| Country | Exposed Hosts (Oct 11) | Exposed Hosts (Nov 2) | Patched (`>= 4.3.1`) | Partially Patched (`4.2.4`) | Fully Vulnerable (`< 4.2`) | Confirmed Retail / Cold-Chain Incidents |
|---|---|---|---|---|---|---|
| **France** | 1,825 | 220 | 41% | 13% | 45% | **Wave 1 (~350–700 stores):** Intermarché, Carrefour, Coopérative U, Monoprix, Leclerc, Netto |
| **Belgium** | — | 138 | 68% | 4% | 28% | **Wave 2 (>50 stores + ~20 Sabcobel units):** Delhaize, Carrefour, Colruyt, butcher chains (€15k loss at one shop) |
| **Netherlands** | — | 51 | 37% | 22% | 41% | **Wave 2:** Multiple grocery retailers reported overnight freezer heating |
| **Sweden** | — | 50 | 58% | 4% | 38% | **Wave 2:** Limited number of ICA and Coop stores (NCSC-SE responding) |
| **Luxembourg** | — | 6 | 67% (4 hosts) | — | 33% (2 hosts) | **Wave 2:** Multiple supermarket locations impacted |
| **Ireland** | — | 3 | 67% (2 hosts) | — | 33% (1 host) | **Wave 2:** SuperValu and Spar stores impacted |
| **Estonia** | — | 2 | 100% (2 hosts) | 0% | 0% | **Wave 2:** Selver / legacy Danfoss controller compromised via contractor report |
| **Italy, Portugal, Germany, Finland** | — | Reported in global tail | Varies | Varies | Varies | **Wave 2:** Recent events in Italy prompted CSIRT-ITA republication on Nov 3; Portugal & Germany noted shared maintenance links; Finland investigating anomalies |
| **Poland & Romania** | High (Top 12) | High | < 20% | — | **81% (PL) / 80% (RO) `< 4.3.1`** | High-risk unpatched exposure identified by Censys |

*Note on Global Firmware Distribution:* Across all exposed controllers globally in October 2026, the most common versions were legacy **v3.3.0 (560 hosts)**, patched **v4.3.1 (511 hosts)**, and legacy **v3.2.6 (437 hosts)**, alongside obsolete 2020–2021 `SMG09` builds and versions `3.0.12`, `3.1.11`, `4.0.14`, and `4.1.4`—even though current Danfoss firmware was **v5.3.2**.

#### 🆕 Combined Exposure Trend — Danfoss StoreView + Copeland/Dixell XWEB (Censys sitrep, Report #12)

| Metric | Oct 9 | Nov 5 | Change |
|---|---|---|---|
| **Total exposed hosts (both families)** | 6,695 | 3,124 | **−53%** |
| **Danfoss StoreView** | 3,004 | 708 | **−76%** |
| **Copeland/Dixell XWEB** | 3,708 | 2,420 | **−35%** |
| **France — Danfoss StoreView** | 1,841 (Oct 13) → 497 (Oct 15) | 209 | −89% from peak |

- **Phase 1 (Oct 11–15):** concentrated in France. **Phase 2 (from Nov 2):** broader — Danfoss ≈ −30% across 32 countries, Copeland ≈ −29% across 36 countries.
- **Copeland/Dixell XWEB geography:** Italy led with **366** hosts, Greece **209**, with a long tail of **708** hosts across other European countries.

#### 🆕 Global Exposure of CERT-FR-Named Vendors (Unit 42 Cortex Xpanse, Report #13)

| Country | Exposed devices | | Country | Exposed devices |
|---|---|---|---|---|
| United States | 740 | | France | 234 |
| China | 625 | | Spain | 220 |
| Italy | 370 | | Greece | 177 |
| Germany | 262 | | Turkey / Brazil | 153 / 137 |

Total **>5,000** exposed devices (exposure ≠ vulnerability/compromise). France fell from **1,853** (Oct 1–15) to **558** (Oct 16–31) to **316** (Nov 1–6). Palo Alto Networks (Report #14) separately cites **>4,500** related management interfaces still reachable over a day after the French attack. Counts differ across vendors because of different fingerprints, vendor scopes, and measurement dates.

---

## 5. Detection Opportunities & Hardening Guidance

### 5.1 Attack Surface & Exposure Discovery

Defenders should immediately audit external IP space, NAT/port-forwarding rules, DMZ segments, and cellular/4G/5G maintenance routers for exposed refrigeration management panels:

- **Censys Search Query (Danfoss StoreView):**
  ```text
  host.services.endpoints.http.html_title = "Danfoss StoreView" or host.services.endpoints.http.html_title = "Danfoss – StoreView Web"
  ```
- **External Cellular Verification (Copeland / Dixell XWEB):** Test reachability of XWEB web and SSH interfaces from an external network (e.g., mobile phone with Wi-Fi disabled). The XWEB login page must **never** be reachable from the public internet.
- **Firmware Verification Caveat:** Do **not** rely on the version number printed on the Danfoss login web page (which often reflects only the web UI package). Verify the true firmware version locally or via the HTTP `Last-Modified` header of `html/index.html` (for official patched firmware `SM800A-4.3.1.spk`, `html/index.html` bears timestamp `2025-07-31 08:18:58 UTC`).

### 5.2 Application & Network Detection Rules (Danfoss AK-SM 800A)

- **CVE-2025-41450 (Code-of-the-Day Auth Bypass):** Inspect HTTP/HTTPS logs on the external Nginx proxy and `sm_fcgi_app` for requests to `/xml.cgi` with `action="getauth"` containing undocumented XML attributes or producing administrative logins not tied to known operator accounts.
- **CVE-2025-41451 (SMTP Command Injection):** Audit configuration changes to item **`0x1be1`** (SMTP email authentication password) for shell metacharacters (`;`, `|`, `&`, `` ` ``, `$()`), unexpected outbound connections from the controller OS, or anomalous child processes spawned by `sm_app`.
- **CVE-2025-41452 (Nginx Config Injection & DoS):** Alert on any requests invoking `action="load_nginx_headers"`, modifications to `headers.conf`, runtime Nginx reload events, or repeated crashes/restarts of the `sm_app` / `Task_Web` service.

### 5.3 Behavioral, OT Process & Configuration Detections (All Controllers)

Because attackers primarily abuse legitimate supervisory functions, **CSIRT Italia (`BL01/261013/CSIRT-ITA`)**, **CERT-FR (`CERTFR-2026-ALE-012`)**, and **Copeland** mandate behavioral and configuration auditing:

1. **Thermal & Defrost Process Anomalies:**
   - Immediate high-priority alerting on refrigeration or freezer setpoints modified above safe thresholds (especially setpoints raised toward **+50°C / +122°F**).
   - Unscheduled, prolonged, or simultaneous **defrost cycle activations** across multiple cabinets or stores, particularly between **00:00 and 06:00 local time**.
   - Discrepancies between supervisory HMI displayed temperatures and independent physical probes (`T0832 Manipulation of View`).
2. **Account, Lockout & Alarm Tampering:**
   - Unexpected administrator password changes locking out local store staff (`T1531`).
   - Presence of unknown local user accounts or profiles on XWEB or AK-SM units (`T1136.001`).
   - Disabled alarm categories, altered relay activation rules, modified SMTP/DNS/gateway settings, or removed SMS/email alert recipients (`T0838` / `T0878`).
3. **90-Day Cross-Layer Log Correlation (CSIRT-ITA Guidance):**
   - Preserve and correlate up to **90 days** of controller, SCADA/HMI, VPN, firewall, NAT, and remote-support logs prior to performing factory resets.
   - Audit third-party HVAC/R maintenance accounts, shared contractor VPN tunnels, and always-on store workstations running remote-support tools (**AnyDesk**, **TeamViewer**).
   - 🆕 Alert on access to refrigeration/BMS interfaces from supplier, contractor, or unfamiliar remote-management networks and outside approved service windows (Palo Alto Networks, Report #14); require supplier access to be time-boxed, logged, and revoked after each job.
4. 🆕 **OT Protocol & Process Telemetry Correlation (Palo Alto Networks, Report #14):**
   - Baseline legitimate controller communications and alert on abnormal **BACnet, Modbus, or EtherNet/IP** commands, newly exposed management ports, and lateral traffic between process zones that do not normally interact.
   - Correlate network events with physical telemetry (temperature trend, defrost-cycle duration, command timing, controller state) so malicious changes are detected before spoilage or fire. Use virtual patching / inline exploit prevention for unsupported controllers while replacement is planned.
   - Note: this guidance is vendor-authored; product-specific claims should be validated independently.

### 5.4 Remediation, Recovery & Hardening Playbook

| Phase | Action Item | Technical Details & Vendor Guidance |
|---|---|---|
| **1. Immediate Containment** | **Remove Public Internet Exposure** | Delete all NAT, port-forwarding, and DMZ rules exposing Danfoss (`AK-SM`/`AK-SC`) or Copeland/Dixell (`XWEB`) web or SSH interfaces. Disconnect WAN links on dedicated refrigeration routers if necessary. *Note (CERT-FR): Verify insurance and maintenance contract clauses regarding telemetry interruption.* |
| **2. Forensics & Physical Safety** | **Preserve Evidence & Check Food Safety** | Capture screenshots of users, profiles, network, alarm, and setpoint pages before resetting. Physically measure cabinet/product temperatures with independent instruments; have qualified food-safety personnel inspect all inventory exposed to thermal anomalies. |
| **3. Emergency Recovery** | **Restore Access & Known-Good Configs** | • **Danfoss:** Reboot or factory-reset compromised controllers (`CERTFR-2026-ALE-012`), reconfigure from offline verified backups, and set Danfoss Security Level to **`Strict`**. <br>• **Copeland XWEB EVO:** If locked out of `Admin`, press **`CTRL+ALT`** on the XWEB login screen to display the device MAC address and current date, and contact **`ColdChain.TechnicalServices@copeland.com`** for temporary recovery access. Restore pre-incident backup and send a test alarm. |
| **4. Patching & EoL Migration** | **Upgrade Firmware or Replace Hardware** | • Upgrade **Danfoss AK-SM 800A / 8xxA** to firmware **R4.3.1 or later** (preferably **v5.3.2**). <br>• Migrate End-of-Life **Copeland/Dixell XWEB EVO** to **XWEB PRO** and retire/isolate EoL **Danfoss AK-SC / legacy SMG09** units (applying physical hardware lockouts where software fixes are unavailable, as performed in Belgium). |
| **5. Identity & Network Hardening** | **Eliminate Default Credentials & Segment OT** | • Immediately replace factory default **`Admin` / `Admin`** credentials on all XWEB EVO/PRO units and default passwords on Danfoss sensors. Enforce 12+ character unique passwords with symbols and enable password-policy controls on XWEB PRO.<br>• Place refrigeration OT on a dedicated **VLAN** segregated from corporate IT, POS, and guest Wi-Fi.<br>• Require **MFA-protected enterprise VPN** or hardened jump hosts for third-party contractors, restrict remote accounts to **view-only** where possible, and remove unauthorized AnyDesk/TeamViewer agents. |

---

## 6. Conclusion

The October–November 2026 cyberattacks against European supermarket refrigeration controllers and cold-chain facilities represent a watershed moment for Operational Technology security in the retail and food-distribution sectors. Across more than **800 impacted locations in at least 10 European countries** (plus six U.S. military commissaries and, per French authorities, some medical facilities), adversaries demonstrated that catastrophic physical and financial disruption—spoiling millions of euros in perishable food and triggering store fires—can be achieved overnight without deploying a single line of custom malware.

The convergence of thousands of internet-exposed supervisory interfaces (`Danfoss StoreView`, `Copeland/Dixell XWEB`), widespread End-of-Life hardware lacking security updates until the **EU Cyber Resilience Act (CRA)** takes full effect in **December 2027**, unchanged factory credentials (`Admin`/`Admin`), shared third-party maintenance pathways, and AI coding agents capable of turning public firmware into working root exploits in **28 minutes for $6** has permanently eliminated obscurity as a defense. Food distribution, cold-chain logistics, and retail operators must treat refrigeration and BMS controllers as critical infrastructure: immediately severing direct internet exposure, enforcing strict IT/OT VLAN segmentation and MFA-backed contractor access, upgrading Danfoss firmware to `R4.3.1+` (`5.3.2`), and accelerating the retirement of unsupported legacy controllers.

---

## 7. Indicators of Compromise & Exposure (IoC List)

Because the attacks leveraged built-in supervisory management functions over exposed interfaces rather than deploying persistent malware payloads, no attacker C2 IP addresses or malware hashes have been publicly released. Defenders should hunt using the following **application-level exploit artifacts, exposure fingerprints, reference hashes, and behavioral IoCs** consolidated from all 15 reports.

### 7.1 Application & Protocol Exploit Artifacts (Danfoss & Copeland/Dixell)

| Type | Value / Artifact | Platform | Description |
|---|---|---|---|
| **CGI Endpoint** | `/xml.cgi` (`action="getauth"`) | Danfoss AK-SM 800A | Target endpoint for `CVE-2025-41450`; inspect for undocumented XML attributes triggering `check_code_of_day` |
| **CGI Action** | `action="load_nginx_headers"` | Danfoss AK-SM 800A | Target operation for `CVE-2025-41452` allowing runtime replacement of Nginx `headers.conf` |
| **Config Parameter** | Item `0x1be1` (SMTP password field) | Danfoss AK-SM 800A | Target field for `CVE-2025-41451` OS shell command injection |
| **Config File** | `headers.conf` / `sm_fcgi_app.conf` | Danfoss AK-SM 800A | Nginx configuration files; inspect `headers.conf` for unauthorized routing directives |
| **Process / Binary** | `sm_app` (`Task_Web`) / `sm_fcgi_app` | Danfoss AK-SM 800A | Core 67 MB application binary and FastCGI handler; repeated crashes indicate `CVE-2025-41452` DoS |
| **Default Credential** | Username: `Admin` / Password: `Admin` | Copeland / Dixell XWEB EVO & PRO | Factory default administrator credential pair shipped on XWEB supervisory controllers |
| **Recovery Keystroke** | `CTRL+ALT` on XWEB login page | Copeland / Dixell XWEB EVO | Displays device MAC address and date for emergency lockout recovery with Copeland support |

### 7.2 Exposure Fingerprints & Reference Hashes

| Type | Value | Description |
|---|---|---|
| **Censys Query** | `host.services.endpoints.http.html_title = "Danfoss StoreView" or host.services.endpoints.http.html_title = "Danfoss – StoreView Web"` | Identifies internet-exposed Danfoss StoreView management interfaces |
| **HTTP Header Fingerprint** | `Last-Modified: 2025-07-31 08:18:58 UTC` (on `html/index.html`) | Indicates Danfoss AK-SM 800A firmware `4.3.1` (first release patching all three CVEs) |
| **SHA-256 (Benign Reference)** | `5a19ee33d9d9fa26302bbf2b1875475c9e97979528fd382e87de39a645b96af2` | Official legitimate Danfoss update package `SM800A-4.3.1.spk` (for integrity verification) |
| **Vulnerable Firmware Versions** | Danfoss `< 4.2` (`3.0.12`, `3.1.11`, `3.2.6`, `3.3.0`, `4.0.14`, `4.1.4`, `SMG09` 2020–2021) | Vulnerable to unauthenticated date-code bypass (`CVE-2025-41450`), RCE (`CVE-2025-41451`), and DoS (`CVE-2025-41452`) |
| **Partially Vulnerable Firmware** | Danfoss `4.2.4` | Patched against `CVE-2025-41450`, but remains vulnerable to `CVE-2025-41451` and `CVE-2025-41452` |
| **Patched Firmware Versions** | Danfoss `>= R4.3.1` (current: `5.3.2`) | Remediates `CVE-2025-41450`, `CVE-2025-41451`, and `CVE-2025-41452` |

### 7.3 Behavioral & OT Process Indicators

| Indicator Category | Behavioral / Configuration Anomaly | Confidence |
|---|---|---|
| **Thermal Sabotage** | Freezer or cabinet temperature setpoints remotely raised to **~50°C (122°F)** or forced into continuous **defrost mode** | HIGH |
| **Off-Hours Execution** | Remote administrative logins or parameter changes between **00:00 and 06:00 local time** (especially Sunday/Monday nights) | HIGH |
| **Pre-Attack Scanning** | Credential-spraying (factory defaults) and component enumeration against Danfoss sensors (observed by Lupovis Oct 20–30, peaking **Oct 26, 2026**) | MEDIUM |
| **Administrator Lockout** | Legitimate store/maintenance administrators unable to log in; unexpected changes to `Admin` password | HIGH |
| **Alarm Suppression** | Missing, disabled, or reassigned alarm categories; altered SMTP/SMS recipients or relay activation rules | HIGH |
| 🆕 **Supplier / Third-Party Access** | Logins to refrigeration or BMS interfaces from supplier, contractor, or unfamiliar remote-management networks, or outside approved service windows | MEDIUM |
| 🆕 **OT Protocol Anomalies** | Abnormal BACnet / Modbus / EtherNet/IP commands, newly exposed management ports, unexplained controller reboots or lockouts | MEDIUM |
| 🆕 **Default / Shared Credential Logins** | Successful logins to Danfoss or Copeland/Dixell interfaces with default or shared credentials; remote connections from unknown external addresses or unusual geographies; loss of expected telemetry across multiple controllers (Aviatrix, Report #15) | MEDIUM |
| **Network Config Tampering** | Unauthorized modifications to controller gateway, DNS, NTP, or mail-server settings; unapproved NAT/DMZ rules | HIGH |

### 7.4 Vulnerability & Official Advisory Identifiers

| Identifier | Issuing Organization | Date | Scope |
|---|---|---|---|
| **CVE-2025-41450** | Danfoss / Claroty Team82 (`DSA-2025-03-01`) | 2025-05-08 / 2026-08-09 | Danfoss AK-SM 8xxA Authentication Bypass (`< 4.2`, CVSS 8.2) |
| **CVE-2025-41451** | Danfoss / Claroty Team82 | 2025-08-22 / 2026-08-09 | Danfoss AK-SM 8xxA SMTP OS Command Injection (`< 4.3.1`) |
| **CVE-2025-41452** | Danfoss / Claroty Team82 | 2025-08-22 / 2026-08-09 | Danfoss AK-SM 8xxA Nginx Config Injection / DoS (`< 4.3.1`) |
| **CERTFR-2026-ALE-012** | CERT-FR / ANSSI (France) | 2026-10-12 (rev. 2026-10-16) | Security Incident Targeting Remote Controllers of Refrigeration Facilities |
| 🆕 **Claim (unverified)** | NoName057(16) / Z-Pentest (Telegram) | 2026-11-03 | Claimed responsibility for the European refrigeration attacks (per Unit 42, Report #13); no technical evidence published |
| **BL01/261013/CSIRT-ITA** | CSIRT Italia / ACN (Italy) | 2026-10-13 (rev. 2026-11-03) | Urgent Verification and Mitigation Measures for Food Distribution & Cold Chain |
| **Copeland XWEB Bulletin** | Copeland Controls / Dixell France | 2026-10-14 | Security Advisory Regarding XWEB EVO / PRO Monitoring Systems |

---

## 8. MITRE ATT&CK Techniques (Enterprise & ICS Matrices)

The following table consolidates all **MITRE ATT&CK Enterprise** and **MITRE ATT&CK for ICS** techniques mapped across the 15 TI Mindmap HUB reports.

### 8.1 MITRE ATT&CK for ICS Techniques

| Technique ID | Technique Name | Tactic | Description |
|---|---|---|---|
| **T0883** | Internet Accessible Device | Initial Access (ICS) | Direct public internet exposure of Danfoss StoreView (`AK-SM`/`AK-SC`) and Copeland/Dixell (`XWEB`) management interfaces via NAT, port forwarding, or DMZ placement. |
| **T0866** | Exploitation of Remote Services | Initial Access (ICS) | Remote compromise of obsolete, End-of-Life, or unpatched refrigeration supervisory controllers reachable over external networks. |
| **T0819** | Exploit Public-Facing Application | Initial Access (ICS) | Exploitation of web-interface vulnerabilities in internet-facing XWEB EVO and Danfoss AK-SM 800A supervisory controllers. |
| **T0822** | External Remote Services | Initial Access (ICS) | Unauthorized remote access via exposed controller web portals, SSH services, cellular maintenance routers, or third-party contractor VPN pathways. |
| **T0812** | Default Credentials | Initial Access (ICS) | Abuse of unchanged factory-default credentials (such as `Admin`/`Admin` on XWEB EVO/PRO or default passwords on Danfoss sensors). |
| **T0859** | Valid Accounts | Initial Access (ICS) | Use of weak, reused, or compromised operator and third-party HVAC/R maintenance credentials to log into supervisory systems. |
| **T0836** | Modify Parameter | Impair Process Control (ICS) | Remote modification of critical refrigeration parameters, raising freezer temperature setpoints to **50°C (122°F)** and altering defrost frequency and duration. |
| **T0855** | Unauthorized Command Message | Impair Process Control (ICS) | Sending unauthorized supervisory commands to activate continuous defrost cycles and alter relay activation rules across store refrigeration racks. |
| **T0858** | Change Operating Mode | Inhibit Response Function (ICS) | Switching hundreds of commercial refrigeration cabinets and walk-in cold rooms from cooling mode into active defrost mode. |
| **T0831** | Manipulation of Control | Impair Process Control / Impact (ICS) | Overriding automated temperature regulation at European supermarkets and U.S. military commissaries to induce physical heating. |
| **T0832** | Manipulation of View | Impair Process Control / Evasion (ICS) | Altering displayed process telemetry or supervisory interfaces to conceal abnormal cabinet temperatures from operators. |
| **T0838** | Modify Alarm Settings | Inhibit Response Function (ICS) | Modifying alarm categories, temperature alert thresholds, and email/SMS notification recipients to prevent timely alerting. |
| **T0878** | Alarm Suppression | Inhibit Response Function (ICS) | Disabling or suppressing temperature and defrost alarms during overnight attacks so thermal excursions go unnoticed until morning. |
| **T0813** | Denial of Control | Inhibit Response Function (ICS) | Locking out local store personnel and preventing them from remotely or locally readjusting compromised freezer temperatures. |
| **T0816** | Device Restart/Shutdown | Impair Process Control (ICS) | Unexplained controller reboots, service crashes, or shutdowns disrupting refrigeration supervision and temperature logging. |
| **T0826** | Loss of Availability | Impact (ICS) | Interruption of refrigeration cooling operations and cold-chain availability across retail stores and military commissaries. |
| **T0828** | Loss of Productivity and Revenue | Impact (ICS) | Store closures, emergency technician mobilization, precautionary product withdrawals, and tens of millions of euros in lost retail revenue. |
| **T0879** | Damage to Property | Impact (ICS) | Destruction of chilled and frozen food inventory across 800+ European stores and localized electrical/equipment fires in French supermarkets. |
| **T0880** | Loss of Safety | Impact (ICS) | Creation of food-safety hazards from thawed perishable goods, store fires in France, and hazardous ammonia leaks (2024 CARR precedent). |

### 8.2 MITRE ATT&CK Enterprise Techniques

| Technique ID | Technique Name | Tactic | Description |
|---|---|---|---|
| **T1595.002** | Active Scanning: Vulnerability Scanning | Reconnaissance | Scanning internet-facing IP space and Danfoss sensors (observed Oct 20–30 by Lupovis) to enumerate controller components and vulnerable firmware. |
| **T1596.005** | Search Open Technical Databases: Scan Databases | Reconnaissance | Querying Shodan and Censys (`Danfoss StoreView`) to locate thousands of publicly reachable refrigeration controllers worldwide. |
| **T1190** | Exploit Public-Facing Application | Initial Access | Exploiting `CVE-2025-41450` (`xml.cgi` date-based authentication bypass) on internet-facing Danfoss AK-SM 800A controllers. |
| **T1133** | External Remote Services | Initial Access | Accessing exposed web management consoles, SSH interfaces, or contractor remote-maintenance gateways. |
| 🆕 **T1199** | Trusted Relationship | Initial Access | One victim reported that attackers reached its stores through a refrigeration equipment supplier (Palo Alto Networks, Report #14); unconfirmed technically. |
| **T1078** | Valid Accounts | Initial Access | Authenticating via weak passwords (assessed by ANSSI in France), default credentials, or predictable daily authentication codes. |
| 🆕 **T1078.001** | Valid Accounts: Default Accounts | Initial Access | Access to internet-exposed Danfoss and Copeland/Dixell controllers using weak or default credentials (Aviatrix, Report #15; consistent with Lupovis observations in #11). |
| **T1059 / T1059.004** | Command and Scripting Interpreter: Unix Shell | Execution | Injecting OS shell commands via unsanitized SMTP password field (item `0x1be1`, `CVE-2025-41451`) for underlying OS execution. |
| **T1068** | Exploitation for Privilege Escalation | Privilege Escalation | Chaining `CVE-2025-41450` authentication bypass with `CVE-2025-41451` command injection to achieve root-level execution (reproduced in 28 min with AI). |
| **T1136.001** | Create Account: Local Account | Persistence | Creating unauthorized local user accounts or administrative profiles on compromised XWEB or AK-SM controllers to maintain access. |
| **T1531** | Account Access Removal | Impact | Changing the administrator password on compromised XWEB EVO / Danfoss controllers to lock out legitimate administrators. |
| **T1565.002** | Data Manipulation: Transmitted Data Manipulation | Impact | Uploading malicious `headers.conf` directives via `action="load_nginx_headers"` (`CVE-2025-41452`) to hijack Nginx request routing. |
| 🆕 **T1565.001** | Data Manipulation: Stored Data Manipulation | Impact | Changing stored refrigeration setpoints, reportedly up to 50°C, at retail and healthcare-related facilities (Aviatrix, Report #15). |
| **T1499.004** | Endpoint Denial of Service: Application or System Exploitation | Impact | Triggering unhandled exceptions in `sm_app` via crafted Nginx routes (`CVE-2025-41452`) to repeatedly crash the web management interface. |
| **T1498** | Network Denial of Service | Impact | Associated DDoS operations conducted by suspected Russian-aligned hacktivist collectives such as NoName057(16). |

---

*Report generated by TI Mindmap HUB — Cross-source Threat Intelligence Analysis*  
*Analysis date: 2026-11-09 (updated; originally 2026-11-04) | Sources analyzed: 15 | Classification: TLP:WHITE*
