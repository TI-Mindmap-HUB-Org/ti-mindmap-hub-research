---
title: "European Cold-Chain Sabotage via Exposed Danfoss and Copeland/Dixell Controllers"
date: "2026-11-04"
updated: "2026-11-10"
severity: "CRITICAL"
confidence: "MODERATE"
classification: "TLP:CLEAR"
description: "France attributes the October refrigeration sabotage to Iran's IRGC; a November wave hit 10+ nations. Exposed controllers and default passwords were the way in."
tags:
  - refrigeration-controllers
  - cold-chain
  - ot-ics
  - danfoss
  - copeland-xweb
  - default-credentials
  - irgc
  - shahid-kaveh
  - cyberav3ngers
  - critical-infrastructure
sources_count: 17
core_reports_count: 13
context_reports_count: 4
research_window_start: "2026-08-01"
research_window_end: "2026-11-10"
audience: ["soc", "cert", "ciso"]
author: "TI Mindmap HUB"
---

# European Cold-Chain Sabotage via Exposed Danfoss and Copeland/Dixell Controllers

> **Bottom line:** Attackers log in to internet-exposed refrigeration controllers, mostly with default passwords, and turn freezers into heaters overnight. France attributes the October wave (about 700 sites) to Iran's IRGC; a November wave hit 10+ more countries and the French blood service. Take every refrigeration controller off the internet today.
>
> **Period covered:** 2026-08-01 to 2026-11-10 · **Overall confidence:** Moderate · **Sources:** 17 (12 primary, 5 secondary)

## Key Judgments

