---
title: "Hoax bomb-threat emails to Italian schools: abused mailboxes, no attribution"
date: "2026-11-13"
severity: "HIGH"
confidence: "MODERATE"
classification: "TLP:CLEAR"
description: "Hoax bomb-threat emails signed 'Mikhail Andropov' hit about 6,000 Italian schools on 11-12 Nov 2026 via abused foreign mailboxes. Sender not identified."
tags:
  - bomb-threat-hoax
  - email-threats
  - italy
  - education-sector
  - mikhail-andropov
  - infostealer
  - credential-exposure
  - compromised-accounts
  - email-security
sources_count: 4
core_reports_count: 4
context_reports_count: 0
research_window_start: "2026-11-11"
research_window_end: "2026-11-13"
audience: ["soc", "cert", "ciso"]
author: "TI Mindmap HUB"
---

# Hoax bomb-threat emails to Italian schools: abused mailboxes, no attribution

> **Bottom line:** On 11 and 12 November 2026, hoax bomb-threat emails signed "Mikhail Andropov" reached about 6,000 Italian schools, and schools in the UK and Ireland, from university and ministry mailboxes in Taiwan, Egypt and the Philippines. No explosives were found and nobody has been identified. A school that receives one should treat it as a police matter first, keep the original message with its headers, and check that its own accounts cannot become the next sender.
>
> **Period covered:** 2026-11-11 to 2026-11-13 · **Overall confidence:** Moderate · **Sources:** 4 (1 primary, 3 secondary)

## Key Judgments

