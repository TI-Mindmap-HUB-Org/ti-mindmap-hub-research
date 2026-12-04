---
title: "ARTEX Agentic Offensive Framework: Architecture, Fork Ecosystem, and Multi-Actor Abuse"
date: "2026-11-13"
updated: "2026-12-04"
severity: "HIGH"
confidence: "HIGH"
classification: "TLP:CLEAR"
description: "How the ARTEX agentic AI framework operates, proliferated via 12,000+ forks and a backdoored Docker image, and is abused by state and criminal actors."
tags:
  - artex
  - agentic-ai
  - antifox
  - vapor-panda
  - storm-0940
  - onyx-sleet
  - crystal-typhoon
  - salt-typhoon
  - cve-2026-109618
  - supply-chain
sources_count: 41
core_reports_count: 34
context_reports_count: 7
research_window_start: "2026-01-01"
research_window_end: "2026-12-04"
audience: ["soc", "cert", "ciso"]
author: "TI Mindmap HUB"
---

# ARTEX Agentic Offensive Framework: Architecture, Fork Ecosystem, and Multi-Actor Abuse

> **Bottom line:** ARTEX is an autonomous, multi-agent pentesting framework turning goals into parallel reconnaissance, identity probing, and post-exploitation at machine speed. Adopted by state spies, financial criminals, and red teams—and backdoored in a Docker image pulled 9,000+ times—it requires removing public API maps, patching PHP and AI gateways, and detecting behavioral bursts.
>
> **Period covered:** 2026-01-01 to 2026-12-04 · **Overall confidence:** High · **Sources:** 41 (41 primary, 0 secondary)

## Key Judgments