1. **The October wave was state sabotage.** France attributes the 11–12 October attacks (about 700 sites, at least 15 fires) to Shahid Kaveh, an IRGC cyber unit. The evidence is shared infrastructure, Modbus and FOFA tradecraft, and Farsi artifacts. *(Confidence: High; [#17])*
2. **No vulnerability was needed.** Every incident with a documented entry point used exposed interfaces with default or weak passwords. The public CVE chains are plausible but not observed. *(Confidence: High; [#2][#8][#15][#16])*
3. **The November wave is likely the same campaign. Who ran it is unresolved.** The only claim, by NoName057(16) and Z-Pentest, is unverified. Copycats are a roughly even chance. *(Confidence: Low; [#13][#16][#17])*
4. **Medical cold chains are in scope.** Freezers at three French blood service sites were set to 110°C through a contractor's access. No products were lost. *(Confidence: Moderate; [#15][#16])*
5. **Further attacks are very likely.** 3,124 controllers were still exposed on 5 November, 2,420 of them Copeland/Dixell XWEB, and XWEB EVO cannot be patched. *(Confidence: High; [#1][#12])*

Severity is CRITICAL: compromise and physical damage are confirmed in the wild at more than 800 sites, access needs no exploit, and food and medical supply are hit.

## Am I Affected?

| Check | How to verify | If yes |
|---|---|---|
| You run Danfoss AK-SM/AK-SC (StoreView) or Copeland/Dixell XWEB | Asset inventory; ask every refrigeration maintainer which controllers they manage | Run the checks below |
| A controller is reachable from the internet | Open its public address from a phone with Wi-Fi off; search your ranges in Censys for "Danfoss StoreView" or "XWEB" | Actions, row 1 |
| Default or shared passwords are still set | Try `Admin`/`Admin` on XWEB; check Danfoss accounts against your vault | Actions, row 2 |
| Firmware is vulnerable | Danfoss below `4.3.1`; XWEB PRO `1.12.1` or earlier; any XWEB EVO (section 7.1) | Actions, row 4 |
| Suppliers have standing remote access | Look for VPN accounts, 4G routers, AnyDesk/TeamViewer on store PCs | Actions, row 5 |

## Priority Actions

| When | Action | Owner |
|---|---|---|
| Now (24h) | Remove all NAT/port-forward rules exposing controllers; block inbound TCP 502 | Network |
| Now (24h) | Replace default and shared passwords, starting with XWEB `Admin`/`Admin` | IT Ops / Facilities |
| Now (24h) | Hunt back to 2026-08-01 (section 7); block the two IPs in section 8 | SOC / CERT |
| 7 days | Patch Danfoss to `4.3.1`+ and XWEB PRO to `1.13`+; isolate or replace XWEB EVO and AK-SC | Facilities / OT |
| 7 days | Move supplier access behind MFA VPN with named, time-boxed, logged sessions | IAM / Procurement |
| 30 days | Independent temperature probes, offline config backups, OT asset register | CISO |

## Briefing by Role

- **CISO:** This is state-linked physical sabotage, not ransomware. Suppliers usually install and run these controllers, so IT rarely sees them. Fund isolation or replacement of end-of-life units, add security clauses (MFA, logging) to maintenance contracts, and check NIS2 reporting duties.
- **SOC:** There are almost no IoCs, so detect behaviour: internet-sourced logins, more than 3 devices written in 5 minutes, alarm mutes or keypad locks, impossible setpoints, and inbound TCP 502. Most activity falls between 00:00 and 05:00.
- **CERT / IR:** Export the controller log and configuration *before* any reset, and correlate 90 days of VPN and remote-support logs [#3]. Don't trust the displays: check product temperatures with independent probes [#1][#3].

---

## 1. Situation Overview

Since late summer 2026, attackers have been abusing the normal control functions of commercial refrigeration supervisors. These systems manage display cases, freezers and cold rooms in supermarkets, warehouses and medical storage. No malware or ransom demand is involved. Once logged in, an attacker raises setpoints (to 50°C in most reports, and to 110–150°C in the Copeland log), forces continuous defrost, mutes alarms, locks local keypads and changes administrator passwords [#2][#13][#16].

There have been three clusters of activity:

- **United States, late August:** freezer disruptions at six military commissaries, which U.S. officials suspect were Iran-linked [#7].
- **France, night of 11–12 October:** about 700 sites, including Casino, Leclerc, Coopérative U, Metro, Carrefour and Intermarché stores, butchers, a slaughterhouse and food cooperatives. Losses were substantial and at least 15 sites caught fire. Schneider Electric equipment at small hydroelectric plants was hit in the same period [#17]. CERT-FR issued `CERTFR-2026-ALE-012` the next day [#2].
- **Europe, 1–3 November:** 100–115 retail sites in at least 10 additional countries (Belgium, Sweden, the Netherlands, Luxembourg, Ireland, Estonia, Italy, Portugal, Germany, and Finland under investigation) [#4][#13]. Three EFS blood service sites were hit through the contractor Coolworld [#16], and a Copeland XWEB PRO site was hit in a fully logged incident [#16].

**What is new since the 2026-11-09 edition:** the French government attribution [#17], and the first public event log of a compromise, with two attacker source IPs [#16].

## 2. Timeline

| Date (UTC) | Event | Source |
|---|---|---|
| 2023-11 | CyberAv3ngers (a Shahid Kaveh persona) attack Unitronics PLCs used in the US and Europe | [#17] |
| 2024-06 | Shahid Kaveh holds scripts to scan and control Schneider, Siemens and Rockwell equipment | [#17] |
| 2024-11 | CARR attack on a Los Angeles meat plant: spoilage and an ammonia leak | [#8] |
| 2026-02-26 | Copeland XWEB PRO bulletin and CISA ICSA-26-057-10 (CVE-2026-21718, CVSS 10.0) | [#16] |
| 2026-03 to 04 | Shahid Kaveh sabotage campaign against Israeli and US ICS, including refrigeration | [#17] |
| 2026-04 | Shahid Kaveh Modbus (TCP 502) reconnaissance of Schneider systems, including in France | [#17] |
| 2026-08-09 | Claroty Team82 discloses the Danfoss AK-SM chain (CVE-2025-41450/41451/41452) | [#10] |
| 2026-08 (late) | Freezer disruptions at six US military commissaries; Iran suspected | [#7] |
| 2026-10-11/12 | Wave 1: about 700 French sites; defrost set to very high temperatures; at least 15 fires | [#2][#17] |
| 2026-10-12 / 13 | CERT-FR alert; CSIRT Italia bulletin; CyberbanNews publicizes the attack | [#2][#3][#17] |
| 2026-10-13 | Claroty: an AI coding agent reproduces the Danfoss root exploit in 28 minutes for $6 | [#9] |
| 2026-10-14 | Copeland XWEB advisory. French Danfoss exposure drops 71% in three days | [#1][#5] |
| 2026-10-20 to 30 | Default-credential spraying against Danfoss decoys, peaking on 2026-10-26 (Lupovis) | [#11] |
| 2026-11-01/02 | Wave 2: 100–115 sites in 10+ countries; EFS freezers at 3 sites; Copeland XWEB PRO incident | [#13][#16] |
| 2026-11-03 | NoName057(16) and Z-Pentest claim the attacks on Telegram (Ransom-ISAC dates it 11-04) | [#13][#16] |
| 2026-11-05 | Exposed Danfoss + XWEB hosts down 53% from 9 October (6,695 to 3,124) | [#12] |
| 2026-11-09 | French C4 attributes Wave 1 to IRGC Shahid Kaveh (`CERTFR-2026-CTI-009`) | [#17] |

## 3. Attack Flow

```mermaid
flowchart TD
    R["1. Reconnaissance<br/>FOFA / Shodan / Censys, Modbus scans (T1596, T0846)"] --> A1
    R --> A2
    R --> A3
    A1["2a. Default or weak credentials<br/>on exposed web UI (T0812, T1078.001)"] --> I
    A2["2b. Supplier / contractor access<br/>(T1199, T0822)"] --> I
    A3["2c. Possible CVE chain<br/>Danfoss / XWEB PRO (T0819)"] --> I
    I["3. Read all device parameters<br/>fleet-wide sweep"] --> M
    M["4. Bulk parameter writes<br/>setpoints, defrost (T0836, T0855)"] --> H
    H["5. Inhibit response<br/>alarm mute, keypad lock, password change (T0878, T1531)"] --> X
    X["6. Impact<br/>spoilage, fires, medical cold-chain risk (T0879, T0880)"]
```

Path 2a is the only one confirmed in incident evidence [#16]. Path 2b is reported by a victim [#14] and in the EFS case [#16]. Path 2c is plausible but has not been observed [#5][#12].

## 4. Technical Analysis

### 4.1 Affected platforms

| Vendor and product | Status | Main weaknesses |
|---|---|---|
| Danfoss AK-SM 800A / 8xxA (StoreView) | Supported | CVE-2025-41450 date-derived auth bypass (below 4.2); CVE-2025-41451 SMTP command injection; CVE-2025-41452 Nginx config injection / DoS (below 4.3.1) [#10] |
| Danfoss AK-SC series, SMG09 builds | End-of-life | No patches; isolate or replace [#2][#5] |
| Copeland/Dixell XWEB EVO | End-of-life | Undisclosed remote-access flaw; default `Admin`/`Admin`; no password policy [#1] |
| Copeland/Dixell XWEB PRO | Supported | 23 flaws incl. CVE-2026-21718 (CVSS 10.0, auth bypass) and CVE-2026-24663 (CVSS 9.0, command injection) up to 1.12.1; fixed in 1.13 [#16] |

### 4.2 Anatomy of a logged compromise (Copeland XWEB PRO 1.9.0, 2026-11-02)

The Ransom-ISAC analysis of a real event log [#16] is the most detailed public view of attacker behaviour:

- **03:10:** an `Administrator` login from `198.251.85[.]67`, an Australian VPS (RouterHosting). Default credentials were still set.
- **03:10 to 03:14:** a read sweep of the parameters of all 31 devices: cases, freezers, cold rooms and racks.
- **03:15 to 03:21:** 588 writes to 26 devices, about 1.6 writes per second, which points to a script or bulk-programming function. Setpoints went to 110°C and 150°C, alarm thresholds to 150 or 255, and defrost intervals, termination values and modes were changed.
- **03:36 to 03:44:** a second `Administrator` session from `85.137.52[.]63` (a Netherlands host, likely shared or a relay) made 155 more writes to five cold rooms, plus keypad locks, alarm mutes and defrost commands.

The log does not show the temperatures actually reached or who was behind the sessions. The behaviour matches the national waves, but administrative access alone produces the same pattern, so it does not prove a link.

### 4.3 Exposure

- **Danfoss StoreView:** France had 61% (1,825) of global exposure on 11 October, 63.5% of it below firmware 4.2. French exposure fell 71% within three days, and Censys concluded the devices were disconnected rather than patched [#5][#6].
- **Danfoss and XWEB combined:** 6,695 hosts on 9 October fell to 3,124 on 5 November (−53%). XWEB now outnumbers Danfoss about 3 to 1 (2,420 against 708), and Italy (366) and Greece (209) lead XWEB exposure [#12]. A device that disappears from scans is not necessarily remediated.
- **Unit 42 Xpanse:** more than 5,000 exposed devices from the vendors CERT-FR named. The largest counts are in the United States (740), China (625) and Italy (370) [#13].
- **AI shortens the window:** Claroty reproduced and chained the Danfoss CVEs to root in 28 minutes for about $6 with an AI coding agent and public firmware [#9].

## 5. Cross-Source Assessment

### 5.1 Where sources converge

- Living off the land: built-in supervisory functions are enough. No source reports OT malware [#2][#8][#13][#16].
- Attacks run overnight (about 00:00 to 05:00) so the heat has hours to work before staff arrive [#8][#16].
- Restoring the display temperature does not make food safe, and the displays themselves may be manipulated [#1][#3].
- Third-party maintainers are a recurring access path: Germany and Portugal [#8], a supplier named by one victim [#14], and Coolworld at EFS [#16].

### 5.2 Where sources diverge

| Question | What the sources say | Our assessment |
|---|---|---|
| Who ran Wave 1? | French C4: IRGC Shahid Kaveh [#17]. Earlier: Russian-aligned leads [#8], unverified NoName057(16)/Z-Pentest claim [#13] | Government attribution with several independent indicators outweighs an after-the-fact hacktivist claim |
| Who ran Wave 2? | Claim by NoName057(16)/Z-Pentest [#13][#16]; "hacktivist campaign" [#15]; no official attribution | Open. An Iranian continuation is likely, but copycats are a roughly even chance |
| Date of the claim | 2026-11-03 [#13] or 2026-11-04 [#16] | Immaterial to defenders; both cited |
| Entry method | Default/weak credentials [#2][#8][#15][#16] or the CVE chain [#5][#12] | Credentials confirmed. The CVE chain is not observed but remains a risk for patched-but-exposed devices |
| Copeland XWEB exposure | 2,420 hosts [#12]; 1,173 hosts worldwide (cited in [#16]) | Different fingerprints and dates. Use Censys [#12] for trends |

### 5.3 Intelligence gaps

- No technical indicators (IPs, infrastructure) for Wave 1 have been published. CERT-FR withheld them [#17].
- The entry method for most Wave 2 sites, and whether one supplier links several victims.
- Whether the EFS case and the Copeland incident belong to the same operator as the national waves [#16].

## 6. Attribution

| Actor | Link to this activity | Basis | Confidence |
|---|---|---|---|
| IRGC-CEC Shahid Kaveh (personas CyberAv3ngers, Soldiers of Solomon, Mr. Soul, Cyber Isnaad Front; outlet CyberbanNews) | Wave 1 France (October) | Official French attribution: shared infrastructure, Modbus/FOFA tradecraft, Farsi artifacts, same-day promotion [#17] | High |
| Iran-linked actor (unnamed) | US commissaries (August) | Suspicion by US officials [#7]. Consistent with Shahid Kaveh's 2026 refrigeration targeting [#17] | Moderate |
| NoName057(16), Z-Pentest | Wave 2 (claimed) | Telegram claim and propaganda video, no technical evidence [#13][#16]. Denmark linked both groups to the Russian state in 2025 [#16] | Low |
| CARR | Precedent only | 2024 Los Angeles meat plant [#8] | n/a |

The Iranian unit uses hacktivist personas for deniability. So the claims by self-described hacktivists, Iranian or Russian, should be read as messaging, not as evidence [#17].

## 7. Detection & Hunting

### 7.1 Retrospective hunt window and verification

- **Window:** from 2026-08-01 to today, and from 2026-04-01 for internet-sourced Modbus (TCP 502) given the Shahid Kaveh reconnaissance [#17].
- **Real Danfoss firmware version:** do not trust the login page. The `Last-Modified` header of `html/index.html` reads `2025-07-31 08:18:58 UTC` on firmware 4.3.1 [#5].
- **Integrity of the official Danfoss package** `SM800A-4.3.1.spk` (SHA-256, benign reference, not an IoC): `5a19ee33d9d9fa26302bbf2b1875475c9e97979528fd382e87de39a645b96af2` [#5]

### 7.2 Detection rules

```yaml
title: Refrigeration Controller Safety-Function Command Outside Scheduler
id: 7c1d2a64-3e0b-4b8e-9a51-2f6c4d9e8b10
status: experimental
description: Alarm mute, keypad lock or forced defrost sent by a user account (not the scheduler) on Copeland/Dixell XWEB or similar supervisors. Seen in the 2026-11-02 Copeland incident.
references:
  - https://ti-mindmap-hub.com/report/a73af3ae-cdea-4ba0-bd35-8e94b75dedd0
logsource:
  product: copeland_xweb
  service: event_log
detection:
  selection:
    Event|contains:
      - 'Alarm Mute'
      - 'KeyboardLock'
      - 'Blocco tastiera'
      - 'Defrost ON'
      - 'ActiveDefrost'
  filter_scheduler:
    User|contains: 'scheduler'
  condition: selection and not filter_scheduler
falsepositives:
  - Planned maintenance by named technicians (allowlist by account and time window)
level: high
tags:
  - attack.ics.inhibit-response-function
  - attack.t0878
  - attack.t0855
```

```yaml
title: Inbound Internet Connection to Refrigeration or Modbus Controller
id: 2f8e9b07-6a4c-4d2b-8e3f-91c5a7d0e6b2
status: experimental
description: Connections from public IP space to the refrigeration/BMS controller subnet on web, SSH or Modbus ports. Covers default-credential logins and Shahid Kaveh Modbus reconnaissance.
references:
  - https://ti-mindmap-hub.com/report/91b7700f-ab07-4b8a-ab67-a32bb22199ae
logsource:
  category: firewall
detection:
  selection:
    dst_ip|cidr: '10.50.0.0/16'   # replace with the OT/refrigeration subnet
    dst_port:
      - 22
      - 80
      - 443
      - 502
  filter_private:
    src_ip|cidr:
      - '10.0.0.0/8'
      - '172.16.0.0/12'
      - '192.168.0.0/16'
  filter_approved:
    src_ip|cidr: '203.0.113.0/24'   # replace with approved supplier VPN egress
  condition: selection and not 1 of filter_*
falsepositives:
  - Undocumented supplier access (treat as a finding)
level: high
tags:
  - attack.initial-access
  - attack.t1133
  - attack.ics.initial-access
  - attack.t0883
```

```kql
// Microsoft Sentinel: bulk parameter writes on XWEB supervisors (thresholds from the Ransom-ISAC log)
// Assumes the XWEB event log is forwarded via syslog into a custom table XwebEvents_CL
XwebEvents_CL
| where Event_s has "Wrote parameters"
| summarize Writes = count(), Devices = dcount(Device_s) by User_s, SourceIP_s, bin(TimeGenerated, 5m)
| where Writes > 100 or Devices > 3
```

### 7.3 Detection limitations

Many controllers keep only a short local log and send nothing to a SIEM. Where logging is missing, use network telemetry and independent temperature probes as the detection layer. Legitimate bulk programming by maintainers will trigger the write-rate rule, so allowlist by account and time window.

## 8. Indicators of Compromise

> Network indicators are defanged. Very few network indicators exist because access used legitimate functions. The site exports this section as CSV and STIX 2.1.

### 8.1 Network

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `198.251.85[.]67` | First Administrator session on the compromised XWEB PRO, 2026-11-02 03:10 UTC. VPS, RouterHosting LLC (AU) | Moderate (may be rented or shared) | [#16] |
| IPv4 | `85.137.52[.]63` | Second Administrator session, 2026-11-02 03:36 UTC. SOLLUTIUM EU (NL), several systems behind one address, likely a relay | Moderate (shared host) | [#16] |

### 8.2 Vulnerabilities to prioritise

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| CVE | `CVE-2026-21718` | XWEB PRO up to 1.12.1, auth bypass to pre-auth code execution, CVSS 10.0, not in KEV | High | [#16] |
| CVE | `CVE-2026-24663` | XWEB PRO OS command injection, CVSS 9.0 | High | [#16] |
| CVE | `CVE-2025-41450` | Danfoss AK-SM below 4.2, date-derived auth bypass, CVSS 8.2, not in KEV | High | [#10] |
| CVE | `CVE-2025-41451` | Danfoss AK-SM below 4.3.1, SMTP field command injection; chained with 41450 gives root RCE | High | [#10] |
| CVE | `CVE-2025-41452` | Danfoss AK-SM below 4.3.1, Nginx header injection, repeatable DoS | High | [#10] |

### 8.3 Behavioural indicators

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| Behaviour | Fleet-wide parameter read within minutes of a login | Earliest sign in the Copeland log, about 5 minutes before the first write | High | [#16] |
| Behaviour | Setpoints above about 40°C, alarm thresholds at 150 or 255 | Physically implausible values | High | [#13][#16] |
| Behaviour | Alarm mute, keypad lock, forced defrost, admin password change | Inhibit-response actions | High | [#2][#16] |
| Behaviour | Default-credential spraying against controller logins | Seen 2026-10-20 to 30 | Moderate | [#11] |
| Behaviour | Internet-sourced Modbus/TCP 502 scans or writes | Shahid Kaveh tradecraft | Moderate | [#17] |

## 9. MITRE ATT&CK

| Tactic | Technique | Evidence | Source |
|---|---|---|---|
| Reconnaissance | T1596.005 Scan Databases; T1595 Active Scanning | FOFA/Shodan/Censys targeting; Modbus scans | [#5][#17] |
| Initial Access (ICS) | T0883 Internet Accessible Device | Controllers reachable from the internet | [#2][#12] |
| Initial Access (ICS) | T0812 Default Credentials | XWEB `Administrator` default credentials | [#1][#16] |
| Initial Access | T1199 Trusted Relationship | Supplier and contractor access (one victim; EFS via Coolworld) | [#14][#16] |
| Initial Access (ICS) | T0819 Exploit Public-Facing Application | Possible use of Danfoss/XWEB CVEs, not observed | [#10][#12] |
| Discovery (ICS) | T0846 Remote System Discovery | Read sweep across 31 devices | [#16] |
| Impair Process Control (ICS) | T0836 Modify Parameter | Setpoints to 50–150°C, defrost settings | [#13][#16] |
| Impair Process Control (ICS) | T0855 Unauthorized Command Message | Forced defrost commands | [#16] |
| Inhibit Response (ICS) | T0878 Alarm Suppression | Alarm mutes, thresholds pushed out of range | [#2][#16] |
| Inhibit Response (ICS) | T0813 Denial of Control | Keypad locks, admin password changes | [#2][#16] |
| Impact | T1531 Account Access Removal | Administrators locked out | [#2] |
| Evasion (ICS) | T0832 Manipulation of View | Displays may not reflect real temperature | [#1][#3] |
| Impact (ICS) | T0879 Damage to Property; T0880 Loss of Safety | Spoilage, at least 15 fires, medical cold-chain risk | [#16][#17] |

## 10. Sources

| # | Title | Source | Published | TI Mindmap HUB |
|---|---|---|---|---|
| 1 | Security Advisory Regarding XWEB Monitoring Systems | dixell.fr / Copeland (primary) | 2026-10-14 | [Open](https://ti-mindmap-hub.com/report/3e1e60fc-ac0f-4347-9e75-56f8df9177f9) |
| 2 | Security Incident Targeting Remote Controllers of Refrigeration Facilities (CERTFR-2026-ALE-012) | cert.cyber.gouv.fr (primary) | 2026-10-12 | [Open](https://ti-mindmap-hub.com/report/657b6de9-2240-495a-8c27-04bb7867be73) |
| 3 | Urgent Verification and Mitigation Measures for Food Distribution Operators and the Cold Chain | acn.gov.it, CSIRT Italia (primary) | 2026-10-13 | [Open](https://ti-mindmap-hub.com/report/d8757e59-26c7-4829-a158-2a7e621a9d25) |
| 4 | Second wave of suspected cyberattacks hits supermarket freezers across Europe | therecord.media (secondary) | 2026-11-03 | [Open](https://ti-mindmap-hub.com/report/41a098cb-a091-4c18-8432-21d39d9b1f56) |
| 5 | Frostbitten in France: A Danfoss StoreView Internet Exposure Report | censys.com (primary) | 2026-10-15 | [Open](https://ti-mindmap-hub.com/report/6e1481ba-1abb-4ead-996c-2edc86204c02) |
| 6 | European refrigerator controller redux: A new wave of refrigeration attacks | censys.com (primary) | 2026-11-03 | [Open](https://ti-mindmap-hub.com/report/3169c7e6-f808-4230-9e13-7bbc2b41ecdd) |
| 7 | Officials suspect Iran in series of cyberattacks on military base freezers | nextgov.com (secondary) | 2026-10-29 | [Open](https://ti-mindmap-hub.com/report/ddc7aea0-f90e-48c2-b4d7-6e604d9145aa) |
| 8 | Defrost and Disrupt: An Assessment of Europe's Refrigeration Attacks | sentinelone.com, SentinelLABS (primary) | 2026-11-03 | [Open](https://ti-mindmap-hub.com/report/a601037c-2fb5-4096-b306-4a692af2677b) |
| 9 | Firmware to Root in 30 Minutes: How AI is Changing Threat Intelligence | claroty.com, Team82 (primary) | 2026-10-13 | [Open](https://ti-mindmap-hub.com/report/85b68a19-c3d0-46ae-9835-6a0fa35af837) |
| 10 | Freeze the Controller, Defrost the Food: Uncovering Vulnerabilities in Danfoss Refrigeration Controllers | claroty.com, Team82 (primary) | 2026-08-09 | [Open](https://ti-mindmap-hub.com/report/72d34263-1eda-48b2-b409-ad6bca2a3083) |
| 11 | European Supermarket Cyberattacks: Hackers Target Freezers | blackfog.com (secondary) | 2026-11-03 | [Open](https://ti-mindmap-hub.com/report/4d009c0c-ba49-4996-a41d-df0a47d6130d) |
| 12 | European Refrigeration Controller Exposure: A Second Attack Wave | censys.com (primary) | 2026-11-07 | [Open](https://ti-mindmap-hub.com/report/5afbe45b-45af-4e51-83f5-4366e44f11a9) |
| 13 | Turning Up the Heat: Inside the Attacks on Europe's Refrigeration System | unit42.paloaltonetworks.com (primary) | 2026-11-07 | [Open](https://ti-mindmap-hub.com/report/c637aff5-b04f-4bef-a48c-a4984564d286) |
| 14 | The French Supermarket Attack Is Another Wake-Up Call for Every Critical Industry | paloaltonetworks.com (secondary) | 2026-11-07 | [Open](https://ti-mindmap-hub.com/report/24311b13-709f-4e33-8351-a5b01321a53b) |
| 15 | Week 45 2026 Threat Roundup: OT Refrigeration Disruptions, AD CS Domain Hijacking | aviatrix.ai (secondary) | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/8fe1b04c-7983-41de-a6aa-44ea2e16c3a1) |
| 16 | The Copeland Incident: event-log analysis of a compromised XWEB Pro controller | ransom-isac.org (primary) | 2026-11-09 | [Open](https://ti-mindmap-hub.com/report/a73af3ae-cdea-4ba0-bd35-8e94b75dedd0) |
| 17 | Offensive cyber activities conducted by Iranian actors linked to the IRGC (CERTFR-2026-CTI-009) | cert.cyber.gouv.fr (primary) | 2026-11-09 | [Open](https://ti-mindmap-hub.com/report/91b7700f-ab07-4b8a-ab67-a32bb22199ae) |

## 11. Pivot in TI Mindmap HUB

- **Read the sources with their mindmaps:** every row above opens the platform report, with its AI summary, mindmap, ATT&CK table and extracted entities. Start with [#17] for the attribution and [#16] for the event log.
- **Check these CVEs across all reports:** [CVE Search](https://ti-mindmap-hub.com/cve-search) shows EPSS, KEV status and every article that mentions them.
- **Search the source IPs and future indicators:** [IoC Search](https://ti-mindmap-hub.com/ioc-search)
- **Load the indicators into your TIP or SIEM:** download the CSV or STIX 2.1 bundle at the top of this page, or get the per-source bundles from [STIX bundles](https://ti-mindmap-hub.com/stix-bundles).
- **Ask your AI assistant:** with the [MCP integration](https://ti-mindmap-hub.com/mcp-integration), ask Claude or VS Code "what's new on refrigeration controller attacks this week?" and get answers grounded in these reports.

---

## Methodology & Changelog

- **Method:** cross-source synthesis of 17 reports collected by TI Mindmap HUB between 2026-08-01 and 2026-11-10, retrieved and checked through the TI Mindmap HUB MCP server (report summaries, CVE records with EPSS/KEV, and source text for figures and quotes). Weekly roundups are used only where they add facts.
- **2026-11-10:** restructured for SOC, CERT and CISO readers. Added the French government attribution to IRGC Shahid Kaveh [#17] and the Copeland XWEB PRO event-log analysis with two source IPs [#16]. Revised attribution, key judgments and IoCs. The Danfoss 4.3.1 package hash moved out of the IoCs, because it is a benign reference.
- **2026-11-09:** added the Aviatrix weekly roundup [#15].
- **2026-11-07:** added Censys [#12], Unit 42 [#13] and Palo Alto Networks [#14]: hacktivist claim, Wave 2 scope, supplier access path.
- **2026-11-04:** first publication (11 sources).

*This report is derived from publicly available sources. It is provided for defensive purposes, as is, without warranty.*
