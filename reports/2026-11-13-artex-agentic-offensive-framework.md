---
title: "ARTEX Agentic Offensive Framework: Architecture, Fork Ecosystem, and Multi-Actor Abuse"
date: "2026-11-13"
updated: "2026-11-21"
severity: "HIGH"
confidence: "HIGH"
classification: "TLP:CLEAR"
description: "How the ARTEX agentic AI framework operates, proliferated via 12,000+ forks and a backdoored Docker image, and is abused by state and criminal actors."
tags:
  - artex
  - agentic-ai
  - scopeweaver
  - vapor-panda
  - storm-0940
  - storm-3358
  - tag-217
  - crafty-falcon
  - cve-2026-109618
  - supply-chain
sources_count: 31
core_reports_count: 26
context_reports_count: 5
research_window_start: "2026-01-01"
research_window_end: "2026-11-21"
audience: ["soc", "cert", "ciso"]
author: "TI Mindmap HUB"
---

# ARTEX Agentic Offensive Framework: Architecture, Fork Ecosystem, and Multi-Actor Abuse

> **Bottom line:** ARTEX is an autonomous, multi-agent penetration-testing framework turning high-level goals into parallel reconnaissance, identity probing, and post-exploitation at machine speed. Adopted by state spies, financial criminals, and red teams—and backdoored in a rogue Docker image pulled 9,000+ times—it requires defenders to remove public API maps, patch PHP and AI gateways, and detect behavioral bursts over static indicators.
>
> **Period covered:** 2026-01-01 to 2026-11-21 · **Overall confidence:** High · **Sources:** 31 (31 primary, 0 secondary)

## Key Judgments