1. This is a mass hoax-email campaign meant to cause fear and disruption, not inbox flooding and not an intrusion into schools. It is almost certain that no explosives were found. *(Confidence: Moderate; [#1][#2][#3])*
2. The first-wave sender was likely a legitimate Taiwanese university mailbox abused for bulk sending. Spoofing or relay abuse is not excluded, and the Egyptian and Philippine senders are unproven. *(Confidence: Moderate for Taiwan, Low for the others; [#1][#3][#4])*
3. Two sender accounts appear in old infostealer data. This proves earlier credential exposure, not that those credentials were used to send the threats. *(Confidence: Moderate; [#1][#2])*
4. "Mikhail Andropov" is the name written in the emails. No authority has identified a person, and the sender address changed from wave to wave. We treat it as a claimed persona, not as an identified author. *(Confidence: Moderate; [#1][#3][#4])*
5. New waves from other abused mailboxes are likely. Rules based only on today's sender domains will miss them, so detect on behaviour and content too. *(Confidence: Low; [#1][#4])*

Severity is HIGH because the activity and its disruption to one sector in one country are confirmed. It is not CRITICAL because no school system was compromised and no threat proved real.

## Am I Affected?

| Check | How to verify | If yes |
|---|---|---|
| Our users received the messages on 11-12 Nov | Search message trace or mail logs for the sender domains and phrases in section 7.2 | Actions 1, 2 and 3 |
| Our own accounts appear in leaked-credential data | Entra ID "leaked credentials" risk detections, or your exposure-monitoring service | Action 4 |
| Our tenant sent unusual bulk mail | Outbound volume per sender per hour (KQL in section 7.2) | Actions 2 and 4 |
| Our domain can be spoofed | `dig +short TXT _dmarc.<your-domain>` and check for `p=quarantine` or `p=reject` | Action 5 |

## Priority Actions

| When | Action | Owner |
|---|---|---|
| Now (24h) | 1. Tell the head teacher. Contact the police (112) and follow their instructions on evacuation. Do not reply or forward the email widely. | School head / IT |
| Now (24h) | 2. Save the original email as `.eml` with full headers, hash it, and report it to the Polizia Postale (online police station). | IT / DPO |
| Now (24h) | 3. Hunt over the window in section 7.1 and deploy the flag-and-copy rules from section 7.2. Do not auto-delete. | SOC / CERT |
| 7 days | 4. Review staff and student accounts for leaked credentials, reset them, revoke sessions, and set outbound sending limits. | IAM / CERT |
| 30 days | 5. Enforce MFA, move your domains to a DMARC policy of `quarantine` or `reject`, and rehearse a threat-email drill with the police. | CISO / IT manager |

## Briefing by Role

- **CISO / leadership:** The cost is lost teaching time and emergency resources, not data loss. The decision needed is who in the school or regional office takes the call on a threat email, and who keeps the evidence.
- **SOC:** Look for bursts of near-identical inbound mail from foreign education or government domains, and for outbound spikes from your own accounts. Expect false positives from the real institutions behind the abused domains.
- **CERT / Incident Response:** Preserve the original message and trusted SMTP logs before changing anything. Removing a suspect account does not clean the device that leaked its password.
- **School IT manager / DPO:** Share sender addresses only with the authorities. The legitimate holders of the abused mailboxes are probably victims, and one school already published an address. Assess GDPR breach duties only if your own accounts are involved.

---

## 1. Situation Overview

On 2026-11-11, at about 09:50 CET, thousands of Italian schools received an email threatening explosions and attacks on pupils, staff and the Prime Minister. It was signed "Mikhail Andropov" [#1][#3]. ANSA, quoting the Education Ministry, put the number of recipient schools at about 6,000 [#1][#2]. A second source gives about 6,300 [#4]. Some schools evacuated and others kept teaching after speaking to the police [#1]. Searches found no bombs [#1][#2][#3].

On 2026-11-12 at 09:39 a second wave arrived with the subject "Messaggio dall'Italia. Siete in pericolo". It added threats against the seat of government and demanded the Prime Minister's resignation [#4]. The same kind of message reached more than 300 schools in Northern Ireland, and also schools in Scotland and Ireland [#1][#2].

This is a hoax-email campaign, not email bombing. The platform returns two "email bombing" reports, but they describe inbox flooding used to prepare ransomware and Teams vishing, which is a different technique. No source here describes a flood against a single mailbox.

The cyber angle is the sending channel. Reporting points to real university and government mailboxes in several countries, with credentials that appeared in stolen-data collections long before [#1][#4]. The facts that are confirmed are the messages, the disruption and the credential exposure. What is not confirmed is who sent them and how the mail was submitted.

## 2. Timeline

| Date (UTC) | Event | Source |
|---|---|---|
| 2021-10-01 | Vidar infostealer record contains an Egyptian university address and 112 saved browser credentials | [#1] |
| 2025-02 | AlienTXTBASE, a collection of aggregated infostealer data, added to Have I Been Pwned | [#1][#2] |
| 2025-03 | A `r11.deped.gov.ph` address is reported by US victims in a fake job-interview scam impersonating a pharmaceutical company | [#4] |
| 2026-05-03 | NullSec Philippines claims a leak from another Department of Education host. No link to the threats is established | [#4] |
| 2026-11-11 | First wave at about 09:50 CET. Taiwanese university suspends an alumnus account after anomalous outbound volume | [#1][#3] |
| 2026-11-11 | Prime Minister says searches found no bombs. Northern Ireland police report more than 300 schools | [#1][#2] |
| 2026-11-12 | Second wave at 09:39 from a Philippine Department of Education domain | [#4] |
| 2026-11-12 | Hudson Rock publishes credential-exposure findings for two sender accounts | [#1][#2] |

## 3. Attack Flow

```mermaid
flowchart TD
    A["1. Credential exposure<br/>Infostealer logs 2021 and 2025 T1555.003"] --> B["2. Account access (assessed)<br/>Abused university or ministry mailbox T1586.002"]
    C["2. Alternative path (not excluded)<br/>Sender spoofing or relay abuse T1672"] --> D
    B --> D["3. Mass send, wave 1<br/>2026-11-11 about 09:50 CET"]
    B --> E["3. Mass send, wave 2<br/>2026-11-12 09:39"]
    D --> F["4. Recipient reaction<br/>Police, bomb disposal, evacuations"]
    E --> F
    F --> G["5. Impact<br/>Lost lessons, emergency resources, public fear"]
```

The flow is our reconstruction. Step 2 is an assessment, because no source shows the sending sessions.

## 4. Technical Analysis

### 4.1 Recognising the messages

| Attribute | What the sources report | Source |
|---|---|---|
| Signature | "Mikhail Andropov", presented as leader of a fictitious "Vilayat of Misogynistan" | [#1][#4] |
| Content | Threats against pupils and staff and a bomb aimed at the Prime Minister. Wave 2 also names the seat of government and demands a resignation | [#1][#4] |
| Subject | Wave 1: not reported in the sources. Wave 2: "Messaggio dall'Italia. Siete in pericolo" | [#4] |
| Language | Wave 1 example shown by Hudson Rock is in English. Wave 2 has an Italian subject line | [#1][#4] |
| Wave 1 sender domain | `cloud.dyu.edu.tw`, a Da-Yeh University (Taiwan) sub-domain | [#1][#3][#4] |
| Other sender domains | `den.kfs.edu.eg` (Kafrelsheikh University, Egypt), seen in a newspaper photo. One source only. `r11.deped.gov.ph` (Department of Education, Region XI, Davao) for wave 2 | [#1][#4] |
| Timing | 2026-11-11 about 09:50 CET. 2026-11-12 09:39, time zone not stated | [#3][#4] |
| Attachments, links, IPs, hashes | None published. The `192.0.2.10` address in [#3] is a documentation example, not an indicator | [#3] |

Different addresses were used in different countries, and the Irish media messages came from yet other addresses [#1]. Do not assume one sender domain per campaign. Full sender addresses are deliberately not reproduced here, because the local parts belong to private individuals. Use the domains.

### 4.2 Sender accounts and credential exposure

- **Egypt.** A Vidar record dated 2021-10-01 comes from a Windows 7 Ultimate x64 machine running Chrome. It holds 112 saved credentials. Twenty use the university address and two point to Microsoft sign-in pages. Passwords were reused across services [#1]. The record is more than five years old, so it proves exposure and nothing about current access.
- **Taiwan.** The address appears in AlienTXTBASE data that Hudson Rock dates to more than a year before the threats [#1]. Da-Yeh University found an alumnus account sending a large volume of mail and suspended it. One report says it "appeared to have been compromised" [#1]. Another says the cause had not been established [#3].
- **Philippines.** A `r11.deped.gov.ph` address was reported in March 2025 by US victims of a fake-recruiter scam. Victims were told to reply to a look-alike domain controlled by the scammers [#4]. This only shows the domain's mail had been abused before.
- **What none of this shows.** No source shows that the stolen credentials were valid in November 2026, that session tokens were stolen, or that these credentials sent the threats [#1][#2].

### 4.3 Spoofing, abused account or abused relay

Three scenarios fit the public facts [#3]. Only your own headers and logs can separate them.

| Scenario | What you would typically see | SPF / DKIM / DMARC |
|---|---|---|
| Spoofed `From:` | Sending IP unrelated to the claimed domain | Usually fail or no alignment |
| Valid account abused | Sending IP in the real provider's range, authenticated submission | All can pass |
| Authorised app or relay abused | Provider range, but an application or token rather than webmail | All can pass |

Preserve these artefacts from the original `.eml`: `Received:` hops (read from your own trusted server upwards, because earlier hops can be forged), `Authentication-Results:`, `Return-Path:`, `From:`, `Message-ID:`, `DKIM-Signature:`, timestamps with time zone, and the SMTP queue ID in your logs [#3]. A passing DMARC result proves the channel was authorised, not that the message is harmless.

### 4.4 Physical threat versus cyber threat

| Question | Physical threat | Cyber threat |
|---|---|---|
| What is it? | The claim that a bomb or attack is coming | The way the message reached you: abused accounts, spoofing, leaked credentials |
| Who decides? | Police and competent authorities, with the school's emergency plan | School IT, SOC, CERT |
| Evidence used | Content, context, police assessment | Headers, authentication results, logs, sign-in data |
| Never do | Judge credibility from SPF, DKIM or DMARC | Delay a safety call to finish email forensics |
| Outcome seen | No devices found [#1][#2][#3] | Mailboxes abused in several countries |

The two tracks run in parallel and must not decide each other.

## 5. Cross-Source Assessment

### 5.1 Where sources converge

- The messages were hoaxes, signed "Mikhail Andropov", received on 2026-11-11 by thousands of Italian schools [#1][#2][#3][#4].
- The first-wave sender was tied to a Da-Yeh University domain, and the university suspended an account [#1][#2][#3][#4].
- Nothing proves who sent the messages [#1][#2][#3][#4].

### 5.2 Where sources diverge

| Claim | Source A | Source B | Assessment |
|---|---|---|---|
| Italian recipient schools | About 6,000, from ANSA [#1][#2] | About 6,300 [#4] and "hundreds" in an early post [#3] | Count is recipients, not evacuations. Treat 6,000 to 6,300 as the range |
| Taiwan account status | "Appeared to have been compromised" [#1] | Cause "not yet established" [#3] | Compromise is plausible but unconfirmed |
| Egyptian sender | Linked by a newspaper photo and a public post [#1] | Not mentioned in [#3] or [#4] | Single-source. Treat as unverified |
| One actor or several | No reason to assume one operator [#1] | Likely third parties who bought access [#4] | Neither shown. Several operators remain possible |

[#2] repeats [#1] and adds no independent fact, so there are three independent sources.

### 5.3 Intelligence gaps

- No source from the Polizia Postale, CSIRT Italia, the Ministry or a mail provider is in the platform. Statements by authorities arrive second-hand.
- No full headers, sending IPs or provider logs are public.
- The first-wave subject, the Italian regions affected and the second-wave language are not reported.
- A confirmed list of suspects or arrests would change the attribution. Provider logs would settle the sending method.

## 6. Attribution

**Unattributed.** "Mikhail Andropov" is used in this report only as the name that appears in the emails.

- **Reported:** the name is reported to have appeared in earlier threats against European airports and television broadcasters, with addresses linked to schools or universities abroad [#3]. This is one report, not an official finding.
- **Reported:** the Philippine hacktivist groups mentioned in [#4] are not linked to the threats by any evidence, and that source itself rates third-party buyers of access as the likelier explanation.
- **Assessed:** the repeated signature may be branding, a deliberate link to earlier hoaxes or misdirection. It does not justify naming a person, a group or a state.
- **Trigger to revisit:** arrests or suspects confirmed by the authorities, or provider logs that tie the sends to a specific session.

## 7. Detection & Hunting

### 7.1 Retrospective hunt window

- **Messages:** 2026-11-11T00:00Z to now. Waves started on 2026-11-11 and 2026-11-12, and new ones may follow.
- **Accounts:** 2025-11-01 to now. The Taiwanese exposure was dated more than a year before the threats [#1].

### 7.2 Detection rules

Policy for every rule below: flag and copy to a monitored mailbox. Do not delete or silently quarantine. The message may be a real alert that decision-makers must see, and the original is evidence.

```yaml
title: Inbound mail from domains abused in the November 2026 school bomb-threat hoax
id: 7c3e1a52-9b0d-4f6e-8a21-5d4c0b7e93a1
status: experimental
description: Inbound message from a sender domain reported as abused in the 11-12 November 2026 hoax campaign, or with its known subject or signature. The domains belong to real institutions, so review before acting.
references:
  - https://ti-mindmap-hub.com/report/0fbcfe6e-8fd4-46c2-a7cf-859431a0e14c
  - https://ti-mindmap-hub.com/report/f5cd3994-521b-4355-aa69-db41311b53b8
logsource:
  category: email
detection:
  selection_sender:
    sender_domain:
      - cloud.dyu.edu.tw
      - den.kfs.edu.eg
      - r11.deped.gov.ph
  selection_content:
    - subject|contains: 'Siete in pericolo'
    - body|contains:
        - 'Andropov'
        - 'Misogynistan'
  condition: selection_sender or selection_content
falsepositives:
  - Legitimate mail from the real institutions behind these domains
  - News or security mail quoting the campaign
level: medium
tags:
  - attack.resource_development
  - attack.t1586.002
```

```yaml
title: Leaked credentials risk detection for a user account
id: 2f8b6d94-1c7a-4e35-b0d8-93a6e5c41f27
status: experimental
description: Microsoft Entra ID Protection reports leaked credentials for an account. In the Taiwanese case the exposure predated the abuse by more than a year, so act on it before any misuse.
references:
  - https://ti-mindmap-hub.com/report/64dba8cd-2866-4829-9627-e71be383858f
logsource:
  product: azure
  service: riskdetection
detection:
  selection:
    riskEventType: leakedCredentials
  condition: selection
falsepositives:
  - Password already reset and sessions revoked after an earlier alert
level: medium
tags:
  - attack.initial_access
  - attack.t1078.004
```

Defender for Office 365 / Microsoft Sentinel (KQL), inbound hunt. Subject is the only content field here, so the body signature is covered by the Sigma rule or a transport rule.

```kql
let senderDomains = dynamic(["cloud.dyu.edu.tw", "den.kfs.edu.eg", "r11.deped.gov.ph"]);
EmailEvents
| where Timestamp >= datetime(2026-11-11T00:00:00Z)
| where EmailDirection == "Inbound"
| where SenderFromDomain in~ (senderDomains)
    or SenderMailFromDomain in~ (senderDomains)
    or Subject has_any ("Siete in pericolo", "Andropov")
| summarize Messages = count(), Recipients = dcount(RecipientEmailAddress),
    FirstSeen = min(Timestamp), LastSeen = max(Timestamp)
    by SenderFromDomain, SenderMailFromDomain, SenderIPv4, Subject, DeliveryAction
| order by FirstSeen asc
```

Outbound burst from your own accounts (tune the thresholds to your size):

```kql
EmailEvents
| where Timestamp > ago(24h) and EmailDirection == "Outbound"
| summarize Messages = count(), Recipients = dcount(RecipientEmailAddress)
    by SenderFromAddress, bin(Timestamp, 1h)
| where Messages > 200 or Recipients > 150
| order by Messages desc
```

Exchange Online: two mail flow rules in audit mode. A rule needs all its conditions to match, so sender and content are separate rules. Check the sender-domain matching on a test message before enforcing, then adjust the mailbox name.

```powershell
New-TransportRule -Name "TI school hoax 2026-11 - sender domains" `
  -SenderDomainIs "cloud.dyu.edu.tw","den.kfs.edu.eg","r11.deped.gov.ph" `
  -BlindCopyTo "security-alerts@<your-domain>" `
  -SetHeaderName "X-TI-Campaign" -SetHeaderValue "school-bomb-hoax-2026-11" `
  -SetAuditSeverity High -Mode Audit

New-TransportRule -Name "TI school hoax 2026-11 - content" `
  -SubjectOrBodyMatchesPatterns "Andropov","Misogynistan","Siete in pericolo" `
  -BlindCopyTo "security-alerts@<your-domain>" `
  -SetHeaderName "X-TI-Campaign" -SetHeaderValue "school-bomb-hoax-2026-11" `
  -SetAuditSeverity High -Mode Audit
```

Google Workspace: in the Admin console, open Apps > Google Workspace > Gmail > Compliance and add a content compliance setting for inbound mail. Menu names vary a little between console versions.

```text
Setting:  Content compliance, inbound only
Match 1:  Advanced content match, location Sender header or Envelope sender,
          match type "Matches regex":
          (?i)@(cloud\.dyu\.edu\.tw|den\.kfs\.edu\.eg|r11\.deped\.gov\.ph)$
Match 2:  Advanced content match, location Subject or Body, "Matches regex":
          (?i)(Andropov|Misogynistan|Siete in pericolo)
Any one match is enough.
Action:   Modify message: add custom header X-TI-Campaign, and also deliver to
          the security mailbox. Do not choose reject or quarantine.
```

For past mail, use Email Log Search with the sender domain or subject, and keep the results.

Behaviour matters more than the list. The sender changed from wave to wave [#1][#4], so also alert on a burst of near-identical inbound mail from foreign education or government domains containing words such as bomba, esplosivo, ordigno, bomb, or explosive.

### 7.3 Detection limitations

- Sender domains and phrases are from public reporting. New waves can use new domains and new wording.
- The domains belong to real universities and ministries. Blocking them wholesale is a business decision, not a detection.
- Message-trace tables hold subject but not body text. Body matching needs the gateway rule or a content search.
- Passing SPF, DKIM and DMARC does not make a message safe, and failing does not make the threat real.
- No sending IPs, hashes or message IDs are public, so there is nothing network-level to hunt.

## 8. Response Procedure for Schools and School Offices

These steps are TI Mindmap HUB recommendations. None of the four sources contains an official procedure, so the instructions of the police, the Prefecture, the Ministry and your regional school office take precedence.

1. **Safety first.** Alert the head teacher or emergency lead. Contact the police (112) and follow their direction on whether to evacuate or continue. Sources show both outcomes occurred [#1]. Do not decide from the email's technical details.
2. **Do not reply** to the sender, and do not click anything. Forward the message only to the authorities, not to staff, parents or social media.
3. **Do not delete.** Keep the message where it is. Remove it from user mailboxes only when the police agree.
4. **Preserve the original.** Download it as `.eml` (not a screenshot or a forward) with full headers. Compute a SHA-256 hash, and record who collected it, when, and the time zone. Limit access to it.
5. **Preserve logs.** Keep mail logs and message trace for 11-12 November, including queue IDs, and check how long your provider retains them.
6. **Report.** File a report with the Polizia Postale through the online police station (commissariato di PS online), or at a police station. Tell your regional school office and the Ministry's channel. If your organisation falls under NIS2, check whether a notification to ACN / CSIRT Italia is due. Otherwise a voluntary report is still useful.
7. **Check your own side.** Run the hunts in section 7.2. If one of your accounts sent mail or shows leaked credentials, block it, reset the password through a trusted channel, revoke sessions, review mailbox rules and app permissions, and scan the device. Resetting alone is not enough [#1].
8. **Protect personal data (DPO).** Do not publish sender addresses, display names or screenshots showing them. They belong to private individuals who are probably victims. A personal-data breach assessment is needed only if your own accounts or data were involved.
9. **Review afterwards.** Record the timeline and the decisions, and update the emergency plan with the police contact chain.

## 9. Indicators of Compromise

> No network, file or hash indicators have been published for the messages themselves [#3]. The sender domains below are legitimate institutions that were abused. They are listed for reference only and are deliberately not in an exportable table.

| Reference domain (abused, do not blocklist) | Owner | Context | Source |
|---|---|---|---|
| cloud[.]dyu[.]edu[.]tw | Da-Yeh University, Taiwan | Wave 1 sender. Account suspended by the university | [#1][#3][#4] |
| den[.]kfs[.]edu[.]eg | Kafrelsheikh University, Egypt | Seen in a newspaper photo. Single source | [#1] |
| r11[.]deped[.]gov[.]ph | Department of Education, Region XI, Philippines | Wave 2 sender. Used in a 2025 scam | [#4] |

### Related fraud infrastructure (2025, separate campaign)

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| Domain | `merztherapeuticscareer[.]com` | Look-alike domain from the March 2025 fake-recruiter scam that used a `r11[.]deped[.]gov[.]ph` address. The link to the 2026 threats is only the shared sender domain | Low | [#4] |

## 10. MITRE ATT&CK

| Tactic | Technique | Evidence | Source |
|---|---|---|---|
| Credential Access | T1555.003 Credentials from Web Browsers | Saved Chrome credentials in a Vidar record from 2021 | [#1] |
| Resource Development | T1586.002 Compromise Accounts: Email Accounts | Assessed. Taiwanese account sent anomalous volume and was suspended | [#1][#3] |
| Initial Access | T1078.004 Valid Accounts: Cloud Accounts | Suspected only. No sign-in logs are public | [#1] |
| Defense Evasion | T1672 Email Spoofing | Alternative scenario, not excluded | [#3] |

## 11. Sources

| # | Title | Source | Published | TI Mindmap HUB |
|---|---|---|---|---|
| 1 | School Bomb Threats: Hudson Rock Finds Reported Sender Accounts in Infostealer Data | infostealers.com (primary, vendor) | 2026-11-12 | [Open](https://ti-mindmap-hub.com/report/64dba8cd-2866-4829-9627-e71be383858f) |
| 2 | The School Bomb Threats Came From Accounts Already in Stolen Data | securityaffairs.com (secondary) | 2026-11-12 | [Open](https://ti-mindmap-hub.com/report/3388275b-3c64-4569-8da9-ca67aefd3681) |
| 3 | Bomb Threats at Schools: Email Origins, Suspicious Account, and Technical Analysis | iannaconealessandro.it (secondary) | 2026-11-11 | [Open](https://ti-mindmap-hub.com/report/0fbcfe6e-8fd4-46c2-a7cf-859431a0e14c) |
| 4 | School Bomb Threats Linked to a 2025 Online Fraud Scheme | decripto.org (secondary) | 2026-11-12 | [Open](https://ti-mindmap-hub.com/report/f5cd3994-521b-4355-aa69-db41311b53b8) |

## 12. Pivot in TI Mindmap HUB

- **Read the sources with their mindmaps:** every row of the Sources table opens the platform report, with its summary, mindmap and extracted entities.
- **Search these indicators across all reports:** [IoC Search](https://ti-mindmap-hub.com/ioc-search) · [CVE Search](https://ti-mindmap-hub.com/cve-search)
- **Load them into your TIP or SIEM:** [STIX 2.1 bundles](https://ti-mindmap-hub.com/stix-bundles)
- **Ask your AI assistant about this campaign:** [MCP integration](https://ti-mindmap-hub.com/mcp-integration)

---

## Methodology & Changelog

- **Method:** cross-source synthesis of 4 reports collected by TI Mindmap HUB between 2026-11-11 and 2026-11-13, retrieved through the TI Mindmap HUB MCP server. Duplicates removed: 0. [#2] is derivative of [#1] and is kept for the ANSA figures and the Prime Minister's statement, so there are 3 independent sources.
- **Scope note:** this topic has no advisory from the Polizia Postale, CSIRT Italia or the Ministry in the platform, and the four sources were ingested within hours of each other. It was published at the requester's request and should be revised when primary sources are added.
- **Search note:** the name is spelled "Mikhail" in every source. Searches for "Michail", "Andropov" and Italian terms returned no further reports.
- **2026-11-13:** first publication.

*This report is derived from publicly available sources. It is provided for defensive purposes, as is, without warranty.*