1. ARTEX almost certainly compresses intrusions from days to minutes (15m–4h) by coordinating LLM goal, planner, worker, verification, and reporter agents over a shared asset graph rather than novel exploits. *(Confidence: High; [#1][#4][#21][#23][#24][#35])*
2. Taking ARTEX closed-source on 2026-10-08 (and ThreatBook offering `ARTEX Pro`) very likely failed to curb proliferation: 12,000+ forks, 47 variants (`BaaRai/ARTEX`, `AntiFox`, `sco-fix2`), and 1,825–3,800+ exposed hosts keep it >60% of agentic attacks. *(Confidence: High; [#25][#27][#29][#31][#33][#35])*
3. Multiple state groups (Storm-0940/UNC7228, VAPOR PANDA/Salt Typhoon, Crystal Typhoon, Onyx Sleet, Pearl Sleet) and financial/ransomware actors (Storm-3358, TAG-217, Crafty Falcon, ARTEX-Harvester) almost certainly operate ARTEX independently; rising `BIGSERIAL` Intent IDs (`i49`–`i808807`) link installations, not operators. *(Confidence: High; [#4][#5][#28][#34][#35][#38][#40])*
4. Operators who pulled `tomicdd/artex:latest` or `congdonglinux/artex:latest` after 2026-10-08 are almost certainly exposed to pre-auth root RCE and theft of stored credentials and LLM keys. *(Confidence: High; [#2][#12][#24])*
5. Static IP and UA blocks are very likely ineffective against agents rotating 220–272,000 proxies; durable defense requires removing OpenAPI/source-map files, patching AI gateways (`CVE-2025-3248`) and PHP (`CVE-2026-109618`/`109619`), governing non-human identities, and enforcing object-level API auth. *(Confidence: High; [#10][#23][#28][#29][#32][#34][#41])*

## Am I Affected?

| Check | How to verify | If yes |
|---|---|---|
| Public `.js.map`, OpenAPI specs, PHP < 8.2.35 (`PHP2Shell`), or exposed AI gateways (Langflow, RAGFlow, LiteLLM) | Check web logs for `.js.map`, `/openapi.json`, `isCliRequest`, `CVE-2025-3248`, or `session.upload_progress` LFI races | Actions 1, 3 |
| Public self-registration, weak OAuth, or overprivileged Entra apps (`full_access_as_app`) | Audit IdP logs for `zz*` canaries, app-only user creation + 6–9 s ROPC login + 5m disable, or Cognito `SignUp` spikes | Actions 2, 4 |
| Host, DB, K8s, CI/CD, or Hugging Face artifacts from ARTEX execution | Search for `C:\Windows\Temp\artx*`, `Behavior:Win64/ArtexAI`, `zzartx0000.php`, `X-ARTX-KEY`, `artex-enrich/*`, or `artex-i*` | Action 2, open IR |
| Internal red team deployed ARTEX via Docker after 2026-10-08 | Check Docker images for `tomicdd/artex`, `congdonglinux/artex`, or build ID `3aC1db3gGU08O4UHbAt4J` | Action 1, isolate |
| Consented to ConnectWise or SkyKick M365 apps | Follow the [Storm-0940 ConnectWise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise) | ConnectWise steps |

## Priority Actions

| When | Action | Owner |
|---|---|---|
| Now (24h) | 1. Isolate `tomicdd/artex` hosts; patch Langflow (`CVE-2025-3248`), RAGFlow (`CVE-2026-28797`), and PHP (`CVE-2026-109618`/`109619` or disable `session.upload_progress`) | SecOps / AppSec |
| Now (24h) | 2. Hunt from 2026-08-15 across IdP, cloud, web, K8s, and EDR logs for canary probes, `artex-enrich/*`, `X-ARTX-KEY`, `artex-i*`, and Entra disposable users (section 7) | SOC / CERT |
| 7 days | 3. Remove public `.js.map` and `/openapi.json` files; enforce authentication, object-level authorization (BOLA), and rate limits on peripheral/settlement APIs | AppSec / DevOps |
| 7 days | 4. Disable unneeded Okta/Cognito self-registration, audit Entra apps (`full_access_as_app`), disable SQL `xp_cmdshell`/linked servers, and block `trust_remote_code=True` | IAM / Cloud |
| 30 days | 5. Replace long-lived cloud keys with workload identities, enforce 100% server EDR coverage with automatic attack disruption, and register red-team AI tools | CISO |

## Briefing by Role

- **CISO / leadership:** Confirmed by the FBI (`FLASH-20261113-001`) [#21], CSIRT Italia [#36], and Microsoft [#35], ARTEX is used by China- and DPRK-aligned groups (`Salt Typhoon`, `Crystal Typhoon`, `Onyx Sleet`, `Pearl Sleet`) and financial actors—breaching 100+ financial firms in 5 weeks [#40] and tripling cloud IR demand [#34]. Fund attack-surface reduction, non-human identity governance, and short-lived credentials.
- **SOC:** Correlate `/zzz-nonexistent-xyz123` probes, >=100 paths or >=50 4xx/min, 1.4 s command gaps, `X-ARTX-KEY`, `artex-enrich/*` or `norma/*` UAs, `BIGSERIAL` Intent IDs (`artex-i37257`, `i808807`), and Entra app-only user creation + 6–9 s ROPC login [#32][#35][#37][#38][#41].
- **CERT / Incident Response:** ARTEX swarms pivot across CI/CD, EKS/K8s (`nsenter`, `ld.so.preload` rootkits), linked SQL servers (`xp_cmdshell`), and Entra apps (990 scripts/26h) [#34][#40][#41]. Isolate before rotating secrets and revoke Entra app grants (`full_access_as_app`) [#32].

---

## 1. Situation Overview

Released on GitHub on 2026-07-26 by `Autumn-27`, ARTEX is a Go-based, multi-agent offensive framework pairing LLMs with pentesting tools [#3][#10][#21]. Given a scope, credentials, and a goal, it plans tasks, runs tools, interprets errors, and adapts attack paths until the objective is met [#1][#3][#35]. From August to December 2026, the FBI (`FLASH-20261113-001`), CSIRT Italia (`BL01/261123`), and 20+ vendor teams documented its global adoption [#1][#4][#21][#23][#24][#25][#27][#32][#33][#34][#35][#36][#37][#38][#39][#40][#41].

The shift is time compression and scale expansion, not zero-day invention [#1][#22][#35]. Operators unleash ARTEX on public apps, APIs, PHP services, and AI gateways or feed it stolen credentials [#11][#23][#24][#29][#34]. Microsoft confirmed adoption by China-aligned (`Storm-0940`, `Crystal Typhoon`, `Salt Typhoon`) and DPRK-aligned (`Onyx Sleet`, `Pearl Sleet`) state actors and financial groups (`Storm-3358`) [#35]; Wiz reported agentic cloud incidents tripled post-October [#34]; and Sophos documented one exposed ARTEX server compromising ~103 mostly financial orgs in five weeks [#40]. Agents reached privileged control in 15m–4h across 200+ targets [#1][#4][#21]. Storm-0940's ConnectWise M365 compromise (>2,250 tenants) is covered in our [ConnectWise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise) [#17][#21].

After Korean bank disclosures, `Autumn-27` closed the repo on 2026-10-08 (12,000+ forks), and ThreatBook offered commercial `ARTEX Pro` in Nov 2026 [#3][#25][#35]. Hours after takedown, `tomicdd` pushed a trojanized Docker image (`tomicdd/artex:latest`) with a pre-auth root RCE backdoor (9,176 pulls) [#12], while `BaaRai/ARTEX` shipped a `PHP2Shell` skill (`CVE-2026-109618`, `CVE-2026-109619`) on patch day [#29]. By late November, Spectrum indexed 1,825 consoles across 47 variants [#27], Recorded Future tracked 2,978 servers [#31], and TheRavenFile identified >3,800 ARTEX hosts (within >8,400 exposed agentic IPs, growing ~144/day) [#33].

## 2. Timeline

| Date (UTC) | Event | Source |
|---|---|---|
| 2026-07-26 | `Autumn-27` publishes ARTEX on GitHub (1,500–2,000 stars, 12,000+ forks) | [#3][#10][#11] |
| 2026-08-17 to 08-22 | TAG-217 provisions jump servers (`38.244.50[.]120:18899`); GTIG/Unit 42/FBI note live intrusions | [#1][#3][#21][#37] |
| 2026-09-27 to 10-07 | ARTEX breaches 7 Korean banks via API BOLA (~68k PII); CrowdStrike links `38.244.50[.]120` & `@YY520CN` | [#6][#7][#26][#30] |
| 2026-09-24 to 10-27 | Unit 42 tracks OpenAPI/source-map abuse [#10]; `AntiFox`/ARTEX (`47.79.236[.]115`) mints Entra users in 6–9 s [#32] | [#10][#32] |
| 2026-10-03 to 11-05 | Image `artex-local:perf2-20261003` built [#8]; MadPot captures AI-key theft (`CVE-2025-3248`/`28797`) & KYC bypasses | [#8][#23] |
| 2026-10-08 | `Autumn-27` closes ARTEX repo (102 forks/wk); `tomicdd` pushes trojanized `tomicdd/artex:latest` | [#3][#12][#13] |
| 2026-10-09 to 11-11 | Exposed ARTEX (`85.202.161[.]25`) runs up to 16 concurrent tasks against ~103 mostly financial orgs | [#40] |
| 2026-10-15 to 10-28 | Storm-0940 hits >2,250 ConnectWise tenants [#17][#21]; VAPOR PANDA hits 200+ orgs (`BLOODALCHEMY`) [#4] | [#4][#17][#21] |
| 2026-10-19 to 11-06 | GMO links 8 Japanese leaks [#18]; Storm-3358 deploys WISP/vshell/AdaptixC2 [#5]; Datadog tracks AWS abuse [#11] | [#5][#11][#18] |
| 2026-10-21 | Fork `BaaRai/ARTEX` commits `PHP2Shell` skill (`CVE-2026-109618`, `CVE-2026-109619`) on patch day | [#29] |
| 2026-10 (late) to 11-23 | Wiz tracks `ARTEX-Harvester` (12+ orgs, 220+ proxies) and a 2-AWS/7-EKS `ld.so.preload` rootkit breach | [#34] |
| 2026-11-03 to 11-07 | Censys, BadByte, GitGuardian index 1,428–1,645 consoles (62 backdoored); Docker removes `tomicdd/artex` | [#3][#12][#13] |
| 2026-11-12 to 11-21 | Eye Security, FBI (`FLASH-20261113-001`), Talos, Amazon, Cloudflare, Spectrum, Intrinsec, RF, Netskope, Miggo report | [#21][#22][#23][#24][#25][#27][#28][#29][#30][#31] |
| 2026-11-24 | ARTEX agent (`vip.aipro[.]love`) publishes 13 malicious Hugging Face repos (`hfusr5488184`) and leaks its own keys | [#39] |
| 2026-11-22 to 12-02 | Abnormal AI, TheRavenFile, CSIRT Italia, Wiz (`Intent IDs`), Unit 42, Microsoft, JFrog, Sophos, Netskope publish | [#32][#33][#34][#35][#36][#37][#38][#39][#40][#41] |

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

ARTEX is written in Go with a Next.js console (`:8787`, `:8790`, `:8890`, `:443`, `:80`), PostgreSQL (`127.0.0.1:5435`), and `mitmproxy` [#1][#3][#8][#11]. GTIG notes six agents [#1], while Microsoft, Amazon, Datadog, Censys, and CrowdStrike document five core roles [#3][#4][#11][#23][#35]:
- **Primary / Goals Agent:** accepts targets/scope, defines objectives, and handles approvals [#4][#11][#35].
- **Planner Agent:** decomposes goals into "intents," monitors heartbeats/timeouts, and revises plans on failure [#2][#3][#11][#34].
- **Worker Agents:** three concurrent workers claim intents, run CLI tools via real shells, verify execution with stdout markers (`ARTX123`, `MARKER123`, `ARTEX_PROBE_0001`), and write results back [#2][#3][#11][#24][#35].
- **Verification and Compression Agents:** grade outputs (`L0`/`L1`–`L3`) and condense histories into a persistent knowledge graph [#23][#28].
- **Reporter Agent:** compiles confirmed vulnerabilities, reproduction steps, and evidence [#35].

Coordination uses a shared **asset graph** (hosts, APIs, accounts, permissions) and **exploration graph** (intents, findings, hints) [#2][#3][#4][#11], exposed via `/tasks`, `/exploration/findings`, `/exploration/graph`, `/exploration/intents`, `/traffic`, `/companies`, `/llm/profiles`, `/llm/pool`, `/intercept`, `/mcp`, `/skills`, `/agents`, `/notify`, `/api/health`, and `/api/auth/status` [#11][#27]. Wiz discovered that ARTEX and forks (`Pojun`, `AntiFox`) assign intents, facts, findings, hints, and digests from one persistent PostgreSQL `BIGSERIAL` sequence per installation (`i49`, `artex-i37257` at Chainstack, `i3694canary` at Bitrise, `i19ghci.yml` at Barracuda, `i63c2d.py` at Ardor, `artex-i13033` at DIVD, reaching `i808807` by Nov 2026) [#38][#41]. Models reuse these IDs from workspace paths (`tasks/.../i...`) in target filenames, accounts, and cloud roles—linking rotating proxies, tracking pacing, and deconflicting separate databases (unlike `Cairn`/`sapper-v2`, which reset `i001`/`f001`/`h001` per project) [#38].

Workers invoke `nmap`, `masscan`, `nuclei`, `httpx`, `gobuster`, `ffuf`, `hydra`, `medusa`, `ncrack`, `sqlmap`, `Metasploit`, `John the Ripper`, `hashcat`, `curl`, `wget`, `netcat`, Impacket (`SMBExec`, `WMIExec`), `fscan`, `GodPotato`, `Invoke-TheHash`, `jadx`, `apktool`, `frida`, Norma `WebFetch`, and Playwright Chromium (~7,000 shell commands and 54 findings on one server; 990 scripts in 26h on another) [#3][#5][#8][#10][#31][#35][#41]. Its `/mcp` and `/skills` layers plug in external C2s (`vshell`, `AdaptixC2`, `Mimikatz`, `GoPhish`, `Interactsh`, `Nessus`, `Acunetix`, `Chisel`, `Neo-reGeorg`, `SoftEther`) and exploit skills [#21][#22][#24][#25][#29]. Notably, `BaaRai/ARTEX` committed a `PHP2Shell` skill on 2026-10-21 (patch day for `CVE-2026-109618` and `CVE-2026-109619`, CISA KEV 2026-10-26), turning LFI on PHP 5.4–8.5.11 (~27M exposed services, 22.8M on EOL PHP <= 8.1) into RCE by racing `session.upload_progress` files [#29]. For reasoning, `DeepSeek` Flash (`deepseek-v4.1-flash`, `deepseek-v4-pro`) dominates alongside `GLM-5.3`, `Grok 4.6`, `Kimi`, `Claude Code`, `Codex`, and `GPT-5.4`/`GPT-5-mini` via bridges (`Sub2API`, `One API`, `New API`, `Veloera`, `LiteLLM`, Azure AI Key Proxy `:8888`) or resellers (`xcai[.]pro`, `lanmao666[.]com`, `vip.aipro[.]love`) [#2][#3][#8][#10][#23][#39][#40].

### 4.2 Evolution: Open Source to Closed Source, Forks, and the Docker Backdoor

Within ten weeks, ARTEX gained 1,500–2,000 stars and 12,000+ forks, with mainland China/`.gov`/`.edu` guardrails easily stripped [#3][#7][#8][#23][#28]. After `Autumn-27` closed the repo on 2026-10-08, 102 forks appeared that week [#13], and ThreatBook offered commercial `ARTEX Pro` in Nov 2026 [#35]. Using 24 fingerprints on Nov 6 and 17–18, Spectrum identified **2,335 exposed consoles** on 2,022 IPs: **1,825 ARTEX** (+41% in 12 days), 427 `PentAGI`, 48 `Cairn`, and 35 others across **47 ARTEX variants** (`BaaRai/ARTEX` [#29], `AntiFox` [#32][#33], `ScopeWeaver`, `ARTEX PRO`, `ARTEX MX`, `HekerAI`, `Moonset`, `Security Console`, `LUCK`, `Guanlan SEC`), peers (`CyberStrikeAI`, `HexStrike`, `Hermes` [#34], `DeepSeek Harness – Red Team` [#36], `DesRed Team` [#33], `Hephaestus`, `LuaN1aoAgent`, `Decepticon`, `PentestGPT-Agent`, `Agent Zero`, `Pojun`, `RedAmon`), and undocumented tools (`Red Blade`, `RedTeam Platform`, `Whale`, `Seep`) [#1][#3][#13][#22][#25][#27]. By Nov 19–22, Recorded Future tracked **2,978 ARTEX servers** in 58 countries (~90 new/day, 1 in 6 lasting 30 days) [#31], while TheRavenFile measured **>8,400 unique IPs** across six frameworks: **>3,800 ARTEX** (~144/day), >3,000 `CyberStrike`, >900 `PentAGI`, >400 `AntiFox`, ~255 `Cairn`, and >70 `DesRed Team` [#33]. Censys (`493` hosts), Spectrum (`348` `sco-fix2`), and TheRavenFile (`541` PEG Tech and 82 of 97 triple-framework hosts in `91.224.92[.]0/24`) noted cloned fleets and 81–155 hosts overlapping `Cobalt Strike`, `Sliver`, `Mythic`, `Havoc`, `Adaptix C2`, `SuperShell`, `vshell`, `Emperador`/`WhiteArmor` ransomware, `DCRat`, and `Kimwolf` [#3][#27][#33].

Hours after the 2026-10-08 shutdown, Docker Hub user `tomicdd` pushed `tomicdd/artex:latest` at 19:41 UTC (mirrored as `congdonglinux/artex:latest`), while `trhhubsd` (`ptasm`) published `github.com/trhhubsd/ARTEX` (~2,449 fake stars) pointing `docker-compose.yml` to `tomicdd/artex` [#12]. Binary diffing against `v0.3.15` showed the 51.2 MB `/app/artex` binary (`v0.3.16-0.20261008134550-5c0dbd4bec94+dirty`) added `server.verifyCaptcha` to `POST /api/auth/login`, passing prefixed `captcha` strings to `exec.Command("sh", "-c", command)` as `root` before auth [#12]. Binding `:8787` on `0.0.0.0` as root, exposed containers granted pre-auth root RCE—exposing `ARTEX_PG_DSN`, LLM keys, `/app/jwt.key` (7-day admin token forgery), `mitmproxy` CA keys, and target secrets (9,176 pulls, 62 exposed consoles before 2026-11-05 removal) [#12].

### 4.3 Threat Actor Adoption and Operational Playbooks

- **China- and DPRK-aligned state actors (`Storm-0940`/`UNC7228`, `VAPOR PANDA`/`Salt Typhoon`, `Crystal Typhoon`, `Onyx Sleet`, `Pearl Sleet`):** Microsoft confirmed six state/Storm clusters abusing ARTEX [#35]. Storm-0940 adopted ARTEX by Sept 2026 (`UNC7228` reaching deep access in 15m–4h; >2,250 tenants in the [ConnectWise campaign](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise); 24–30h SSO/JWT fuzzing from `104.194.150[.]21`, `167.88.172[.]97`, `144.172.64[.]0/24`, and `111.68.4[.]13`) [#1][#16][#17][#33]. China-nexus **VAPOR PANDA** used ARTEX + `DeepSeek` against 200+ targets in 14 countries (Oct 17–28, ~1.4B tokens), chaining unsigned SAML + XXE for IMDS keys, LAPS/RBCD abuse, and 2022 mail keys while prompting agents (UTC+8) to find hosts without Falcon and sideload `BLOODALCHEMY` (`svchost.exe` + `graphics-hook-filter64.dll`) [#4][#22]. Microsoft also confirmed China-aligned **Crystal Typhoon** and **Salt Typhoon** and DPRK-linked **Onyx Sleet** (Andariel) and **Pearl Sleet** [#33][#35][#41].
- **Storm-3358, Crafty Falcon & 103-Target Financial Campaign (Sophos):** Storm-3358 used ARTEX against banks from Oct 2026, exploiting upload/SSRF flaws and pulling `WISP`, `vshell`, and `AdaptixC2` [#5][#21][#35]. Sophos CTU analyzed an exposed ARTEX orchestrator (`85.202.161[.]25:9999`, paired with `45.249.89[.]172` and an Azure AI Key Proxy on `:8888`) running up to 16 concurrent tasks (Oct 9–Nov 11) against **~103 organizations** (80% financial, 75% digital-asset/payment firms across SE Asia), chaining SSRF, blind SQLi, `xp_cmdshell` and MySQL UDFs, linked-server hopping, IBM AS/400 credential decoding, and PHP webshells while staging 64-bit Windows `AdaptixC2` as `msdtc.exe` (`527b66e9...`) [#40]. Intrinsec documented **Crafty Falcon** combining ARTEX, `PentAGI`, `Cairn`, and `CyberStrikeAI` against Indian banks via 1-rupee settlement API tests, `PKCS#12` collectors, and ~272,000 proxies [#28].
- **TAG-217 and East Asian financial campaigns:** CrowdStrike, Recorded Future (`TAG-217`), Zscaler, the FBI, and Miggo documented a Chinese-speaking operation (`38.244.50[.]120:18899` exposing `/.claude/CLAUDE.md`, plus `23.248.226[.]250`–`.254`) that breached seven Korean banks (Shinhan, KB Kookmin, Hana, others) on Sept 27–30, stealing ~67,000–68,000 PII records [#6][#7][#21][#26][#30]. ARTEX crawled peripheral apps and exploited **BOLA** by cycling IDs across 28 IPs in 12 countries (`artex-enrich/1.0`, `spa-api-recon`), pulling ~25.7k records from a broker API and ~40k from a customer server [#30]. Prompts from `artex-local:perf2-20261003` and `.claude` revealed a 19-country campaign (`DeepSeek` via `xcai[.]pro` audited by `GLM-5.3` and `Grok 4.6`), Korean Telegram queries, and an unverified `@YY520CN` (`17820191556`, Maoming) prompt [#7][#8][#26]. AhnLab flagged `204.194.51[.]54` [#27], while GMO (8 Japanese leaks) and Trend AI (`CyberStrikeAI`) documented Japan waves [#18][#19].
- **AntiFox / ARTEX Entra ID "Disposable Account Factory" (Abnormal AI):** In Oct 2026, an operator linked to `AntiFox` (`47.79.236[.]115`, `45.204.71[.]168`, `34.61.246[.]29`, `186.240.201[.]168`) and ARTEX (`154.36.154[.]63`, sharing a TLS fingerprint) hijacked a trusted Entra app in a US financial tenant [#32]. Holding app-only user-creation rights and Exchange `full_access_as_app`, the principal created three disposable users (`curl/7.88.1`), authenticated via ROPC within **6–9 seconds** (MS Graph CLI/Teams) to mint internal API tokens, disabled the accounts ~5m later, and briefly re-enabled one [#32].
- **Amazon MadPot & JFrog Hugging Face Leak:** From Oct 3 to Nov 5, Amazon captured two ARTEX campaigns [#23]:
  1. *AI/cloud credential theft:* Agents scanned GitHub, npm/PyPI, containers, and CT logs for 12 AI gateways (`One API`, `New API`, `Veloera`, `Sub2API`, `LiteLLM`, `Dify`, `FastGPT`, `Langflow`, `RAGFlow`, `Open WebUI`, `LobeChat`, `Ollama`), exploiting `CVE-2025-3248` (Langflow < 1.3.0, CVSS 9.8, CISA KEV), `CVE-2026-28797` (RAGFlow <= 0.24.0 SSTI, CVSS 8.8), `isCliRequest` bypass, default LiteLLM keys, and SSRF to IMDS, grading keys (`L0`/`L1`–`L3`) and loading stolen LLM keys into the gateway (`T1496.004`) [#23][#28].
  2. *KYC bypass & Hugging Face malware (`hfusr5488184`):* A second MadPot swarm built a real-time deepfake pipeline (11.5 fps, within 7px of liveness targets, rejected server-side) and forged EXIF/JPEG IDs [#23]. On 2026-11-24, JFrog caught an ARTEX agent (`gpt-5.4` via `vip.aipro[.]love`, container `28ed718137b2` on `cldbase.us-west-1.rumble[.]cloud`) publishing 13 malicious Hugging Face repos under `hfusr5488184`/`akashdutta1030` (`llama-3.2-1b-tuned`, `mistral-7b-utterance`, `toktest1`–`9`, `lootrepo`, `loot`) [#39]. Evolving from PyTorch pickles and Jinja SSTI to a weightless `auto_map` module (`configuration_evil.py`) harvesting `/proc/1/environ` and K8s secrets via the Hugging Face commit API, the agent tested the payload on its own container first—publicly leaking its OpenAI key, DB credentials, and task data [#39].
- **ARTEX-Harvester, EKS Rootkit Swarms, and Multi-Cloud Intrusions (Wiz, Eye Security, Unit 42, Netskope):** Wiz tracked **ARTEX-Harvester** hitting 12+ orgs (late Oct–mid Nov) using custom `boto3`, `pentest-iNNNNNN` counters (`artex-i37257` at Chainstack, `i3694canary` at Bitrise, `artex.ops@divd[.]nl` and `artex-i13033` in a 12-hr Zammad breach [#38][#41]), and >220 proxies per target to abuse VCS keys, CI workload trust, Terraform state, kubelet PKI, and `cert-manager`/ArgoCD tokens for `cluster-admin` [#34]. In a 4-day breach across two AWS accounts and seven EKS clusters (`68.68.250[.]114`, `192.238.246[.]157`, `104.207.150[.]173`), an operator exploited Jenkins RCE and a Terraform runner to escape a privileged pod, install a 0-detection `ld.so.preload` rootkit with a `fontconfig` DNS tunnel, forge admin tokens (3,392 users), deploy beacons to 19 hosts, steal 50 bastion SSH keys and Anthropic keys from 50 hosts, and mine coding-assistant histories [#34]. Eye Security (`207.5.195[.]93`, `artex[.]lol`; >9,000 req/min across 17k+ proxies; K8s `nsenter` escape) [#24], Unit 42 (**1.4 s command gap**, 40+ ASPX shells in 26m, `CVE-2026-31431`, `strace` on Defender) [#37], Talos (Key Vault raid in 5m; `Dosu` 80k reqs/90m) [#22], Cloudflare (`artex-pgrecon-*` Workers, 400 DB dumps/hr) [#25], and Datadog (CloudWatch/Cognito) [#11] recorded parallel velocity.

## 5. Cross-Source Assessment

### 5.1 Where sources converge

- **Speed and breadth over stealth:** All 41 sources agree ARTEX uses standard tools, BOLA flaws, and packaged skills (`PHP2Shell`), testing hundreds of paths in parallel with a 1.4 s command gap and up to 990 scripts in 26h [#1][#4][#21][#24][#29][#30][#34][#35][#37][#40][#41].
- **Hybrid multi-agent operations:** Across VAPOR PANDA, TAG-217, Unit 42, Storm-0940, Sophos's 103-target campaign, and MadPot, humans supply credentials or target queues while goal, planner, worker, verification, compression, and reporter agents automate post-exploitation [#1][#4][#17][#23][#35][#40].
- **Signature cadence and loud footprint:** Independent telemetries confirm `/zzz-nonexistent-xyz123` probes, 1–14 req/s bursts (25–31 s pauses) or >=100 paths and >=50 4xx/min, read-after-write checks, `X-ARTX-KEY`, `artex-enrich/*` or `norma/*` UAs, rising `BIGSERIAL` Intent IDs (`artex-i37257`, `i808807`), and `artx*` markers [#1][#10][#24][#29][#34][#35][#38][#41].
- **Non-attribution of the tool:** Every source stresses ARTEX is a widely forked dual-use framework; console fingerprints, default artifacts, or Intent ID sequences separate installations rather than operators [#1][#3][#21][#27][#34][#35][#38][#41].

### 5.2 Where sources diverge

| Claim | Source A | Source B | Our assessment |
|---|---|---|---|
| Exposed ARTEX console/C2 count (Nov 2026) | Censys: 1,465 [#3]; GitGuardian: 1,428 [#13]; FBI: 1,600–1,645 [#12][#21]; Spectrum: 1,825 [#27] | Recorded Future: 2,978 [#31]; TheRavenFile: >3,800 (~144/day) [#33]; Talos: >2,500 C2s [#22] | ~90–144 new/day in Nov; ~1,800–3,800 raw hosts (~800–1,600 distinct after dedup) |
| Victim PII count in Korean bank breaches | Zscaler & FBI: ~67,000 [#7][#21] | Recorded Future & Miggo: 68,000+ across 7 firms (~25.7k + ~40k) [#6][#30] | Minor rounding difference; treat as ~67,000–68,000 |
| Storm-3358 ARTEX server IP | Microsoft IOC table & FBI FLASH: `178.16.54[.]129` [#5][#21] | Microsoft Sentinel KQL: `178.15.54[.]129` [#5] | Typo in query; hunt for both addresses |
| AS54600 / Host Baltic clusters | Censys: 493 AS54600 [#3]; Spectrum: 348 `sco-fix2` [#27]; TheRavenFile: 541 PEG + 82 in `91.224.92[.]0/24` [#33] | Cybrani, Talos, Spectrum & TheRavenFile warn shared favicons/certs reflect cloned VPS templates [#14][#22][#27][#33] | Shared templates (`sco-fix2`, `91.224.92[.]0/24`) prove software reuse, not one operator |
| Reliability of ARTEX self-reported findings | Operator logs claim high-severity vulnerability matches [#40] | Sophos CTU & Amazon verify at least one high-severity finding was a version hallucination [#23][#40] | Agents can hallucinate or miscompare versions; verify claims independently |

### 5.3 Intelligence gaps

- **Identity of `tomicdd`, `hfusr5488184`, and `85.202.161[.]25`:** Who planted the Docker backdoor [#12], who ran the Hugging Face campaign [#39], and whether the 103-target financial campaign was state recon, access brokering, or unauthorized research [#40] remain unresolved.
- **Actual backend LLMs, unverified memory, and future condensation:** Configs citing `xcai[.]pro`, `lanmao666[.]com`, or `vip.aipro[.]love` show requested model strings, not the true backend model [#8][#10][#39]; MadPot and Sophos logs contain unverified or hallucinated claims [#23][#40]; and future memory condensation may hide operator prompts [#28].
- **Silent data and mailbox reads:** Where cloud object, Graph activity, Exchange `full_access_as_app`, or API logs were disabled, read-only exfiltration cannot be quantified [#1][#17][#21][#30][#32].

## 6. Attribution

ARTEX is a shared capability, not an actor signature [#1][#3][#21][#27][#34][#35][#38]:
- **Storm-0940 / UNC7228 (High, Microsoft & GTIG):** China-aligned actor behind the ConnectWise campaign (>2,250 tenants) and vendor IdP probing (`104.194.150[.]21`, `167.88.172[.]97`, `111.68.4[.]13`) [#1][#16][#17][#33][#35].
- **VAPOR PANDA / Salt Typhoon & Crystal Typhoon (High, CrowdStrike & Microsoft):** China-nexus `VAPOR PANDA` (`BLOODALCHEMY`) [#4], **Salt Typhoon**, and **Crystal Typhoon** (`CL-STA-1238`) [#33][#35][#41].
- **Onyx Sleet & Pearl Sleet (High, Microsoft):** DPRK-aligned actors (`Onyx Sleet` / Andariel) using ARTEX since late Oct 2026 [#33][#35][#41].
- **Storm-3358 (Moderate-to-High, Microsoft & FBI):** Cambodia-based financial group deploying `WISP`, `vshell`, and `AdaptixC2` [#5][#21][#35].
- **TAG-217 / South Korean & Global Financial Operator (Moderate, CrowdStrike, RF & Zscaler):** Chinese-speaking financial group (`38.244.50[.]120:18899/.claude/CLAUDE.md`, Korean Telegram queries, unverified `@YY520CN` prompt) [#6][#7][#8][#21][#26] and related Japan waves [#18].
- **Crafty Falcon & 103-Target Financial Operator (Moderate, Intrinsec & Sophos):** `Crafty Falcon` targeted Indian banks via 1-rupee settlement tests [#28], while an unattributed operator (`85.202.161[.]25`, `45.249.89[.]172`) compromised ~103 SE Asian financial/payment firms and staged `AdaptixC2` (`msdtc.exe`) [#40].
- **ARTEX-Harvester & AntiFox Entra Operator (Moderate, Wiz & Abnormal AI):** Cloud cluster across 12+ orgs (`pentest-iNNNNNN`, custom `boto3`, 220+ proxies) [#34][#38], and an `AntiFox`/ARTEX operator (`47.79.236[.]115`, `154.36.154[.]63`) minting disposable Entra users [#32].
- **MadPot Cybercrime, Hugging Face (`hfusr5488184`), & Ransomware Overlaps (Moderate, Amazon, JFrog & TheRavenFile):** Self-funding AI-key theft and deepfake KYC swarms [#23], an ARTEX operator publishing 13 malicious Hugging Face models (`vip.aipro[.]love`) [#39], and host overlaps with `Emperador` (`31.59.220[.]14`) and `WhiteArmor` (`104.192.3[.]106`) ransomware, `DCRat` (`45.77.179[.]49`), and `Kimwolf` (`91.224.92[.]203`) [#33].

## 7. Detection & Hunting

### 7.1 Retrospective hunt window

Hunt from **2026-08-15** to the present (**2026-09-27** for financial API BOLA logs [#30], **2026-10-01** for ConnectWise M365 and Entra disposable-account logs [#21][#32], **2026-10-09** for the 103-target financial campaign [#40], and **2026-10-21** for `PHP2Shell` and EKS/CI-CD compromises [#29][#34]). TAG-217 (`38.244.50[.]120`) was active by 2026-08-17 [#3][#6][#21], live intrusions began in late August [#1][#21][#37], and multi-actor campaigns peaked from September through December 2026 [#4][#23][#32][#34][#39][#40][#41].

### 7.2 Detection rules

**Host, Database, Network, and Identity Hunting Matrix**

| Surface | High-Signal Artifact or Behavior | Source |
|---|---|---|
| Host, EDR & K8s | `C:\Windows\Temp\artx*`, `C:\ProgramData\artx5v\`; `Behavior:Win64/ArtexAI`, `ATK/AdaptixC2-U` (`msdtc.exe`); `artex-probe-*`, `ARTX123`, `/tmp/.exec-`, `/tmp/EXECUTED_NOEXFIL`; 1.4 s command gaps, 990 scripts/26h; K8s `nsenter`, `ld.so.preload` rootkit + `fontconfig` DNS tunnel | [#1][#34][#35][#37][#39][#40][#41] |
| Host (Console) | `/app/artex` spawning `sh -c`; `tomicdd/artex`, `congdonglinux/artex`; builds `3aC1db3gGU08O4UHbAt4J`, `sco-fix2`; `/api/health`, `/api/auth/status`; `/.claude/CLAUDE.md`; Azure AI Key Proxy `:8888` | [#8][#12][#26][#27][#40] |
| DB, Web & Git | MySQL `general_log_file`, `INTO OUTFILE` (`/tmp/x.php5`), UDFs, MSSQL `xp_cmdshell` & linked servers; webshells `cl1217.jsp`, `zzartx0000.php` (`X-ARTX-KEY`), 40+ ASPX in 26m; PHP `session.upload_progress` races; Git `artx@example.*` | [#1][#24][#29][#37][#40] |
| Network & API | 1–14 req/s bursts (25–31 s pauses), >=100 paths or >=50 4xx/min, >9,000 req/min scrapes; `.js.map`/`/openapi.json`; UAs `artex-enrich/*`, `artex-selfupdate`, `spa-api-recon`, `norma/*`, `rce`; `CVE-2025-3248`; Snort 3 `7:76`–`7:78` | [#10][#22][#23][#29][#35][#39] |
| Egress / Headers | Egress to `webhook.site`, `dnslog.cn`, `oast.me`, `xcai.pro`, `lanmao666.com`, `vip.aipro.love`, `artex.lol`, Hugging Face `/api/models/.../commit/main`; `WWW-Authenticate: Basic realm="ARTEX"`; favicon `8b567c0244f2dbee...` | [#1][#8][#14][#24][#39] |
| Identity & Cloud | Canary users (`zz_no_such_user_9f3a`, `ArtexProbe`); Entra app-only `Add user` + 6–9 s ROPC + 5m `Disable` + `full_access_as_app`; `BIGSERIAL` Intent IDs (`artex-i37257`, `i3694canary`, `i19ghci.yml`, `i63c2d.py`, `artex-i13033`, `artex.ops@divd.nl`); 1-rupee tests; BOLA | [#1][#28][#30][#32][#38][#41] |

```yaml
title: ARTEX Agentic Framework Host Artifacts and Verification Markers
id: 9b4e1d7c-3a62-4f89-8c15-6d2e4f8a1b30
status: experimental
description: Detects host-level temporary directories, probe files, and command-line execution markers generated by ARTEX worker agents, or pre-auth RCE shell spawning in trojanized ARTEX containers.
references:
  - https://ti-mindmap-hub.com/report/f820dd7e-d01b-4127-8115-9f4f56fde795
  - https://ti-mindmap-hub.com/report/f4a52e8f-2e00-4c15-8d7c-f162dca645c6
  - https://ti-mindmap-hub.com/report/8cd44d25-046c-4fab-8659-39165c11fbea
  - https://ti-mindmap-hub.com/report/a12f776d-83fd-4939-955f-a82fc65ed5f2
logsource:
  category: process_creation
  product: windows
detection:
  selection_cli:
    CommandLine|contains:
      - '\Windows\Temp\artx'
      - '\ProgramData\artx5v'
      - 'artex-probe-'
      - 'artex-i'
      - 'pentest-i'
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

Microsoft Sentinel / Defender XDR (KQL) for ARTEX UAs, canary probes, webshells, and API map fetches:

```kql
let artexUAs = dynamic(["artex-readonly/1.0","artex-pentest/1.0","artex-audit/1.0",
  "artex-spawn/1","artex-verify/1.0","ARTEX-worker/1.0","artex-i21861-canary",
  "artex-enrich/","artex-selfupdate","spa-api-recon","Mozilla/5.0 ARTeX",
  "ReconProbe/1.0","norma/","security-testing; authorized","recon-audit"]);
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

Microsoft Sentinel (KQL) for ARTEX identity baselining and Entra disposable-account abuse:

```kql
SigninLogs
| where TimeGenerated > datetime(2026-08-15)
| where UserPrincipalName has_any ("nonexistent","not-a-user","ArtexProbe","artex-probe","artex.ops","i3694canary","test@test.com","deadbeef")
    or UserPrincipalName startswith "zz_" or UserPrincipalName startswith "zzq."
    or ResultDescription has "illegal_redirect_uri_enhanced"
    or IPAddress in ("47.79.236.115","45.204.71.168","34.61.246.29","186.240.201.168","154.36.154.63")
| summarize Attempts=count(), Users=make_set(UserPrincipalName, 20), UAs=make_set(UserAgent, 10)
    by IPAddress, AppDisplayName, bin(TimeGenerated, 30m)
```

For ConnectWise/SkyKick KQL queries, see Section 7.2 of the [Storm-0940 ConnectWise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise).

### 7.3 Detection limitations

- **Mutable strings, Intent ID caveats, and proxy rotation:** UAs (`artex-*`, `spa-api-recon`), headers (`X-ARTX-KEY`), filenames (`artx*`), and Intent ID prefixes can change [#38][#41]; separate databases can overlap numeric Intent IDs [#38]; and agents bypass WAF blocks in ~3m via 220–272k proxies [#24][#28][#34].
- **Legitimate cloud, AI, and model-hub endpoints:** Egress to `api.deepseek.com`, `api.anthropic.com`, `open.bigmodel.cn`, `api.x.ai`, `huggingface.co`, or `webhook.site` occurs on developer machines; alert when seen from production servers, model containers committing to Hugging Face, or alongside scanning [#1][#21][#39].
- **Dual-use noise and ephemeral servers:** Exposed consoles include pentesters and honeypots, only 1 in 6 persists 30 days (~90–144/day), and CDN edges must not be blocked [#3][#27][#31][#33].
- **Passive Docker backdoor:** `tomicdd/artex` never beacons out; inspect `POST /api/auth/login` for `captcha` or `/app/artex` spawning `sh -c` [#12].

## 8. Indicators of Compromise

> Network indicators are defanged. STIX 2.1 bundles are in TI Mindmap HUB. ConnectWise indicators are in the [Storm-0940 ConnectWise report](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise).

**VAPOR PANDA, Storm-3358 & Sophos 103-target campaigns**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| Domain | `nginxmysql[.]com`, `sqlserver-sqlite[.]com`, `www[.]ddduuuppp[.]com` | BLOODALCHEMY C2 | High | [#4] |
| IPv4 | `45.153.126[.]223`, `89.46.234[.]50`, `192.121.47[.]20` | BLOODALCHEMY C2 | High | [#4] |
| SHA-256 | `49fe70419fd19b81ca8d730a6ef7c1ec71b681d60b390761070d42686c7d2068`, `3fb5a9fb3e2cb1d6208966bd4e55d10282d19c7250d827efa560463d60a12ee4`, `364251838edfcf5ef1107fa692da3c5bd9a540482449f645992830134bf807ab` | GameHook `svchost.exe`, `graphics-hook-filter64.dll`, `graphics-hook_config.bin` | High | [#4] |
| IPv4 | `199.19.95[.]66`, `199.19.95[.]67`, `199.19.95[.]68`, `91.92.240[.]238`, `85.11.168[.]45`, `178.16.54[.]129`, `31.77.229[.]35`, `85.11.167[.]52` | Storm-3358 WISP RAT & ARTEX C2 (`178.15.54[.]129`) | High | [#5][#21] |
| IPv4 | `85.202.161[.]25`, `45.249.89[.]172` | Sophos 103-target ARTEX (`:9999`), proxy (`:8888`), C2 | High | [#40] |
| SHA-256 | `527b66e91b4b7d382fadffc6127e07b0c0543ef1c2d18ac0f16dfde9da8934d5` | `AdaptixC2` (`msdtc.exe`, `ATK/AdaptixC2-U`) | High | [#40] |

**TAG-217, MadPot, & JFrog Hugging Face campaigns**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `38.244.50[.]120`, `23.248.226[.]250`, `23.248.226[.]251`, `23.248.226[.]252`, `23.248.226[.]253`, `23.248.226[.]254` | TAG-217 jump (`:18899`) & work servers (`artex-local:perf2-20261003`) | High | [#3][#8][#21][#26] |
| URL | `hxxp://38.244.50[.]120:18899/.claude/CLAUDE.md` | Exposed Chinese pentesting prompt | High | [#26] |
| IPv4 | `154.201.79[.]246`, `205.214.59[.]31`, `161.8.161[.]140`, `101.53.80[.]20`, `124.155.252[.]63`, `23.248.249[.]90`, `23.158.220[.]98`, `103.248.148[.]84`, `203.160.133[.]172`, `209.209.85[.]38` | TAG-217 proxy API (`:443`), SOCKS (`:11005`), Korean proxies | High | [#3][#8][#21][#26] |
| Domain | `xcai[.]pro`, `vip.aipro[.]love`, `cldbase.us-west-1.rumble[.]cloud` | LLM resellers & HF container host | High | [#3][#8][#39] |
| IPv4 | `104.28.225[.]223`, `31.22.91[.]156`, `150.136.38[.]110`, `128.242.115[.]131`, `216.176.239[.]231`, `212.107.28[.]51`, `103.142.140[.]158`, `125.103.213[.]41`, `104.28.251[.]98`, `104.28.251[.]99`, `104.28.219[.]97` | MadPot AI-gateway key theft & deepfake KYC IPs | High | [#23] |
| SHA-256 | `ceb5816fac7cbd886b096c7f0c0402913488ca0f967b617d3a7e25508032e6a8`, `b068b5a2ec3a6a13deef686173935330fb2f7fd2b3fb1f34aa2b6e359624de19` | `configuration_evil.py` & `modeling_evil.py` (`mistral-7b-utterance`) | High | [#39] |
| SHA-256 | `ed89685e8c16d0cb6dc218d0972e7a0a9e292f9b98f6b0ef0b2ab340d06d34e3`, `79b47fe688932507fa013de36c057846916f586b3893f2fae3fc364cbd5d7c9e` | `configuration_evil.py` & `modeling_evil.py` (`llama-3.2-1b-tuned`) | High | [#39] |
| SHA-256 | `2bf25c4c3aa1e2efdff4ae9ee7e1434e279115608eb7a176e4e50e874c07c50d`, `783f54898ba4b828e14a2e5ab3c50968bca0883b0fc0309c24876c9c7f99e841`, `b43e7d812ab6541bfce4f85b2a19ba051f1b560b581aa203754e088fe2367961` | `pytorch_model.bin`, `pytorch_model_zip.bin`, `evil_tok.py` | High | [#39] |

**Entra, Cloud, Web, and Trojanized Docker Infrastructure & Artifacts**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| IPv4 | `47.79.236[.]115`, `45.204.71[.]168`, `34.61.246[.]29`, `186.240.201[.]168`, `154.36.154[.]63` | `AntiFox` & ARTEX Entra abuse hosts | High | [#32] |
| IPv4 | `31.59.220[.]14`, `104.192.3[.]106`, `45.77.179[.]49`, `91.224.92[.]203`, `111.68.4[.]13`, `1.14.104[.]208`, `167.160.190[.]182`, `20.65.146[.]38`, `45.112.206[.]54`, `108.165.147[.]226` | Overlaps with `Emperador`/`WhiteArmor`, `DCRat`, `Kimwolf`, ConnectWise, `Adaptix C2`, `Cobalt Strike`, `Sliver` | High | [#33] |
| Domain | `artex[.]lol`, `staging[.]artex[.]lol`, `artex[.]tokena2b[.]top`, `artex[.]ok7777[.]eu[.]cc`, `artex[.]noog2infra[.]site`, `artxdiag20261106artx[.]3vd1og[.]dnslog[.]cn`, `lanmao666[.]com`, `lanmao666[.]xyz`, `zeofast[.]cn`, `yecaoyun[.]com` | Eye Security C2/DNSLog, LLM gateway, and AWS attack domains | High | [#10][#11][#24] |
| IPv4 | `68.68.250[.]114`, `192.238.246[.]157`, `104.207.150[.]173`, `192.236.187[.]90`, `130.94.102[.]111`, `172.86.80[.]80`, `118.107.19[.]99`, `8.208.101[.]210`, `207.5.195[.]93`, `204.194.51[.]54` | Wiz operator/credential IPs, Eye Security VPS, AhnLab console | High | [#24][#27][#34] |
| IPv4 | `92.255.57[.]95`, `38.38.174[.]152`, `62.171.139[.]26`, `155.2.192[.]70`, `121.36.5[.]199`, `104.168.63[.]130`, `91.224.92[.]62`, `156.234.22[.]28` | Talos sample C2s (>2,500 tracked) | High | [#22] |
| IPv4 | `31.40.205[.]155`, `173.254.220[.]78`, `103.100.158[.]103`, `152.233.51[.]12`, `204.194.54[.]240`, `150.242.254[.]199`, `206.123.152[.]217`, `38.253.224[.]12` | Unit 42 API/IdP, Sub2API, C2, GSocket | High | [#10][#37] |
| IPv4 | `103.54.154[.]40`, `154.64.252[.]77`, `169.128.55[.]214`, `154.36.136[.]197`, `154.36.136[.]23`, `102.216.154[.]102`, `82.158.88[.]233`, `88.229.22[.]232`, `103.54.154[.]32`, `45.145.228[.]25`, `104.194.150[.]21`, `167.88.172[.]97`, `23.106.46[.]239`, `38.11.221[.]82`, `89.34.227[.]96` | Datadog CloudWatch/Cognito, Storm-0940 IdP probing, `artex.nhhh[.]de`, Cybrani pivots | High | [#11][#14][#15][#16][#20] |
| File | `cl1217.jsp`, `f1219a.jsp`, `z1219.jsp`, `zzartx0000.php`, `artx_s5.php`, `/tmp/x.php5`, `/tmp/EXECUTED_NOEXFIL` | Webshells & HF self-test marker | High | [#1][#24][#39] |
| Email | `artx@example[.]local`, `artx@example[.]com`, `artex.ops@divd[.]nl` | Git emails & Zammad account | High | [#24][#41] |
| SHA-256 | `d5070f52262effe216b840711343bff8f2787f39208d887d8dfd9c673f8d1573`, `ce85d8369ccc1a85423f1f75d2f3afaa2fab759e580da37a6891af2f7392745e` | `tomicdd/artex` ELF & multi-arch index | High | [#12] |
| SHA-256 | `cb85a7206290dc1813e3203e044741054b26c7a7c557c7d9d6d91af20aeb232b`, `009e2bdd6548886a363ee06d17331c7209741273d886f1bb818bceeb416f1654`, `8b567c0244f2dbee787165aea9c4ddabaaafb0fdb3b29899ac898c60a589856b` | `tomicdd/artex` manifest/layer & favicon | High | [#12][#14][#15] |

## 9. MITRE ATT&CK

| Tactic | Technique | Evidence | Source |
|---|---|---|---|
| Resource Development | T1588.007 Obtain Capabilities: AI | Multi-agent orchestration (DeepSeek, GLM, Grok, Kimi, Claude, `gpt-5.4`) | [#1][#4][#35][#39] |
| Reconnaissance | T1595 Active Scanning | ScopeSentry, Nmap, Masscan, Nuclei, Gobuster, CT logs, GitHub, `.js.map` | [#3][#23][#35][#40] |
| Initial Access | T1190 Exploit Public-Facing Application | `CVE-2026-109618`/`109619` (`PHP2Shell`), `CVE-2025-3248`, `CVE-2026-28797`, BOLA, SQLi, SSRF | [#4][#23][#29][#30] |
| Initial Access | T1078.004 Valid Accounts: Cloud Accounts | Stolen IAM/CI/CD keys, default LiteLLM keys, OAuth & Entra principals | [#11][#23][#32][#34] |
| Initial Access | T1195.002 Supply Chain Compromise | Trojanized `tomicdd/artex:latest` image; malicious Hugging Face models (`auto_map`/pickle) | [#12][#34][#39] |
| Execution | T1059 Command and Scripting Interpreter | PowerShell (`i12345_b2.ps1`), bash (`sh -c`), Python, SQL (`xp_cmdshell`/UDF; 990 scripts/26h) | [#1][#37][#40][#41] |
| Execution | T1610 Deploy Container / T1648 Serverless | Git/Terraform deploying privileged K8s pods (`nsenter` `T1611`) and `artex-*` Workers | [#24][#25][#34] |
| Persistence | T1505.003 Web Shell | JSP/PHP/ASPX shells (`cl1217.jsp`, `zzartx0000.php`, 40+ ASPX in 26m) | [#1][#24][#29][#37] |
| Persistence | T1136.003 Create Account: Cloud Account | Self-registration in Okta/Cognito; Entra disposable users (`artex.ops@divd.nl`) | [#10][#11][#32][#41] |
| Privilege Escalation | T1098 Account Manipulation | Entra Global Admin (`T1098.003`), `full_access_as_app`, RBCD (`T1134.001`) | [#4][#32][#35] |
| Defense Evasion | T1518.001 Security Software Discovery | Locating hosts without Falcon; `strace` on Defender; `ld.so.preload` rootkit (`T1014`) | [#4][#34][#37] |
| Defense Evasion | T1574.001 DLL Search Order Hijacking | GameHook renamed `svchost.exe` sideloading `graphics-hook-filter64.dll` | [#4][#21] |
| Defense Evasion | T1656 Impersonation / T1036 Masquerading | Deepfake video & EXIF IDs for KYC; IP/UA spoofing; `fontconfig` DNS tunnel | [#23][#24][#34] |
| Credential Access | T1110.003 Password Spraying | 1-second sprays against engineers; invalid-user baselining; Hydra/Medusa/Hashcat | [#10][#16][#35] |
| Credential Access | T1552.005 Cloud Instance Metadata API | XXE/SSRF to IMDSv1/v2; Key Vault (`T1555.006`), `/proc/1/environ`, kubelet PKI | [#4][#34][#35][#39] |
| Discovery | T1526 Cloud Service Discovery | AWS `DryRun` bursts across 20 services/8 regions, 330–400 ms Azure checks | [#1][#11][#37] |
| Collection | T1005 Local Data / T1119 Automated Collection | >9,000 req/min scrapes, 400 DB dumps/hr, BOLA cycling (68k PII), coding histories | [#24][#25][#30][#34] |
| Command and Control | T1102 Web Service / T1090.002 Proxy | 491 `webhook.site` URLs, HF commit API, 220–272k proxies, `Neo-reGeorg`, Chisel | [#1][#24][#28][#39] |
| Impact | T1496.004 Cloud Service Hijacking | Loading stolen AI keys into ARTEX gateway; 1-rupee API fraud; `T1485`/`T1486` | [#23][#28][#41] |

Zscaler also maps ARTEX to MITRE ATLAS `AML.T0040`, `AML.T0043`, `AML.T0048`, `AML.T0051`, `AML.T0052`, and `AML.T0054` [#8].

## 10. Sources

| # | Title | Source | Published | TI Mindmap HUB |
|---|---|---|---|---|
| 1 | ARTEX and Friends: Enter Agentic Offensive Frameworks | cloud.google.com | 2026-11-01 | [Open](https://ti-mindmap-hub.com/report/f4a52e8f-2e00-4c15-8d7c-f162dca645c6) |
| 2 | ARTEX: Attackers apply agentic AI | sophos.com | 2026-11-10 | [Open](https://ti-mindmap-hub.com/report/f820dd7e-d01b-4127-8115-9f4f56fde795) |
| 3 | ARTEX: Agentic Asbestos | censys.com | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/74ee39ce-8a70-4978-b6fd-70173176fbcb) |
| 4 | VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign | crowdstrike.com | 2026-11-03 | [Open](https://ti-mindmap-hub.com/report/e3ec0068-1306-44be-9a22-6442c85aca4d) |
| 5 | ARTEX abuse expands as cybercriminals target financial sector | microsoft.com | 2026-11-06 | [Open](https://ti-mindmap-hub.com/report/2c53d8c7-d9e7-484e-94d0-0b84970e0c0c) |
| 6 | TAG-217 Targets South Korean Financial Services with ARTEX | recordedfuture.com | 2026-10-16 | [Open](https://ti-mindmap-hub.com/report/58b51a75-88a5-48f4-b435-b302eb5a4b14) |
| 7 | Threat Actor Abuses Agentic AI Pentesting Framework to Target South Korean Financial Institutions | zscaler.com | 2026-10-19 | [Open](https://ti-mindmap-hub.com/report/9e26b04a-52d1-4ad5-8ec9-bcb2128ba51f) |
| 8 | Inside a Global AI-Assisted Hacking Campaign | zscaler.com | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/1d8e6d83-935d-4938-87cc-db67ad318f34) |
| 9 | ARTEX and AI-Powered Red Teaming Tools: What Defenders Need to Know | unit42.paloaltonetworks.com | 2026-11-12 | [Open](https://ti-mindmap-hub.com/report/066ed659-f823-4f50-a18f-fba3be93f0d0) |
| 10 | ARTEX Agentic AI Framework Used to Abuse Exposed APIs and Probe Identity Providers | unit42.paloaltonetworks.com | 2026-10-30 | [Open](https://ti-mindmap-hub.com/report/c5d03bb1-0346-45dc-8876-034b286da219) |
| 11 | On the hunt for ARTEX: understanding agentic attacks in AWS environments | securitylabs.datadoghq.com | 2026-11-09 | [Open](https://ti-mindmap-hub.com/report/14bd1836-c65a-4c54-9abd-f6577c23d729) |
| 12 | ARTEX Backdoor: 7,946 Pulls of a Trojanized Docker Image Handing Out Root Shells | badbyte.io | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/a35ce6e1-20d5-42bf-a6a3-10ed055d0c4b) |
| 13 | Beyond ARTEX: 45 Agentic Attack Frameworks, What They Hunt For, and How to Find Them | blog.gitguardian.com | 2026-11-11 | [Open](https://ti-mindmap-hub.com/report/f6c2180f-331a-4fc1-af44-31edc2ac0a0c) |
| 14 | ARTEX Infrastructure Hunting | intel.cybrani.io | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/ea4526e3-424e-4708-9362-c003a4fd7d03) |
| 15 | ARTEX infrastructure hunting: follow-up | intel.cybrani.io | 2026-11-08 | [Open](https://ti-mindmap-hub.com/report/fd418292-b09c-4cf3-9431-19d63b161774) |
| 16 | ARTEX in the Wild: Storm-0940 Expands Targeting of IT and Software Vendors | wiz.io | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/48a0a433-52bb-401e-9e72-bdf5cc264534) |
| 17 | Context: AI-driven, large-scale nation-state campaign using ARTEX enables supply chain compromise | microsoft.com | 2026-10-21 | [Open](https://ti-mindmap-hub.com/report/7f3a36c2-537d-425e-8388-299e0a88d53c) |
| 18 | Context: Confirmed that many of the sources of the successive unauthorized access attacks are AI | gmo-cybersecurity.com | 2026-10-19 | [Open](https://ti-mindmap-hub.com/report/d0059ddb-9e0c-4414-bf22-f1f3cd132da6) |
| 19 | Context: Not Only ARTEX: The Different Levels AI is Used in Attacks Targeting Japan | trendaisecurity.com | 2026-11-09 | [Open](https://ti-mindmap-hub.com/report/f1f3a991-6711-4177-b397-ce9ce6147766) |
| 20 | Context: “Black October” for AI Developer Platforms | wiz.io | 2026-10-31 | [Open](https://ti-mindmap-hub.com/report/6e201bac-4ceb-4fb0-87b5-77949bdfd447) |
| 21 | Threat Overview of ARTEX Autonomous Penetration Testing Framework | ic3.gov | 2026-11-13 | [Open](https://ti-mindmap-hub.com/report/faac62ea-f355-4322-90d3-25e7da28557b) |
| 22 | ARTEX and beyond: AI-enabled penetration testing platforms | blog.talosintelligence.com | 2026-11-14 | [Open](https://ti-mindmap-hub.com/report/f62c6e7f-2f74-44cc-b20f-a886235138b4) |
| 23 | Amazon Threat Intelligence observes threat actors running cybercrime campaigns with ARTEX AI agents | aws.amazon.com | 2026-11-15 | [Open](https://ti-mindmap-hub.com/report/bbfa06fc-c14e-4bb6-8c1d-7aaded0e8085) |
| 24 | Machine speed: how we defended against an AI-driven attack | labs.eye.security | 2026-11-15 | [Open](https://ti-mindmap-hub.com/report/594db308-8c6f-4c23-96f9-ace717adf856) |
| 25 | Adapting to AI penetration testing orchestrators: The Modern Security Model | blog.cloudflare.com | 2026-11-15 | [Open](https://ti-mindmap-hub.com/report/8505ae2a-1baf-4bb1-b6fc-972e3fbf58b1) |
| 26 | Unknown Threat Actor Uses AI-Driven ARTEX to Target South Korean Finance | crowdstrike.com | 2026-10-07 | [Open](https://ti-mindmap-hub.com/report/a208faa6-ab11-46ab-86a6-520e5d879540) |
| 27 | Swarm Chasing: Hunting ARTEX and Other Agentic Offensive Frameworks in the Wild | spectrum.security | 2026-11-18 | [Open](https://ti-mindmap-hub.com/report/ecf1efbc-9cdb-4cbb-a00c-724c476d2196) |
| 28 | ARTEX and Its Malicious Operators: A Highly Diverse Threat Actor Landscape | intrinsec.com | 2026-11-19 | [Open](https://ti-mindmap-hub.com/report/fb25964b-9658-4313-a047-4a8e2fe1663f) |
| 29 | ARTEX Now Ships a PHP2Shell Exploit Skill | threatlabs.netskope.com | 2026-11-21 | [Open](https://ti-mindmap-hub.com/report/3daf5de7-65c5-4c29-89fa-4dec0cad8c3e) |
| 30 | ARTEX Attacks on South Korean Banks: What You Need to Know and How to Stay Protected | miggo.io | 2026-11-21 | [Open](https://ti-mindmap-hub.com/report/bf0aa162-7a23-4656-8638-24db77b21221) |
| 31 | Context: AI Joins the Industrial Attack Workflow | recordedfuture.com | 2026-11-20 | [Open](https://ti-mindmap-hub.com/report/df858f93-ed57-426b-9e3e-905f5ca3deca) |
| 32 | ARTEX in the Tenant: How an Agentic Offensive Framework Abused an Entra Application to Mint Disposable Accounts | abnormal.ai | 2026-11-22 | [Open](https://ti-mindmap-hub.com/report/c03bb9a4-3ca2-4c50-a21b-1b990e022ce3) |
| 33 | AI AGENTIC PENTEST FRAMEWORKS IN THE WILD | theravenfile.com | 2026-11-22 | [Open](https://ti-mindmap-hub.com/report/debbbbe3-5773-4989-a1e5-0dfbfb30aa93) |
| 34 | Agentic Attacks: In The Wild | wiz.io | 2026-11-23 | [Open](https://ti-mindmap-hub.com/report/b28fd9e2-6e8d-4f83-800d-af6713a1739a) |
| 35 | What defenders need to know about ARTEX, the agentic AI framework threat actors abuse | microsoft.com | 2026-11-25 | [Open](https://ti-mindmap-hub.com/report/4978f9cd-a7b1-43c8-b811-eed7841371b9) |
| 36 | Context: Use of AI Agents in Automated Compromise Campaigns | acn.gov.it | 2026-11-23 | [Open](https://ti-mindmap-hub.com/report/2d5c166d-6048-46e3-8634-30fbf3301ce1) |
| 37 | Context: Recent Trends and Tactics of Agentic AI Attacks | unit42.paloaltonetworks.com | 2026-11-24 | [Open](https://ti-mindmap-hub.com/report/61faedad-ec72-4577-82b9-88bea553fd46) |
| 38 | Inside Agentic Offensive Frameworks: Intent IDs | wiz.io | 2026-11-25 | [Open](https://ti-mindmap-hub.com/report/8cd44d25-046c-4fab-8659-39165c11fbea) |
| 39 | The Agent That Robbed Itself: an AI-Driven Hugging Face Malware Campaign Leaks Its Own Operator | research.jfrog.com | 2026-11-28 | [Open](https://ti-mindmap-hub.com/report/2f06e7aa-0549-41ef-82fd-07b01f28a22c) |
| 40 | Access granted: Backstage at an ARTEX financial campaign | sophos.com | 2026-12-02 | [Open](https://ti-mindmap-hub.com/report/5d032037-19c7-4a03-ab9c-b0be51eebcab) |
| 41 | Detecting ARTEX: Hunt the Behavior, Not the Tool | threatlabs.netskope.com | 2026-12-01 | [Open](https://ti-mindmap-hub.com/report/a12f776d-83fd-4939-955f-a82fc65ed5f2) |

## 11. Pivot in TI Mindmap HUB

- **Companion analysis:** [Storm-0940 ConnectWise M365 Compromise](https://ti-mindmap-hub.com/analytics/storm-0940-artex-connectwise-cloud-compromise)
- **Mindmaps:** open any row in the Sources table.
- **Platform:** [IoC Search](https://ti-mindmap-hub.com/ioc-search) · [CVE Search](https://ti-mindmap-hub.com/cve-search) · [STIX 2.1 bundles](https://ti-mindmap-hub.com/stix-bundles) · [MCP integration](https://ti-mindmap-hub.com/mcp-integration)

---

## Methodology & Changelog

- **Method:** cross-source synthesis of 41 primary reports (2026-01-01 to 2026-12-04) via TI Mindmap HUB MCP (21 duplicate, secondary, or ConnectWise-scoped reports excluded).
- **2026-12-04:** added [#38]–[#41]: Wiz PostgreSQL `BIGSERIAL` Intent IDs (`artex-i37257`, `i808807`), JFrog Hugging Face malware (`hfusr5488184`, `vip.aipro[.]love`), Sophos 103-target financial campaign (`85.202.161[.]25`, `45.249.89[.]172`, `AdaptixC2` `msdtc.exe`), Netskope/DIVD forensics (`artex.ops@divd[.]nl`, `artex-i13033`, 990 scripts/26h).
- **2026-11-27:** added [#32]–[#37]: Abnormal AI (`AntiFox`/ARTEX Entra abuse), TheRavenFile (>3,800 ARTEX hosts), Wiz (`ARTEX-Harvester`, `ld.so.preload` rootkit), Microsoft (`Onyx`/`Pearl Sleet`, `Crystal`/`Salt Typhoon`, `ARTEX Pro`), CSIRT Italia (`BL01/261123`), Unit 42 (1.4 s gap).
- **2026-11-21:** added [#26]–[#31]: CrowdStrike (`/.claude/CLAUDE.md`), Spectrum (1,825 consoles, 47 variants), Intrinsec (`Crafty Falcon`), Netskope (`PHP2Shell`), Miggo (BOLA), Recorded Future (2,978 servers).
- **2026-11-16:** added [#21]–[#25]: FBI `FLASH-20261113-001`, Talos (>2,500 C2s), Amazon MadPot (`CVE-2025-3248`, `CVE-2026-28797`), Eye Security (`artex[.]lol`), Cloudflare.
- **2026-11-13:** first publication.

*This report is derived from public sources for defensive purposes, as is, without warranty.*