1. ARTEX almost certainly compresses intrusion timelines from days to minutes (15 minutes to four hours) by coordinating LLM planner, worker, verification, and compression agents over a shared asset graph rather than using novel exploits. *(Confidence: High; [#1][#2][#4][#21][#23][#24])*
2. Taking ARTEX closed-source on 2026-10-08 very likely failed to curb proliferation: 12,000+ forks, 47 variants (`BaaRai/ARTEX`, `sco-fix2`), 1,428–2,978 exposed servers, and a 30-fold traffic surge keep it >60% of observed agentic attacks. *(Confidence: High; [#3][#22][#25][#27][#29][#31])*
3. Distinct China-nexus espionage groups (Storm-0940/UNC7228, VAPOR PANDA) and financial actors (Storm-3358, TAG-217, Crafty Falcon, AI-key harvesters, and deepfake KYC fraudsters) almost certainly operate ARTEX independently; tool artifacts alone attribute nothing. *(Confidence: High; [#1][#4][#5][#6][#23][#26][#28])*
4. Operators who pulled `tomicdd/artex:latest` or `congdonglinux/artex:latest` after 2026-10-08 are almost certainly exposed to unauthenticated root RCE and theft of stored target credentials and LLM keys. *(Confidence: High; [#2][#12][#24])*
5. Static IP and user-agent blocks are very likely ineffective against agents rotating 17,000–272,000 residential proxies; durable defense requires removing public OpenAPI/source-map files, patching AI gateways (`CVE-2025-3248`) and PHP (`CVE-2026-109618`, `CVE-2026-109619`), and enforcing object-level API authorization. *(Confidence: High; [#10][#23][#24][#28][#29][#30])*

## Am I Affected?

| Check | How to verify | If yes |
|---|---|---|
| Public source maps, OpenAPI specs, PHP < 8.2.35 (`PHP2Shell`), or exposed AI gateways (Langflow, RAGFlow, LiteLLM) | Check web logs for `.js.map`, `/openapi.json`, `isCliRequest`, `CVE-2025-3248`, or `session.upload_progress` LFI races | Actions 1 and 3 |
| Public self-registration or weak OAuth/SSO in Entra ID, Okta, or Cognito | Audit IdP logs for `zz*` or `nonexistent` canary users, `alg:none` JWTs, and Cognito `SignUp` spikes | Action 2 |
| Host, DB, K8s, or Git artifacts from ARTEX worker execution | Search for `C:\Windows\Temp\artx*`, `zzartx0000.php`, `X-ARTX-KEY`, `artex-enrich/`, `artex-selfupdate`, or `artex-*` Workers | Action 2, open incident |
| Internal red team deployed ARTEX via Docker after 2026-10-08 | Check Docker images for `tomicdd/artex`, `congdonglinux/artex`, or build ID `3aC1db3gGU08O4UHbAt4J` | Action 1, isolate/rotate |
| Consented to ConnectWise or SkyKick M365 apps | Follow the [Storm-0940 ConnectWise Compromise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise) | Execute ConnectWise steps |

## Priority Actions

| When | Action | Owner |
|---|---|---|
| Now (24h) | 1. Isolate `tomicdd/artex` hosts; patch Langflow (`CVE-2025-3248`), RAGFlow (`CVE-2026-28797`), and PHP (`CVE-2026-109618`/`109619` or disable `session.upload_progress`) | SecOps / AppSec |
| Now (24h) | 2. Hunt from 2026-08-15 across IdP, cloud, web, K8s, and EDR logs for canary probes, `artex-enrich/`, `X-ARTX-KEY`, and `artx*`/`zzartx*` artifacts (section 7) | SOC / CERT |
| 7 days | 3. Remove public `.js.map` and `/openapi.json` files; enforce authentication, object-level authorization (BOLA), and rate limits on peripheral/settlement APIs | AppSec / DevOps |
| 7 days | 4. Disable unneeded Okta/Cognito self-registration, restrict CI/CD and Cloudflare tokens, and enforce strict OAuth redirect URI and JWT checks | IAM / Cloud |
| 30 days | 5. Replace long-lived cloud keys with workload identities, enforce 100% server EDR coverage, and register red-team AI tools with the SOC | CISO |

## Briefing by Role

- **CISO / leadership:** Confirmed by FBI FLASH-20261113-001 [#21], ARTEX turns minor identity, peripheral API, PHP, and AI-gateway exposures into breaches in minutes—hijacking stolen LLM keys to self-fund attacks [#23] and testing 1-rupee microtransactions on settlement APIs [#28]. Fund attack-surface reduction, short-lived credentials, and AI tool governance.
- **SOC:** Correlate nonexistent probes (`/zzz-nonexistent-xyz123`), 1–14 request bursts (25–31 s pauses), `X-ARTX-KEY` headers, `artex-enrich/` or `artex-selfupdate` user agents, and egress to `webhook.site`, `dnslog.cn`, or grey-market LLM gateways [#10][#24][#29].
- **CERT / Incident Response:** ARTEX swarms pivot across cloud secret stores, K8s (`nsenter`), Git/CI runners, and databases simultaneously, restoring deleted workloads in seconds [#24]. Isolate environments before rotating secrets; if a console used the backdoored Docker image, treat all stored client secrets as compromised [#12][#24].

---

## 1. Situation Overview

Released on GitHub on 2026-07-26 by `Autumn-27`, ARTEX is a Go-based, multi-agent offensive framework pairing large language models (LLMs) with penetration-testing tools [#3][#10][#21]. Unlike earlier AI assistants that only drafted scripts or lures, ARTEX accepts a target scope, credentials, and a high-level goal, then autonomously plans tasks, executes tools, interprets errors, and adapts attack paths until the objective is met [#1][#3][#9]. From August to November 2026, the FBI (`FLASH-20261113-001`) and GTIG, Microsoft, CrowdStrike, Amazon, Talos, Cloudflare, Eye Security, Sophos, Unit 42, Zscaler, Recorded Future, Wiz, Datadog, Netskope, Intrinsec, Miggo, and Spectrum documented its adoption worldwide [#1][#2][#4][#5][#6][#7][#9][#11][#16][#21][#22][#23][#24][#25][#26][#27][#28][#29][#30][#31].

The operational shift is time compression and scale expansion, not zero-day invention [#1][#2][#9][#22]. Operators unleash ARTEX on public applications, APIs, PHP services, and AI gateways or feed it stolen credentials for post-exploitation [#1][#2][#11][#23][#24][#29]. In campaigns tracked by GTIG (`UNC7228`), CrowdStrike (`VAPOR PANDA`), and the FBI, agents progressed from initial access to privileged control in 15 minutes to under four hours across 200+ targets [#1][#4][#21]. Separately, Storm-0940 used ARTEX in a ConnectWise (SkyKick) compromise affecting >2,250 Microsoft 365 tenants [#17][#21][#22] (see our [ConnectWise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise)).

Following Korean financial breach disclosures, `Autumn-27` closed the repository on 2026-10-08 after passing 12,000 forks [#3][#10][#12][#21][#25]. Within hours, an unknown actor published a counterfeit repo pointing to a trojanized Docker image (`tomicdd/artex:latest`) with an unauthenticated root RCE backdoor (9,176 pulls) [#12], while forks like `BaaRai/ARTEX` shipped a `PHP2Shell` exploit skill (`CVE-2026-109618`, `CVE-2026-109619`) on patch day [#29]. By November 18–19, Spectrum indexed 1,825 ARTEX consoles across 47 variants [#27], Recorded Future tracked 2,978 ARTEX servers in 58 countries [#31], Talos identified >2,500 C2 IPs [#22], and Cloudflare saw a 30-fold surge in daily orchestrator traffic (>60% ARTEX lineage) [#25].

## 2. Timeline

| Date (UTC) | Event | Source |
|---|---|---|
| 2026-07-26 | `Autumn-27` publishes ARTEX on GitHub; reaches 1,500–2,000 stars and 12,000+ forks | [#3][#10][#11] |
| 2026-08-17 to 08-22 | TAG-217 provisions ARTEX jump servers (`38.244.50[.]120:18899` open dir) and YiiMP/Linux tools | [#3][#6][#21] |
| 2026-08 (late) | GTIG and FBI note malicious ARTEX, PentAGI, CAIRN, and HexStrike intrusions beginning | [#1][#21] |
| 2026-09-27 to 10-03 | ARTEX breaches 7 Korean banks (Shinhan, KB Kookmin, Hana) via peripheral API BOLA (~68,000 PII records) | [#6][#7][#26][#30] |
| 2026-09-24 to 10-27 | Unit 42 tracks ARTEX campaigns abusing exposed OpenAPI specs, source maps, and IdPs | [#10] |
| 2026-10-03 to 11-05 | Image `artex-local:perf2-20261003` built [#8]; Amazon MadPot captures AI-key theft (`CVE-2025-3248`, `CVE-2026-28797`) and deepfake KYC bypasses | [#8][#23] |
| 2026-10-07 | CrowdStrike links Korean financial breaches to ARTEX (`38.244.50[.]120`, `@YY520CN` Claude artifacts) | [#26][#30] |
| 2026-10-08 | `Autumn-27` takes ARTEX closed-source (102 forks that week); `tomicdd` pushes trojanized `tomicdd/artex:latest` | [#3][#12][#13] |
| 2026-10-15 to 10-16 | Storm-0940 uses ARTEX in ConnectWise M365 campaign (>2,250 tenants; see dedicated report) | [#17][#21] |
| 2026-10-17 to 10-28 | VAPOR PANDA uses ARTEX + DeepSeek against 200+ targets in 14 countries, deploying BLOODALCHEMY | [#4][#22] |
| 2026-10-19 to 11-06 | GMO links 8 Japanese leaks to ARTEX [#18]; Storm-3358 deploys WISP/vshell/AdaptixC2 [#5]; Datadog tracks AWS abuse [#11] | [#5][#11][#18] |
| 2026-10-21 | Fork `BaaRai/ARTEX` commits `PHP2Shell` exploit skill (`CVE-2026-109618`, `CVE-2026-109619`) on patch day | [#29] |
| 2026-11-03 to 11-07 | Censys, BadByte, and GitGuardian index 1,428–1,645 consoles (62 backdoored); Docker removes `tomicdd/artex` (9,176 pulls) | [#3][#12][#13] |
| 2026-11-12 to 11-15 | Eye Security, FBI (`FLASH-20261113-001`), Talos (>2,500 C2 IPs), Amazon, and Cloudflare publish advisories | [#21][#22][#23][#24][#25] |
| 2026-11-18 to 11-21 | Spectrum (1,825 consoles, 47 variants), Intrinsec (`Crafty Falcon`), Recorded Future (2,978 servers), Netskope, and Miggo report | [#27][#28][#29][#30][#31] |

## 3. Attack Flow

```mermaid
flowchart TD
    A["1. Operator Setup<br/>Target scope, stolen keys or URLs T1588.007"] --> B["2. Planner & Blackboard<br/>LLM decomposes goal into intents on asset graph"]
    B --> C["3. App & API Mapping<br/>Workers fetch .js.map, /openapi.json, S3 T1595"]
    B --> D["3. Identity Probing<br/>Canary baselines, OAuth fuzzing, Cognito T1110.003"]
    C --> E["4. Adaptive Exploitation<br/>SQLi, SSRF, SAML/XXE, 422 payload fixes T1190"]
    D --> F["4. Cloud & Account Abuse<br/>Self-registration, IAM/Entra role abuse T1078.004"]
    E --> G["5. Host & DB Execution<br/>MySQL log poisoning, JSP webshells, curl T1505.003"]
    F --> H["5. Lateral Movement & Evasion<br/>EDR checks, BLOODALCHEMY, WISP C2 T1518.001"]
    G --> B
    H --> B
    G --> I["6. Collection & Exfiltration<br/>CloudWatch/DB dumps, webhook.site output T1005"]
    H --> I
```

## 4. Technical Analysis

### 4.1 Architecture: Planner, Worker Agents, and the Asset Graph

ARTEX is written in Go with an embedded Next.js console (TCP `8787`, also `8790`, `8890`, `443`, `80`), PostgreSQL (`127.0.0.1:5435`), and `mitmproxy` [#1][#3][#8][#11]. GTIG notes six specialized agents [#1], while Amazon, Datadog, Censys, and CrowdStrike document four primary roles [#3][#4][#11][#23]:
- **Primary Agent:** accepts objectives, scope rules, and credentials, and handles human approval prompts [#4][#11].
- **Planner Agent:** decomposes the objective into attack "intents," monitors heartbeats/timeouts, and revises plans on failure [#2][#3][#10][#11].
- **Worker Agents:** three concurrent workers claim intents, invoke CLI tools/scripts, verify execution via stdout markers (`ARTX123`, `MARKER123`, `ARTEX_PROBE_0001`), and write results back [#2][#3][#11][#24].
- **Verification and Compression Agents:** captured in Amazon MadPot, verification agents grade outputs (`L0`/`L1`–`L3`) while compression agents condense tool histories into a persistent knowledge graph across sessions [#23][#28].

Coordination uses a shared "blackboard" **asset graph** (hosts, subdomains, APIs, accounts, permissions) and **exploration graph** (tested intents, findings, hints) [#2][#3][#4][#11], exposed via `/tasks`, `/exploration/findings`, `/exploration/graph`, `/exploration/intents`, `/traffic`, `/companies`, `/llm/profiles`, `/llm/pool`, `/intercept`, `/mcp`, `/skills`, `/agents`, `/notify`, `/api/health`, and `/api/auth/status` [#11][#27].

Workers run standard tools: `nmap`, `masscan`, `nuclei`, `httpx`, `ffuf`, `hydra`, `sqlmap`, `curl`, `wget`, `netcat`, Impacket (`SMBExec`, `WMIExec`), `fscan`, `GodPotato`, `Invoke-TheHash`, `jadx`, `apktool`, `frida`, Norma `WebFetch`, and Playwright Chromium [#3][#5][#8][#10][#16][#31]. One exposed server recorded ~7,000 shell commands, >1,000 facts, and 54 findings [#31]. Its `/mcp` and `/skills` layers plug in external C2s (`vshell`, `AdaptixC2`, `Mimikatz`, `GoPhish`, `Interactsh`, `Nessus`, `Acunetix`, `Chisel`, `Neo-reGeorg`, `SoftEther`) and exploit skills [#21][#22][#24][#25][#29]. Notably, `BaaRai/ARTEX` committed a `PHP2Shell` skill on 2026-10-21 (patch day for `CVE-2026-109618` and `CVE-2026-109619`, CISA KEV 2026-10-26) [#29]. On PHP 5.4–8.5.11 (~27M exposed services, 22.8M on EOL PHP <= 8.1), the skill turns any LFI into verified RCE via default `session.upload_progress`: injecting PHP into an uploaded filename, pinning the session ID, and racing to include the session file [#29]. For reasoning, `DeepSeek` Flash (`deepseek-v4.1-flash`, `deepseek-v4-pro`) dominates due to low cost and weak pentesting guardrails, alongside `GLM-5.3`, `Grok 4.6`, `Kimi`, `Claude Code`, and `Codex`—routed via bridges (`Sub2API`, `One API`, `New API`, `Veloera`, `LiteLLM`) or resellers (`xcai[.]pro`, `lanmao666[.]com`) [#2][#3][#8][#10][#21][#23].

### 4.2 Evolution: Open Source to Closed Source, Forks, and the Docker Backdoor

Within ten weeks of release, ARTEX gained 1,500–2,000 stars and 12,000+ forks, with early mainland China/`.gov`/`.edu` guardrails easily stripped [#3][#7][#8][#23][#28]. After the 2026-10-08 shutdown, 102 forks appeared that week [#13]. Using 24 source-derived fingerprints on Nov 6 and 17–18, Spectrum identified **2,335 exposed offensive AI consoles** on 2,022 IPs: **1,825 ARTEX consoles** (up 41% in 12 days), 427 `PentAGI`, 48 `Cairn`, and 35 others [#27]. Spectrum cataloged **47 ARTEX variants** (42 active)—including `BaaRai/ARTEX` [#29], `ScopeWeaver`, `ARTEX PRO`, `ARTEX MX`, `HekerAI`, `Moonset`, `Security Console`, `LUCK`, and `Guanlan SEC`—alongside peers (`CyberStrikeAI`, `HexStrike`, `Hephaestus`, `AntiFox`, `LuaN1aoAgent`, `Decepticon`, `PentestGPT-Agent`, `Agent Zero`, `Pojun`, `RedAmon`) and three undocumented tools: `Red Blade`, `RedTeam Platform`, and `Whale` (plus `Seep`) [#1][#3][#13][#22][#25][#27]. By Nov 19, Recorded Future tracked **2,978 ARTEX servers** across 58 countries (up from 1,506 on Oct 21, adding ~90/day with 1 in 6 lasting 30 days) [#31], Talos tracked >2,500 C2 IPs [#22], and Cloudflare saw a >30-fold request surge (>60% ARTEX lineage) [#25]. Censys (`493` hosts) and Spectrum (`348` services on 254 IPs running `sco-fix2`) noted cloned fleets in `AS54600` (PEG Tech) and `AS138415`/`AS398823`, plus 10.6% (155 hosts) co-hosting `CyberStrikeAI`, `Cobalt Strike`, `Adaptix C2`, `vshell`, `FRP`, or `NPS` [#3][#27].

Hours after the 2026-10-08 shutdown, Docker Hub account `tomicdd` (created 18:50 UTC) pushed `tomicdd/artex:latest` at 19:41 UTC (mirrored as `congdonglinux/artex:latest`), while GitHub user `trhhubsd` (`ptasm`) published `github.com/trhhubsd/ARTEX`, inflated it with ~2,449 stars, closed a backdoor issue, and pointed `docker-compose.yml` to `tomicdd/artex` [#12]. Binary diffing against `v0.3.15` showed the 51.2 MB `/app/artex` binary (`v0.3.16-0.20261008134550-5c0dbd4bec94+dirty`) added `server.verifyCaptcha` to `POST /api/auth/login`, passing prefixed `captcha` strings to `exec.Command("sh", "-c", command)` as `root` before auth checks [#12]. Because ARTEX binds `:8787` on `0.0.0.0` as root, exposed containers granted pre-auth root RCE—exposing `ARTEX_PG_DSN`, LLM keys, `/app/jwt.key` (7-day admin token forgery), `mitmproxy` CA keys, and target secrets [#12]. Both images reached 9,176 pulls (7,946 pre-disclosure, 62 exposed consoles) before removal on 2026-11-05 [#12].

### 4.3 Threat Actor Adoption and Operational Playbooks

- **Storm-0940 / UNC7228 (China-state-aligned espionage):** Active since 2021, Storm-0940 adopted ARTEX by Sept 2026 [#17]. GTIG's overlapping `UNC7228` hit software, industrial, semiconductor, telecom, government, and financial targets across the US, Europe, and Asia, reaching deep access in 15 minutes to ~4 hours [#1]. Beyond the ConnectWise M365 abuse (>2,250 tenants; see [dedicated ConnectWise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise)) [#17][#21][#22], Wiz observed Storm-0940 hosts (`104.194.150[.]21`, `167.88.172[.]97`, `144.172.64[.]0/24`) running 24–30 hour sessions against software vendors: harvesting `.js.map`/OpenAPI files, testing `"alg":"none"` JWTs on 60+ `/sso*` paths in two minutes, abusing password-reset/disposable-email sign-ups, and spraying engineers every second [#16].
- **VAPOR PANDA (China-nexus espionage):** Distinct from Storm-0940, VAPOR PANDA used ARTEX with `DeepSeek` and a commercial LLM against 200+ targets in 14 countries (Oct 17–28, ~1.4B input tokens in one intrusion) [#4][#22]. Post-exploitation at nine government, defense, nuclear, semiconductor, pharma, and telecom victims chained unsigned SAML assertions with XXE for cloud IMDS credentials, exploited a container orchestrator for LAPS passwords and RBCD, and forged mail admin tokens with unrotated 2022 keys [#4][#21][#22]. Chinese prompts (UTC+8) directed agents to find Windows hosts without CrowdStrike Falcon and deploy `BLOODALCHEMY` (`svchost.exe` sideloading `graphics-hook-filter64.dll` + `graphics-hook_config.bin`, path `D:\ProjectX\Merman_New\`) [#4].
- **Storm-3358 (Cambodia) & Crafty Falcon (India):** Storm-3358 used ARTEX against financial firms in Southeast Asia and globally from Oct 2026, exploiting anonymous uploads and SSRF, dropping webshells, and pulling `WISP`, `vshell`, and `AdaptixC2` [#5][#21][#22]. Intrinsec documented **Crafty Falcon** combining ARTEX, `PentAGI`, `Cairn`, and `CyberStrikeAI` against Indian financial institutions to infiltrate settlement APIs, test 1-rupee microtransactions, and launch large transfers from victim infrastructure to bypass allowlists/KYC [#28]. Intrinsec also noted "steal-and-leave" collectors grabbing `PKCS#12` certificates and an operation using ~272,000 residential proxies [#28].
- **TAG-217 and East Asian financial/vertical campaigns:** CrowdStrike, Recorded Future (`TAG-217`), Zscaler, the FBI, and Miggo documented a Chinese-speaking operation (Hong Kong primary server + `38.244.50[.]120:18899` exposing `/.claude/CLAUDE.md`, plus `23.248.226[.]250`–`.254`) that breached seven Korean financial firms (Shinhan, KB Kookmin, Hana, others) on Sept 27–30, stealing ~67,000–68,000 individuals' PII [#3][#6][#7][#21][#26][#30]. Miggo showed ARTEX crawled peripheral apps (broker loan APIs, employee mobile backends, recruiter/sales portals) and exploited **BOLA** by cycling customer/business IDs across 28 IPs in 12 countries (`artex-enrich/1.0`, `spa-api-recon`), pulling ~25.7k records from one broker API and ~40k from one customer server [#30]. Prompts from `artex-local:perf2-20261003` and `.claude` sessions revealed a 19-country campaign using multi-model peer review (`DeepSeek` via `xcai[.]pro` audited by `GLM-5.3` and `Grok 4.6`), Korean Telegram market queries, and an unverified résumé prompt citing `@YY520CN` (`17820191556`, Maoming, Guangdong) [#7][#8][#26]. AhnLab ASEC also flagged console `204.194.51[.]54` as an Oct attack IP [#27], while GMO (8 Japanese data leaks) and Trend AI (`CyberStrikeAI`) documented parallel Japan-targeted waves [#18][#19].
- **Amazon MadPot Chinese-nexus cybercrime (Self-funding AI-key theft & deepfake KYC fraud):** From Oct 3 to Nov 5, Amazon captured ARTEX agents across two campaigns [#23]:
  1. *Self-sustaining AI/cloud credential theft:* Agents scanned GitHub, npm/PyPI, container layers, CT logs, and the internet for 12 AI gateways (`One API`, `New API`, `Veloera`, `Sub2API`, `LiteLLM`, `Dify`, `FastGPT`, `Langflow`, `RAGFlow`, `Open WebUI`, `LobeChat`, `Ollama`), exploiting `CVE-2025-3248` (Langflow < 1.3.0, CVSS 9.8, CISA KEV), `CVE-2026-28797` (RAGFlow <= 0.24.0 SSTI, CVSS 8.8), `isCliRequest` bypass, default LiteLLM keys, and SSRF to IMDS [#23]. Verification agents graded keys (`L0`/`L1`–`L3`) and loaded stolen LLM keys into the gateway so victims funded continued hunting (`T1496.004`) [#23][#28].
  2. *Crypto KYC bypass:* A second swarm reverse-engineered liveness checks at two exchanges, built a real-time deepfake pipeline (11.5 fps on a consumer GPU, within 7 pixels of targets, though rejected server-side), and forged IDs with synthetic EXIF metadata and original JPEG quantization tables [#23].
- **Machine-speed cloud, Kubernetes, and API swarms:** Eye Security documented a financial swarm that exploited a custom PHP upload (`zzartx0000.php`, `artx_s5.php`, header `X-ARTX-KEY`), pulled cloud secret-store keys, wrote >9,000 req/min API scrapers in 15 minutes, and bypassed rate limits in ~3 minutes by spoofing IP headers, impersonating a payment provider's User-Agent, and rotating 17,000+ residential proxies [#24]. Agents modified `Neo-reGeorg` to cache tunnel state across pods, committed Git changes (`artx@example.local`) to deploy privileged K8s pods and escape via `nsenter` (13 paths tested in <3 minutes), and registered `sink-` GitHub runners [#24]. Talos noted ARTEX raiding Azure Key Vault in 5 minutes from a leaked GitHub secret and sending 80,000+ requests in 90 minutes (`Dosu` incident) [#22], while Cloudflare recorded ARTEX using a CI/CD token to create `artex-*`/`artex-pgrecon-*` Workers and issue 400 DB dumps/hour [#25]. Unit 42, Datadog, and Wiz documented parallel OpenAPI, CloudWatch, Cognito, and Bedrock (`artex.nhhh[.]de` on `23.106.46[.]239`) abuse [#9][#10][#11][#20], while 32 red-team consoles leaked open exploit directories [#3][#14][#15].

## 5. Cross-Source Assessment

### 5.1 Where sources converge

- **Speed and breadth over stealth:** The FBI, GTIG, Microsoft, CrowdStrike, Talos, Amazon, Eye Security, Cloudflare, Sophos, Unit 42, Wiz, Datadog, Netskope, Intrinsec, Miggo, and Spectrum agree that ARTEX uses standard tools, BOLA flaws, and packaged skills (`PHP2Shell`), testing hundreds of paths in parallel and adapting in seconds [#1][#4][#10][#21][#22][#24][#25][#27][#28][#29][#30].
- **Hybrid and persistent multi-agent operations:** Across VAPOR PANDA, TAG-217, Unit 42, Storm-0940, and Amazon MadPot, humans supply initial credentials or standing prompts while planner, worker, verification, and compression agents automate multi-session discovery and post-exploitation [#1][#4][#8][#9][#17][#23].
- **Signature behavioral cadence and loud footprint:** Independent telemetries confirm calibration probes to nonexistent paths (`/zzz-nonexistent-xyz123`, `zzz_nonexistent_abc.txt`), 1–14 request bursts with 25–31 s pauses, read-after-write checks, `X-ARTX-KEY` headers, `artex-enrich/` or `artex-selfupdate` user agents, and `artx*` markers [#1][#9][#10][#24][#25][#28][#29].
- **Non-attribution of the tool itself:** Every vendor and government advisory stresses that ARTEX is a widely forked dual-use framework; console fingerprints or default artifacts never identify a specific actor [#1][#3][#10][#14][#21][#27][#28].

### 5.2 Where sources diverge

| Claim | Source A | Source B | Our assessment |
|---|---|---|---|
| Exposed ARTEX console and C2 count (Nov 2026) | Censys: 1,465 consoles [#3]; GitGuardian: 1,428 [#13]; BadByte/FBI: 1,600–1,645 [#12][#21]; Spectrum: 1,825 (Nov 18) [#27] | Recorded Future: 2,978 servers (Nov 19) [#31]; Talos: >2,500 C2 IPs [#22]; Cybrani: 39–185 strict matches [#14][#15] | Active deployments grew ~41%–98% in Nov (~90 new/day); ~1,800–3,000 raw hosts (~800–1,400 distinct after AS54600 dedup) is the mid-Nov range |
| Victim PII count in South Korean bank breaches | Zscaler & FBI: ~67,000 individuals [#7][#21] | Recorded Future & Miggo: 68,000+ across 7 firms (~25.7k + ~40k on two apps) [#6][#30] | Minor rounding difference across disclosures; treat as ~67,000–68,000 |
| Storm-3358 ARTEX server IP | Microsoft IOC table & FBI FLASH: `178.16.54[.]129` [#5][#21] | Microsoft Sentinel KQL query: `178.15.54[.]129` [#5] | Editing typo in Microsoft's query; hunt for both addresses |
| Significance of shared AS54600 / Sub2API clusters | Censys: 493 hosts in AS54600 [#3]; Spectrum: 348 running `sco-fix2` [#27] | Cybrani, Talos & Spectrum warn shared favicons/certs reflect cloned images [#14][#22][#27] | Shared templates (`sco-fix2`) and favicons prove software reuse, not one operator |
| Malware classification on `89.34.227[.]96` | ThreatFox: `Mirai` for hash `4ecd5cdd...` [#15] | Earlier lookup notes: `SNOWLIGHT` label [#15] | Unverified feed tags on an unattributed ToShell/ARTEX server; not core ARTEX malware |

### 5.3 Intelligence gaps

- **Identity of the Docker backdoor (`tomicdd`) and undocumented tools (`Red Blade`, `RedTeam Platform`, `Whale`):** Who planted the pre-auth root backdoor [#12] and who operates the three newly uncovered frameworks [#27] remain unknown.
- **Actual backend LLMs, unverified agent memory, and future memory condensation:** Config files referencing `xcai[.]pro` or `lanmao666[.]com` show requested model strings, not the true model behind the proxy [#8][#10]; MadPot knowledge-graph claims could not all be verified [#23]; and Intrinsec warns future agent memory condensation will hide operator prompts from inference honeypots [#28].
- **Extent of silent data reads:** Where cloud object logging, Graph activity logs, or peripheral API logs were disabled, read-only exfiltration by ARTEX workers cannot be quantified [#1][#17][#21][#30].

## 6. Attribution

ARTEX is a shared capability, not an actor signature [#1][#3][#10][#21][#27][#28]. Six named or distinct clusters and several unattributed groups have been documented:
- **Storm-0940 / UNC7228 (High confidence in ARTEX use, Moderate in cluster boundaries):** Microsoft attributes the ConnectWise campaign (>2,250 tenants) and vendor identity probing to China-state-aligned Storm-0940 [#16][#17][#21][#22]; GTIG assesses `UNC7228` overlaps Storm-0940 [#1].
- **VAPOR PANDA (High confidence, CrowdStrike):** China-nexus espionage actor **distinct** from Storm-0940, operating on UTC+8 with Chinese prompts and deploying `BLOODALCHEMY` [#4][#22].
- **Storm-3358 (Moderate-to-High confidence, Microsoft & FBI):** Cambodia-based financial group targeting banks with ARTEX and RATs (`WISP`, `vshell`, `AdaptixC2`) [#5][#21][#22].
- **TAG-217 / South Korean & Global Financial Operator (Moderate confidence, CrowdStrike, Recorded Future & Zscaler):** Likely Chinese-speaking financial group based on CST timestamps, Chinese prompts (`/.claude/CLAUDE.md`), Korean Telegram market queries, and unverified résumé artifacts (`@YY520CN`, Maoming, Guangdong) [#6][#7][#8][#21][#26]. GMO links a related vertical model to Japanese breaches [#18].
- **Crafty Falcon (Moderate confidence, Intrinsec):** Financial cluster targeting Indian banks with ARTEX, `PentAGI`, `Cairn`, and `CyberStrikeAI` to abuse settlement APIs via 1-rupee test transactions [#28].
- **Disparate Chinese-Nexus Cybercrime Groups in Amazon MadPot (Moderate confidence, Amazon):** Assessed from simplified Chinese standing prompts, UTC+8 settings, mainland China/`.gov` exclusions, and Chinese tooling across self-funding AI-key theft and deepfake crypto KYC bypass campaigns [#23][#28].

## 7. Detection & Hunting

### 7.1 Retrospective hunt window

Hunt from **2026-08-15** to the present (**2026-09-27** for financial peripheral API BOLA logs [#30], **2026-10-01** for ConnectWise M365 logs [#21], and **2026-10-21** for `PHP2Shell` LFI-to-RCE attempts [#29]). TAG-217 (`38.244.50[.]120`) was active by 2026-08-17 [#3][#6][#21], live intrusions began in late August [#1][#21], and multi-actor campaigns peaked from September through November 2026 [#4][#5][#12][#21][#23][#24][#29].

### 7.2 Detection rules

**Host, Database, Network, and Identity Hunting Matrix**

| Surface | High-Signal Artifact or Behavior | Source |
|---|---|---|
| Host & K8s | `C:\Windows\Temp\artx*`, `C:\ProgramData\artx5v\`; `i12345_b2.ps1`; `artex-probe-*`, `ARTX123`, `MARKER123`, `ARTEX_PROBE_0001`, `ARTX_PERSIST_OK`; K8s `nsenter` escapes | [#1][#2][#4][#24] |
| Host (ARTEX Console) | `/app/artex` spawning `sh -c`; `tomicdd/artex`, `congdonglinux/artex`; builds `3aC1db3gGU08O4UHbAt4J`, `sco-fix2`; `/api/health`, `/api/auth/status`; `/.claude/CLAUDE.md` | [#8][#12][#26][#27] |
| Database, Web & Git | MySQL `general_log_file`, `INTO OUTFILE` (`/tmp/x.php5`), `LOAD DATA LOCAL INFILE`; webshells `cl1217.jsp`, `zzartx0000.php`, `artx_s5.php` (`X-ARTX-KEY`, `ARTX_AGENT`, `x9f3c2b7e`); PHP `session.upload_progress` LFI races; Git `artx@example.*` | [#1][#24][#29] |
| Network, API & AI Gateways | 1–14 req/s bursts (25–31 s pauses) or >9,000 req/min scrapes; `.js.map`/`/openapi.json`; UAs `artex-enrich/`, `artex-selfupdate`, `spa-api-recon`; `isCliRequest` bypass; `CVE-2025-3248`; Snort 3 `7:76`–`7:78` | [#10][#22][#23][#29][#30] |
| Network Egress / Headers | Egress to `webhook.site`, `dnslog.cn`, `oast.me`, `xcai.pro`, `lanmao666.com`, `artex.lol`; `WWW-Authenticate: Basic realm="ARTEX"`; favicon `8b567c0244f2dbee...` | [#1][#8][#10][#14][#24] |
| Identity, Cloud & Finance | Canary users (`zz_no_such_user_9f3a`, `ArtexProbe`) before `admin`; `alg:none` JWTs; Cognito `SignUp` + `custom:isAdmin`; Workers `artex-*`, `artex-pgrecon-*`; 1-rupee settlement API tests; BOLA ID cycling | [#1][#11][#25][#28][#30] |

```yaml
title: ARTEX Agentic Framework Host Artifacts and Verification Markers
id: 9b4e1d7c-3a62-4f89-8c15-6d2e4f8a1b30
status: experimental
description: Detects host-level temporary directories, probe files, and command-line execution markers generated by ARTEX worker agents, or pre-auth RCE shell spawning in trojanized ARTEX containers.
references:
  - https://ti-mindmap-hub.com/report/f820dd7e-d01b-4127-8115-9f4f56fde795
  - https://ti-mindmap-hub.com/report/f4a52e8f-2e00-4c15-8d7c-f162dca645c6
  - https://ti-mindmap-hub.com/report/e3ec0068-1306-44be-9a22-6442c85aca4d
  - https://ti-mindmap-hub.com/report/594db308-8c6f-4c23-96f9-ace717adf856
logsource:
  category: process_creation
  product: windows
detection:
  selection_cli:
    CommandLine|contains:
      - '\Windows\Temp\artx'
      - '\ProgramData\artx5v'
      - 'artex-probe-'
      - 'ARTX123'
      - 'MARKER123'
      - 'ARTEX_WRITE_PROBE'
      - 'ARTEX_PROBE_0001'
      - 'ARTX_PERSIST_OK'
      - 'ArtexProbe'
      - 'art18-'
  selection_sideload:
    Image|endswith: '\svchost.exe'
    CommandLine|contains: 'graphics-hook'
  condition: selection_cli or selection_sideload
falsepositives:
  - Authorized red-team engagements using ARTEX (verify against registered testing hosts)
level: high
tags:
  - attack.execution
  - attack.t1059
  - attack.defense_evasion
  - attack.t1574.001
```

```yaml
title: Trojanized ARTEX Docker Container Pre-Auth Root Shell Execution
id: 4d8a2c19-7e3b-4c10-9f54-1a8b3e6d9c02
status: experimental
description: Detects the /app/artex binary spawning a Unix shell via sh -c, triggered by the hidden captcha backdoor in tomicdd/artex and congdonglinux/artex images.
references:
  - https://ti-mindmap-hub.com/report/a35ce6e1-20d5-42bf-a6a3-10ed055d0c4b
logsource:
  category: process_creation
  product: linux
detection:
  selection:
    ParentImage|endswith: '/app/artex'
    Image|endswith: '/sh'
    CommandLine|contains: ' -c '
  condition: selection
falsepositives:
  - Unlikely in standard container operation where worker tools are invoked directly or in separate sandboxes
level: critical
tags:
  - attack.initial_access
  - attack.t1195.002
  - attack.execution
  - attack.t1059.004
```

Microsoft Sentinel / Defender XDR (KQL), detecting ARTEX API/Web user agents (`artex-enrich/`, `artex-selfupdate`, `spa-api-recon`), nonexistent calibration probes, webshell names, and OpenAPI/source-map harvesting:

```kql
let artexUAs = dynamic(["artex-readonly/1.0","artex-pentest/1.0","artex-audit/1.0",
  "artex-spawn/1","artex-verify/1.0","ARTEX-worker/1.0","artex-i21861-canary",
  "artex-enrich/","artex-selfupdate","spa-api-recon","Mozilla/5.0 ARTeX",
  "ReconProbe/1.0","norma/0.4","security-testing; authorized","recon-audit"]);
let probePaths = dynamic(["/zzz-nonexistent-xyz123","/zzzrandom12345","nonexistent-i3185",
  "zz-no-such-key-1a2b3c.html","zzz_nonexistent_abc.txt","Notexist-xyz","zzartx0000.php","artx_s5.php"]);
let mapPaths = dynamic([".js.map","/openapi.json","/swagger.json","/redoc","/api/auth/login","/api/v1/validate/code"]);
W3CIISLog
| where TimeGenerated > datetime(2026-08-15)
| where csUserAgent has_any (artexUAs)
    or csUriStem has_any (probePaths)
    or csUriStem has_any (mapPaths)
| summarize Requests=count(),
    MapFetches=countif(csUriStem has_any (mapPaths)),
    CanaryProbes=countif(csUriStem has_any (probePaths)),
    DistinctPaths=dcount(csUriStem),
    UAs=make_set(csUserAgent, 10)
    by cIP, bin(TimeGenerated, 15m)
| where CanaryProbes > 0 or csUserAgent has_any (artexUAs) or (MapFetches > 0 and DistinctPaths > 15)
```

Microsoft Sentinel (KQL), detecting ARTEX identity baselining (`zz*` / `nonexistent` / `ArtexProbe` canary usernames followed by `admin` or OAuth redirect errors):

```kql
SigninLogs
| where TimeGenerated > datetime(2026-08-15)
| where UserPrincipalName has_any ("nonexistent","not-a-user","ArtexProbe","artex-probe","test@test.com","deadbeef")
    or UserPrincipalName startswith "zz_" or UserPrincipalName startswith "zzq."
    or ResultDescription has "illegal_redirect_uri_enhanced"
| summarize Attempts=count(), Users=make_set(UserPrincipalName, 20), UAs=make_set(UserAgent, 10)
    by IPAddress, AppDisplayName, bin(TimeGenerated, 30m)
```

For ConnectWise/SkyKick service-principal KQL queries and app IDs, use Section 7.2 of the [Storm-0940 ConnectWise Compromise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise).

### 7.3 Detection limitations

- **Mutable LLM strings and massive proxy rotation:** User agents (`artex-*`, `spa-api-recon`), filenames (`artx*`), and canary paths can be overridden by prompts, and agents bypassed WAF/rate-limit blocks in ~3 minutes by spoofing IP headers, impersonating payment-provider User-Agents, and rotating 17,000–272,000 residential proxy IPs [#1][#10][#24][#28][#30].
- **Legitimate cloud and AI endpoints:** Outbound traffic to `api.deepseek.com`, `api.anthropic.com`, `open.bigmodel.cn`, `api.x.ai`, or `webhook.site` can originate from developer workstations; alert only from production servers or when correlated with scanning [#1][#7][#21].
- **Dual-use red-team noise and ephemeral servers:** Over 1,800–2,900 exposed consoles include authorized pentesters, only 1 in 6 servers persists for 30 days (~90 new/day), and CDN edges must not be blocked as attacker origins [#3][#14][#27][#31].
- **Passive Docker backdoor:** The `tomicdd/artex` implant never beacons out; without inspecting `POST /api/auth/login` for `captcha` or child `sh -c` processes, exploitation blends into login traffic [#12].

## 8. Indicators of Compromise

> Network indicators are defanged. All values come from cited sources; machine-readable STIX 2.1 bundles are in TI Mindmap HUB. ConnectWise indicators are in the [Storm-0940 ConnectWise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise).

**VAPOR PANDA & BLOODALCHEMY espionage campaign**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| Domain | `nginxmysql[.]com`, `sqlserver-sqlite[.]com`, `www[.]ddduuuppp[.]com` | BLOODALCHEMY C2 domains | High | [#4] |
| IPv4 | `45.153.126[.]223`, `89.46.234[.]50`, `192.121.47[.]20` | BLOODALCHEMY C2 IP resolutions | High | [#4] |
| SHA-256 | `49fe70419fd19b81ca8d730a6ef7c1ec71b681d60b390761070d42686c7d2068` | GameHook renamed `svchost.exe` | High | [#4] |
| SHA-256 | `3fb5a9fb3e2cb1d6208966bd4e55d10282d19c7250d827efa560463d60a12ee4` | `graphics-hook-filter64.dll` loader | High | [#4] |
| SHA-256 | `364251838edfcf5ef1107fa692da3c5bd9a540482449f645992830134bf807ab` | `graphics-hook_config.bin` payload | High | [#4] |

**Storm-3358 financial sector campaign**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `199.19.95[.]66`, `199.19.95[.]67`, `199.19.95[.]68` | WISP RAT C2 nodes (Nov 2–6) | High | [#5][#21] |
| IPv4 | `91.92.240[.]238`, `85.11.168[.]45`, `178.16.54[.]129`, `31.77.229[.]35` | Storm-3358 ARTEX servers (check `178.15.54[.]129`) | High | [#5][#21] |
| IPv4 | `85.11.167[.]52` | Storm-3358 C2 server (Nov 4) | High | [#5][#21] |

**TAG-217 / South Korean & global multi-model financial campaign**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `38.244.50[.]120` | Primary ARTEX jump server (`:18899`) | High | [#3][#8][#21][#26] |
| URL | `hxxp://38.244.50[.]120:18899/.claude/CLAUDE.md` | Exposed Chinese pentesting prompt | High | [#26] |
| IPv4 | `23.248.226[.]250`, `23.248.226[.]251`, `23.248.226[.]252`, `23.248.226[.]253`, `23.248.226[.]254` | Work servers (`artex-local:perf2-20261003`) | High | [#8] |
| IPv4 | `154.201.79[.]246`, `205.214.59[.]31`, `161.8.161[.]140` | Proxy pool API (`:443`) and SOCKS (`:11005`) | High | [#3][#8][#21][#26] |
| IPv4 | `101.53.80[.]20`, `124.155.252[.]63`, `23.248.249[.]90`, `23.158.220[.]98` | South Korean campaign proxy IPs | High | [#3][#21][#26] |
| IPv4 | `103.248.148[.]84`, `203.160.133[.]172`, `209.209.85[.]38` | South Korean campaign proxy IPs | High | [#3][#21][#26] |
| Domain | `xcai[.]pro` | LLM reseller (`hxxps://xcai[.]pro/v1`) | High | [#3][#8][#21][#26] |

**Amazon MadPot AI-credential theft & deepfake cryptocurrency KYC campaigns**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `104.28.225[.]223`, `31.22.91[.]156`, `150.136.38[.]110`, `128.242.115[.]131`, `216.176.239[.]231` | Campaign 1: AI-gateway key theft (Oct 14–Nov 2) | High | [#23] |
| IPv4 | `212.107.28[.]51`, `103.142.140[.]158`, `125.103.213[.]41` | Campaign 2: Deepfake KYC bypass (Oct 14–19) | High | [#23] |
| IPv4 | `104.28.251[.]98`, `104.28.251[.]99`, `104.28.219[.]97` | Campaign 2: Cloudflare egress IPs (Oct 18) | Moderate | [#23] |

**Eye Security, Cisco Talos, Unit 42, Datadog, Wiz, and Spectrum ARTEX infrastructure & artifacts**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| Domain | `artex[.]lol`, `staging[.]artex[.]lol`, `artex[.]tokena2b[.]top`, `artex[.]ok7777[.]eu[.]cc`, `artex[.]noog2infra[.]site` | ARTEX C2/staging domains in financial attacks | High | [#24] |
| Domain | `artxdiag20261106artx[.]3vd1og[.]dnslog[.]cn` | DNSLog callback subdomain | Moderate | [#24] |
| IPv4 | `207.5.195[.]93`, `204.194.51[.]54` | Financial API/K8s VPS and AhnLab attack console | High | [#24][#27] |
| IPv4 | `92.255.57[.]95`, `38.38.174[.]152`, `62.171.139[.]26`, `155.2.192[.]70` | Talos sample ARTEX C2s (>2,500 tracked) | High | [#22] |
| IPv4 | `121.36.5[.]199`, `104.168.63[.]130`, `91.224.92[.]62`, `156.234.22[.]28` | Talos sample ARTEX C2 servers | High | [#22] |
| IPv4 | `31.40.205[.]155`, `173.254.220[.]78`, `103.100.158[.]103`, `152.233.51[.]12` | Unit 42 API/IdP and Sub2API (`:8080`) hosts | High | [#10] |
| Domain | `lanmao666[.]com`, `lanmao666[.]xyz` | LLM gateway linked to Unit 42 cluster | Moderate | [#10] |
| IPv4 | `103.54.154[.]40`, `154.64.252[.]77`, `169.128.55[.]214`, `154.36.136[.]197`, `154.36.136[.]23` | Datadog CloudWatch and Cognito abuse | High | [#11] |
| IPv4 | `102.216.154[.]102`, `82.158.88[.]233`, `88.229.22[.]232`, `103.54.154[.]32`, `45.145.228[.]25` | Additional Datadog AWS ARTEX IPs | Moderate | [#11] |
| Domain | `zeofast[.]cn`, `yecaoyun[.]com` | Domains in AWS CloudWatch/Cognito attacks | Moderate | [#11] |
| IPv4 | `104.194.150[.]21`, `167.88.172[.]97` | Storm-0940 probing of vendor IdPs | Moderate | [#16] |
| IPv4 | `23.106.46[.]239` | Hosts `artex.nhhh[.]de` and `llm-routing[.]com` | Moderate | [#20] |
| File | `cl1217.jsp`, `f1219a.jsp`, `z1219.jsp`, `zzartx0000.php`, `artx_s5.php`, `/tmp/x.php5` | Incremental JSP and PHP webshells | High | [#1][#24] |
| Email | `artx@example[.]local`, `artx@example[.]com` | Git author emails in malicious commits | High | [#24] |

**Trojanized ARTEX Docker supply-chain backdoor (`tomicdd/artex` & `congdonglinux/artex`)**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| SHA-256 | `d5070f52262effe216b840711343bff8f2787f39208d887d8dfd9c673f8d1573` | Backdoored `/app/artex` ELF (`server.verifyCaptcha`) | High | [#12] |
| SHA-256 | `ce85d8369ccc1a85423f1f75d2f3afaa2fab759e580da37a6891af2f7392745e` | Malicious Docker multi-arch index digest | High | [#12] |
| SHA-256 | `cb85a7206290dc1813e3203e044741054b26c7a7c557c7d9d6d91af20aeb232b` | Malicious Docker amd64 manifest digest | High | [#12] |
| SHA-256 | `009e2bdd6548886a363ee06d17331c7209741273d886f1bb818bceeb416f1654` | Malicious Docker layer with `/app/artex` | High | [#12] |

**ARTEX console hunting pivots (exposure leads, context needed before blocking)**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| SHA-256 | `8b567c0244f2dbee787165aea9c4ddabaaafb0fdb3b29899ac898c60a589856b` | Reference ARTEX favicon SHA-256 | High | [#14][#15] |
| IPv4 | `38.11.221[.]82`, `89.34.227[.]96` | Cybrani pivot and ToShell/ARTEX host | Moderate | [#14][#15] |

## 9. MITRE ATT&CK

| Tactic | Technique | Evidence | Source |
|---|---|---|---|
| Resource Development | T1588.007 Obtain Capabilities: AI | Multi-agent orchestration with DeepSeek, GLM, Grok, Kimi, Claude, OpenAI | [#1][#4][#21][#23] |
| Reconnaissance | T1595 Active Scanning | ScopeSentry, Nmap, Masscan, Nuclei, CT logs, GitHub/npm/PyPI, `.js.map` | [#3][#10][#23][#31] |
| Initial Access | T1190 Exploit Public-Facing Application | `CVE-2026-109618`/`109619` (`PHP2Shell`), `CVE-2025-3248`, `CVE-2026-28797`, BOLA, SQLi, SSRF | [#4][#23][#29][#30] |
| Initial Access | T1078.004 Valid Accounts: Cloud Accounts | Stolen IAM/CI/CD keys, default LiteLLM keys, OAuth credentials | [#1][#11][#23][#25] |
| Initial Access | T1195.002 Supply Chain Compromise | Trojanized `tomicdd/artex:latest` Docker image via copycat repo | [#12] |
| Execution | T1059 Command and Scripting Interpreter | Worker execution of PowerShell (`i12345_b2.ps1`), bash (`sh -c`), Python, SQL | [#1][#2][#12][#21] |
| Execution | T1610 Deploy Container / T1648 Serverless | Git commits deploying K8s pods (`nsenter` `T1611`) and `artex-*` Workers | [#24][#25] |
| Persistence | T1505.003 Web Shell | JSP/PHP/ASPX shells (`cl1217.jsp`, `zzartx0000.php`) via MySQL log, `INTO OUTFILE`, `PHP2Shell` | [#1][#21][#24][#29] |
| Persistence | T1136.003 Create Account: Cloud Account | Self-registration in Okta, Cognito, and QA/audit backdoor admin accounts | [#10][#11][#22][#24] |
| Privilege Escalation | T1098 Account Manipulation | Entra ID role/secret additions, RBCD (`T1134.001`), `is_admin=true` / `custom:isAdmin` | [#1][#4][#11][#21] |
| Defense Evasion | T1518.001 Security Software Discovery | VAPOR PANDA prompting ARTEX to locate hosts without CrowdStrike Falcon | [#4][#21][#22] |
| Defense Evasion | T1574.001 DLL Search Order Hijacking | GameHook renamed `svchost.exe` sideloading `graphics-hook-filter64.dll` | [#4][#21] |
| Defense Evasion | T1656 Impersonation / T1036 Masquerading | Deepfake video and EXIF-forged IDs for KYC; IP/UA spoofing | [#23][#24] |
| Credential Access | T1110.003 Password Spraying | 1-second sprays against engineers; invalid-user baselining | [#4][#10][#16][#22] |
| Credential Access | T1552.005 Cloud Instance Metadata API | XXE/SSRF to IMDS; Azure Key Vault (`T1555.006`), `PKCS#12` and Kudu secrets | [#1][#4][#22][#23][#28] |
| Discovery | T1526 Cloud Service Discovery | AWS `DryRun` bursts, 330–400 ms Azure blob checks, Cognito enumeration | [#1][#11][#21][#23] |
| Collection | T1005 Local Data / T1119 Automated Collection | >9,000 req/min scrapes, 400 DB dumps/hr, BOLA ID cycling (68k Korean PII) | [#7][#24][#25][#30] |
| Command and Control | T1102 Web Service / T1090.002 Proxy | 491 `webhook.site` URLs, `dnslog.cn`, 17k–272k proxies, `Neo-reGeorg`, Chisel | [#1][#21][#24][#28] |
| Impact | T1496.004 Cloud Service Hijacking | Loading stolen AI keys into ARTEX's gateway; 1-rupee settlement API fraud | [#20][#23][#28] |

Zscaler also maps ARTEX to MITRE ATLAS `AML.T0040`, `AML.T0043`, `AML.T0048`, `AML.T0051`, `AML.T0052`, and `AML.T0054` [#8].

## 10. Sources

| # | Title | Source | Published | TI Mindmap HUB |
|---|---|---|---|---|
| 1 | ARTEX and Friends: Enter Agentic Offensive Frameworks | cloud.google.com (primary) | 2026-11-01 | [Open](https://ti-mindmap-hub.com/report/f4a52e8f-2e00-4c15-8d7c-f162dca645c6) |
| 2 | ARTEX: Attackers apply agentic AI | sophos.com (primary) | 2026-11-10 | [Open](https://ti-mindmap-hub.com/report/f820dd7e-d01b-4127-8115-9f4f56fde795) |
| 3 | ARTEX: Agentic Asbestos | censys.com (primary) | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/74ee39ce-8a70-4978-b6fd-70173176fbcb) |
| 4 | VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign | crowdstrike.com (primary) | 2026-11-03 | [Open](https://ti-mindmap-hub.com/report/e3ec0068-1306-44be-9a22-6442c85aca4d) |
| 5 | ARTEX abuse expands as cybercriminals target financial sector | microsoft.com (primary) | 2026-11-06 | [Open](https://ti-mindmap-hub.com/report/2c53d8c7-d9e7-484e-94d0-0b84970e0c0c) |
| 6 | TAG-217 Targets South Korean Financial Services with ARTEX | recordedfuture.com (primary) | 2026-10-16 | [Open](https://ti-mindmap-hub.com/report/58b51a75-88a5-48f4-b435-b302eb5a4b14) |
| 7 | Threat Actor Abuses Agentic AI Pentesting Framework to Target South Korean Financial Institutions | zscaler.com (primary) | 2026-10-19 | [Open](https://ti-mindmap-hub.com/report/9e26b04a-52d1-4ad5-8ec9-bcb2128ba51f) |
| 8 | Inside a Global AI-Assisted Hacking Campaign | zscaler.com (primary) | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/1d8e6d83-935d-4938-87cc-db67ad318f34) |
| 9 | ARTEX and AI-Powered Red Teaming Tools: What Defenders Need to Know | unit42.paloaltonetworks.com (primary) | 2026-11-12 | [Open](https://ti-mindmap-hub.com/report/066ed659-f823-4f50-a18f-fba3be93f0d0) |
| 10 | ARTEX Agentic AI Framework Used to Abuse Exposed APIs and Probe Identity Providers | unit42.paloaltonetworks.com (primary) | 2026-10-30 | [Open](https://ti-mindmap-hub.com/report/c5d03bb1-0346-45dc-8876-034b286da219) |
| 11 | On the hunt for ARTEX: understanding agentic attacks in AWS environments | securitylabs.datadoghq.com (primary) | 2026-11-09 | [Open](https://ti-mindmap-hub.com/report/14bd1836-c65a-4c54-9abd-f6577c23d729) |
| 12 | ARTEX Backdoor: 7,946 Pulls of a Trojanized Docker Image Handing Out Root Shells | badbyte.io (primary) | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/a35ce6e1-20d5-42bf-a6a3-10ed055d0c4b) |
| 13 | Beyond ARTEX: 45 Agentic Attack Frameworks, What They Hunt For, and How to Find Them | blog.gitguardian.com (primary) | 2026-11-11 | [Open](https://ti-mindmap-hub.com/report/f6c2180f-331a-4fc1-af44-31edc2ac0a0c) |
| 14 | ARTEX Infrastructure Hunting | intel.cybrani.io (primary) | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/ea4526e3-424e-4708-9362-c003a4fd7d03) |
| 15 | ARTEX infrastructure hunting: follow-up | intel.cybrani.io (primary) | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/fd418292-b09c-4cf3-9431-19d63b161774) |
| 16 | ARTEX in the Wild: Storm-0940 Expands Targeting of IT and Software Vendors | wiz.io (primary) | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/48a0a433-52bb-401e-9e72-bdf5cc264534) |
| 17 | Context: AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise | microsoft.com (primary) | 2026-10-21 | [Open](https://ti-mindmap-hub.com/report/7f3a36c2-537d-425e-8388-299e0a88d53c) |
| 18 | Context: Confirmed that many of the sources of the successive unauthorized access attacks are AI | gmo-cybersecurity.com (primary) | 2026-10-19 | [Open](https://ti-mindmap-hub.com/report/d0059ddb-9e0c-4414-bf22-f1f3cd132da6) |
| 19 | Context: Not Only ARTEX: The Different Levels AI is Used in Attacks Targeting Japan | trendaisecurity.com (primary) | 2026-11-09 | [Open](https://ti-mindmap-hub.com/report/f1f3a991-6711-4177-b397-ce9ce6147766) |
| 20 | Context: “Black October” for AI Developer Platforms | wiz.io (primary) | 2026-10-31 | [Open](https://ti-mindmap-hub.com/report/6e201bac-4ceb-4fb0-87b5-77949bdfd447) |
| 21 | Threat Overview of ARTEX Autonomous Penetration Testing Framework | ic3.gov (primary) | 2026-11-13 | [Open](https://ti-mindmap-hub.com/report/faac62ea-f355-4322-90d3-25e7da28557b) |
| 22 | ARTEX and beyond: AI-enabled penetration testing platforms | blog.talosintelligence.com (primary) | 2026-11-14 | [Open](https://ti-mindmap-hub.com/report/f62c6e7f-2f74-44cc-b20f-a886235138b4) |
| 23 | Amazon Threat Intelligence observes threat actors running cybercrime campaigns with ARTEX AI agents | aws.amazon.com (primary) | 2026-11-15 | [Open](https://ti-mindmap-hub.com/report/bbfa06fc-c14e-4bb6-8c1d-7aaded0e8085) |
| 24 | Machine speed: how we defended against an AI-driven attack | labs.eye.security (primary) | 2026-11-15 | [Open](https://ti-mindmap-hub.com/report/594db308-8c6f-4c23-96f9-ace717adf856) |
| 25 | Adapting to AI penetration testing orchestrators: The Modern Security Model | blog.cloudflare.com (primary) | 2026-11-15 | [Open](https://ti-mindmap-hub.com/report/8505ae2a-1baf-4bb1-b6fc-972e3fbf58b1) |
| 26 | Unknown Threat Actor Uses AI-Driven ARTEX to Target South Korean Finance | crowdstrike.com (primary) | 2026-10-07 | [Open](https://ti-mindmap-hub.com/report/a208faa6-ab11-46ab-86a6-520e5d879540) |
| 27 | Swarm Chasing: Hunting ARTEX and Other Agentic Offensive Frameworks in the Wild | spectrum.security (primary) | 2026-11-18 | [Open](https://ti-mindmap-hub.com/report/ecf1efbc-9cdb-4cbb-a00c-724c476d2196) |
| 28 | ARTEX and Its Malicious Operators: A Highly Diverse Threat Actor Landscape | intrinsec.com (primary) | 2026-11-19 | [Open](https://ti-mindmap-hub.com/report/fb25964b-9658-4313-a047-4a8e2fe1663f) |
| 29 | ARTEX Now Ships a PHP2Shell Exploit Skill | threatlabs.netskope.com (primary) | 2026-11-21 | [Open](https://ti-mindmap-hub.com/report/3daf5de7-65c5-4c29-89fa-4dec0cad8c3e) |
| 30 | ARTEX Attacks on South Korean Banks: What You Need to Know and How to Stay Protected | miggo.io (primary) | 2026-11-21 | [Open](https://ti-mindmap-hub.com/report/bf0aa162-7a23-4656-8638-24db77b21221) |
| 31 | Context: AI Joins the Industrial Attack Workflow | recordedfuture.com (primary) | 2026-11-20 | [Open](https://ti-mindmap-hub.com/report/df858f93-ed57-426b-9e3e-905f5ca3deca) |

## 11. Pivot in TI Mindmap HUB

- **Read the companion supply-chain analysis:** [Storm-0940 Abuses ConnectWise App Credentials to Reach Microsoft 365 Tenants with ARTEX](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise)
- **Read the sources with their mindmaps:** every row of the Sources table opens the platform report, with its summary, mindmap and extracted entities.
- **Search these indicators across all reports:** [IoC Search](https://ti-mindmap-hub.com/ioc-search) · [CVE Search](https://ti-mindmap-hub.com/cve-search)
- **Load them into your TIP or SIEM:** [STIX 2.1 bundles](https://ti-mindmap-hub.com/stix-bundles)
- **Ask your AI assistant about this campaign:** [MCP integration](https://ti-mindmap-hub.com/mcp-integration)

---

## Methodology & Changelog

- **Method:** cross-source synthesis of 31 primary reports (2026-01-01 to 2026-11-21) via the TI Mindmap HUB MCP server. Duplicates, secondary overviews, and ConnectWise reports removed: 19 (1 duplicate BadByte ingestion, 1 Spanish rewrite, 11 secondary summaries from PolySwarm, Dark Reading, TechRadar, Security Affairs, GitGuardian, Sysdig, SOCRadar, ReliaQuest, 1Password, Picus, and GTIG Q3, plus 6 ConnectWise reports in `storm-0940-artex-connectwise-cloud-compromise`).
- **2026-11-21:** added six primary sources ([#26]–[#31]): CrowdStrike (`/.claude/CLAUDE.md`, `@YY520CN`), Spectrum (2,335 consoles, 47 variants, `sco-fix2`, `204.194.51[.]54`, `Red Blade`, `RedTeam Platform`, `Whale`), Intrinsec (`Crafty Falcon`, 272k proxies), Netskope (`BaaRai/ARTEX` `PHP2Shell`, `CVE-2026-109618`/`109619`), Miggo (Korean bank BOLA), and Recorded Future (2,978 servers).
- **2026-11-16:** added five primary sources ([#21]–[#25]): FBI `FLASH-20261113-001`, Talos (>2,500 C2s), Amazon MadPot (`CVE-2025-3248`, `CVE-2026-28797`, KYC), Eye Security (`artex[.]lol`), and Cloudflare.
- **2026-11-13:** first publication.

*This report is derived from public sources for defensive purposes, as is, without warranty.*
