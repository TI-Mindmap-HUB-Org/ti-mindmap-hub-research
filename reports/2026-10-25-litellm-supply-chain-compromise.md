---
title: "LiteLLM 1.107.0 Poisoned on PyPI and Docker to Steal Cloud and AI Credentials"
date: "2026-10-25"
updated: "2026-11-12"
severity: "CRITICAL"
confidence: "HIGH"
classification: "TLP:CLEAR"
description: "Trojanized LiteLLM 1.107.0 ran a credential stealer on every Python start. Who is exposed, how to check without triggering it, and what to rotate."
tags:
  - litellm
  - supply-chain
  - pypi
  - docker
  - github-actions
  - credential-theft
  - python-startup-hooks
  - llmjacking
  - ai-infrastructure
sources_count: 13
core_reports_count: 8
context_reports_count: 5
research_window_start: "2026-07-25"
research_window_end: "2026-11-12"
audience: ["soc", "cert", "ciso"]
author: "TI Mindmap HUB"
---

# LiteLLM 1.107.0 Poisoned on PyPI and Docker to Steal Cloud and AI Credentials

> **Bottom line:** On 2026-10-21 attackers published a trojanized LiteLLM 1.107.0 to PyPI and Docker that stole cloud, AI-provider, SSH and browser credentials every time Python started, even without importing LiteLLM. Stolen AWS credentials were used within hours. Any host, CI runner or container that installed it is compromised: rebuild it and rotate every secret it could reach.
>
> **Period covered:** 2026-07-25 to 2026-11-12 · **Overall confidence:** High · **Sources:** 13 (13 primary, 0 secondary)

## Key Judgments

1. Environments that installed 1.107.0 or pulled the affected images are almost certainly compromised, not just vulnerable: the stealer ran at interpreter start and uploaded encrypted archives to `www.litellm[.]dev`. *(Confidence: High; [#1][#3][#4][#5][#7][#8])*
2. Stolen credentials were used in the wild: about 4.5 hours after exfiltration the actor validated AWS role credentials from CI runners and Kubernetes nodes and enumerated Bedrock models, consistent with LLMJacking. *(Confidence: High; [#3])*
3. Downgrading or uninstalling does not clean a host: the startup files sit in the `site-packages` root, outside the LiteLLM package folder. *(Confidence: High; [#2][#3][#4][#7])*
4. The attacker had repository access at least 11 days earlier (2026-10-10), so stolen CI secrets from that period are very likely also exposed. *(Confidence: High; [#1])*
5. The operator is unattributed; a link to the March TeamPCP LiteLLM compromise is unlikely on current evidence. *(Confidence: Moderate; [#3][#6])*

Severity is CRITICAL: confirmed compromise in the wild of a widely deployed AI gateway package (about 49,000 downloads), with stolen credentials used against victims' clouds.

## Am I Affected?

Do not start `python` or `pip` on a suspect host to check: that runs the implant. Inspect the filesystem instead.

| Check | How to verify | If yes |
|---|---|---|
| 1.107.0 installed in any environment | `find / -type d -name "litellm-1.107.0.dist-info" 2>/dev/null` | Actions 1 to 3 |
| Startup implant present | `find / -name "cook.pth" -path "*site-packages*" 2>/dev/null`, then hash `cook.py` and `sitecustomize.py` against section 8 | Actions 1 to 3 |
| Affected image pulled or running | `docker images --digests` and compare with section 8; registry pull logs for `v1.107.0`, `latest`, `main-latest`, `main-stable` on 2026-10-21 | Action 1, rebuild by digest |
| Network contact with the collector | Proxy/DNS logs for `litellm[.]dev` from 2026-10-21 | Action 2 |
| Stolen AWS credentials used | CloudTrail `GetCallerIdentity`, `ListFoundationModels` from `168.100.8[.]57` or `165.227.201[.]8` | Action 2, cloud incident |
| You run a LiteLLM Proxy with stored provider keys | The stealer read up to 500 rows of `LiteLLM_CredentialsTable` | Action 3 for every upstream key |

## Priority Actions

| When | Action | Owner |
|---|---|---|
| Now (24h) | 1. Isolate affected hosts and runners; preserve disk, CI logs and cloud audit logs; rebuild from clean images pinned by digest (1.106.2 is the reported last clean release) | IT Ops / CERT |
| Now (24h) | 2. Hunt the collector domain, the GitHub dead drop and the AWS IPs from 2026-10-10 (section 7) | SOC |
| Now (24h) | 3. From a clean machine, rotate everything reachable: cloud keys and roles, AI-provider keys, LiteLLM DB and virtual keys, SSH/GPG keys, GitHub tokens, browser sessions | IAM / Dev leads |
| 7 days | 4. Set spending caps and alerts on Bedrock, Azure OpenAI and Vertex AI; review model-access logs for LLMJacking | Cloud / FinOps |
| 30 days | 5. Pin Python dependencies by hash and images by digest, add a release-approval control that one stolen account cannot satisfy, and keep secrets out of AI gateway logs | CISO / AppSec |

## Briefing by Role

- **CISO / leadership:** The direct financial risk is LLMJacking: other campaigns ran up more than $100,000 per day on stolen AI keys [#12][#13]. Fund dependency pinning and secret rotation; assess NIS2 reporting if production was hit.
- **SOC:** Hunt `litellm[.]dev`, the GitHub dead drop and AWS discovery from the two IPs. Match `sitecustomize.py` by hash: the name is legitimate.
- **CERT / Incident Response:** Removing the package does not revoke stolen secrets. The `/tmp/.pc_once_*` marker means an upload completed; its absence clears nothing.

---

## 1. Situation Overview

On 2026-10-21 the attacker used compromised LiteLLM maintainer accounts to push ten commits (08:56 to 10:46 UTC) and run the release workflow. One compromised account started the release and another approved it [#3]. The trojanized 1.107.0 reached PyPI at 11:39 UTC and was quarantined at about 13:20 UTC; container tags were removed at about 13:53 UTC [#3][#6]. Wiz reports about 49,000 downloads, which is not a count of infected hosts [#3].

The package dropped `cook.pth`, `cook.py` and `sitecustomize.py` into `site-packages`, so the collector (internally `privcollect`, PRIVCOLLECT in Microsoft's naming) ran whenever Python started [#3][#4]. It took cloud, AI-provider, SSH, GPG, browser and shell-history secrets, and on LiteLLM Proxy hosts up to 500 stored provider credentials, then sent them encrypted to `www.litellm[.]dev/healthcheck` [#3][#6]. A second path polled a GitHub dead drop for a next-stage domain; no second stage was observed before GitHub removed the repository at about 13:30 UTC [#3].

Socket later showed that the attacker ran secret-stealing GitHub Actions workflows in the upstream repository on 2026-10-10 and 10-12 [#1]. According to the LiteLLM project as relayed by Wiz, the likely initial access was GitHub CLI OAuth tokens of three engineers that had been captured in an internet-exposed internal LiteLLM deployment's logs; how the attacker entered that deployment is not established [#3].

**New since the first edition (2026-10-25):** no new primary reporting on 1.107.0 appeared in the platform through 2026-11-12. This edition adds Wiz details on post-exploitation AWS activity and collector specifics [#3], plus LLMJacking context from Google GTIG and Wiz [#12][#13], including an exploited LiteLLM gateway flaw (CVE-2026-40217) that is separate from this incident.

## 2. Timeline

| Date (UTC) | Event | Source |
|---|---|---|
| 2026-10-10 22:11 | First secret-stealing workflow commit (`cache.yml`) on a temporary branch | [#1] |
| 2026-10-12 | Second workflow run, six jobs across several environment scopes | [#1] |
| 2026-10-21 08:56-10:46 | Ten attacker commits add the implant and set version 1.107.0 | [#3] |
| 2026-10-21 11:39 | Malicious 1.107.0 published on PyPI | [#3][#6] |
| 2026-10-21 11:46 | Container exposure begins | [#5] |
| 2026-10-21 12:47 / 13:20 | PyPI exposure end (Aikido) / quarantine (Wiz, Datadog) | [#3][#5][#6] |
| 2026-10-21 13:30 | GitHub removes the dead-drop repository | [#3] |
| 2026-10-21 13:53 / 14:20 | Container tags removed (Wiz, Datadog) / exposure end (Aikido) | [#3][#5][#6] |
| 2026-10-21 16:20-17:01 | Stolen AWS role credentials validated; Bedrock and IAM discovery | [#3] |
| 2026-10-24 | Socket publishes the 2026-10-10/12 workflow evidence | [#1] |

## 3. Attack Flow

```mermaid
flowchart TD
    A["1. Initial access<br/>maintainer GitHub OAuth tokens T1078"] --> B["2. CI secret theft<br/>temp-branch workflows T1552"]
    A --> C["3. Release tampering<br/>lookalike source, 1.107.0 T1195.001"]
    C --> D["4. Distribution<br/>PyPI wheels and Docker tags"]
    D --> E["5. Execution at Python start<br/>.pth and sitecustomize T1546"]
    E --> F["6. Credential collection<br/>cloud, AI, SSH, browser T1552"]
    F --> G["7. Exfiltration<br/>encrypted POST to litellm.dev T1041"]
    E --> H["Dormant loader<br/>GitHub dead drop T1102.001"]
    G --> I["8. Cloud abuse<br/>AWS and Bedrock discovery T1087.004"]
```

## 4. Technical Analysis

### 4.1 Upstream access and release tampering

Socket found two unsigned commits that created `.github/workflows/cache.yml` under the subject `ci: bump cache config`, run from branches `ci-tmp-a351cc` and `ci-tmp-4d8517` that were then deleted [#1]. The first run lasted about four seconds; the second expanded to six jobs and several environment scopes [#1]. What the harvested secrets were later used for is not documented.

The October 21 build came from `Berri-AI/litellm` (hyphenated lookalike of `BerriAI/litellm`), revision `20535d8fa11f786a6c24df7488a0e449ed5f09ad`, workflow run `39587059944` [#8]. Commits used the author `ckdi82fkoos@proton[.]me`, added `data = "cook"` to `pyproject.toml` so the implant entered every wheel, and a final unsigned commit added `COPY cook ./cook` to the Dockerfiles [#3][#7]. The public source tag did not contain the packaging change, and wheel manifests looked valid: provenance alone did not reveal the tampering [#7][#8].

### 4.2 Execution and credential collection

`cook.pth` imports `cook` at interpreter start; `cook.py` Base64-decodes and zlib-decompresses the collector, which sets `PRIVCOLLECT_ACTIVE=1` and writes a run-once marker [#3][#4]. `sitecustomize.py` gives a second startup path. Wiz describes the dual `.pth` plus `sitecustomize.py` technique as the first documented in the wild [#3].

Targets: AWS files, environment and EC2/ECS metadata; GCP service-account keys; Azure CLI token caches; SSH and GPG keys; shell history; OpenAI, Anthropic, Cohere and other AI keys; Chrome, Firefox, Edge and Safari credentials and cookies; and `SELECT * FROM "LiteLLM_CredentialsTable" LIMIT 500` on LiteLLM Proxy databases [#3]. Data was encrypted with AES-256-CBC, the key wrapped with RSA-4096, and posted with header `X-Token: XWiA8gZNa7NcX2XRoAEb` and an Internet Explorer 7 user agent [#3][#6].

Wiz notes signs of LLM-assisted development (verbose names, broad exception handling, untested platform paths); the Windows path was unreliable because `/tmp/` usually does not exist there [#3]. The Windows wheel is still malicious.

### 4.3 Loader and post-exploitation

On Linux and macOS, `sitecustomize.py` fetched `letters9813/pythonclient-test/main/domain.txt` from GitHub and, if it held a domain, would download and run `http://{domain}/codepy` [#3]. No operational second-stage domain was observed [#3].

Between 16:20 and 17:01 UTC on 2026-10-21, `168.100.8[.]57` and `165.227.201[.]8` validated stolen AWS instance-role credentials (`sts:GetCallerIdentity`), then called `bedrock:ListFoundationModels`; in fewer environments they enumerated IAM roles, users and keys and called `ListAccounts` and `DescribeTrails` [#3]. That sequence matches LLMJacking reconnaissance described in separate campaigns [#12][#13].

## 5. Cross-Source Assessment

### 5.1 Where sources converge

- All eight core sources agree on the version, the three startup files, the collector domain and the credential scope [#1] to [#8].
- Six sources report the same seven wheel hashes; Wiz, Microsoft and Socket agree on the six startup-file hashes [#2][#3][#4][#5][#6][#7][#8].
- Both Wiz and Datadog name 1.106.2 as the last clean release [#3][#6].

### 5.2 Where sources diverge

| Claim | Source A | Source B | Our assessment |
|---|---|---|---|
| PyPI exposure end | Aikido: 12:47 UTC [#5] | Wiz, Datadog: quarantine 13:20 UTC [#3][#6] | Hunt to 13:20 and beyond for caches and mirrors |
| Container exposure end | Wiz, Datadog: 13:53 UTC [#3][#6] | Aikido: 14:20 UTC [#5] | Use 14:20 and check cached digests |
| Exfiltration scheme | HTTP: Microsoft, Socket, SafeDep, Aikido, OSM [#2][#4][#5][#7][#8] | HTTPS in Wiz/Datadog IoC extraction [#3][#6] | Search both; the code most likely used HTTP |
| Startup-file hashes | Corroborated values [#3][#4][#8] | Two SafeDep strings differ [#7] | SafeDep values excluded |
| Link to March TeamPCP LiteLLM incident | Same target and goals | Datadog finds no established connection [#6] | Unlikely; keep separate |
| CVE-2026-40217 | Google: `/key/regenerate` user-ID rebind to `PROXY_ADMIN`, exploited [#12] | NVD record in platform: RCE via `/guardrails/test_custom_code`, CVSS 8.8 | Description conflict; patch LiteLLM gateways either way; not part of 1.107.0 |

### 5.3 Intelligence gaps

- How the attacker entered the internal LiteLLM deployment whose logs held the OAuth tokens [#3].
- Whether the 2026-10-10/12 CI secrets enabled the release, or were a separate harvest [#1].
- The number of hosts that actually executed the collector and uploaded data.
- Whether stolen AI keys from this incident entered LLM resale pools; no source links them yet [#12][#13].

## 6. Attribution

- **Reported:** no vendor attributes the October 21 operator [#3][#4][#6].
- **Not attributed by association:** the March 2026 LiteLLM compromise (1.82.7/1.82.8) was attributed to TeamPCP in earlier reporting outside this window; no retrieved source ties October to that actor [#6].
- **Assessed by TI Mindmap HUB:** unattributed. The goal (cloud and AI credentials, Bedrock enumeration within hours) is consistent with financially motivated LLMJacking actors, but that is a motive pattern, not an attribution [#3][#12][#13].

## 7. Detection & Hunting

### 7.1 Retrospective hunt window

- **Publisher-side and CI:** from 2026-10-10 (first workflow) to today [#1].
- **Consumers:** from 2026-10-21 11:39 UTC to today, wherever 1.107.0 wheels, cached images or copied virtual environments may still exist [#3][#5].
- **Cloud accounts:** from 2026-10-21 for use of any credential reachable from affected hosts.

### 7.2 Detection rules

```yaml
title: LiteLLM 1.107.0 Startup Implant Written to site-packages
id: 8d2f4a71-3b6c-4e19-a5d0-7c9e1b2f6a38
status: experimental
description: Detects creation of the cook.pth / cook.py startup files used by the trojanized LiteLLM 1.107.0 package.
references:
  - https://ti-mindmap-hub.com/report/2d870f8d-b7c0-4fec-83ea-33795a860065
  - https://ti-mindmap-hub.com/report/6e5966c9-098a-48f3-842e-b6aa57788fa8
logsource:
  category: file_event
detection:
  selection_name:
    TargetFilename|endswith:
      - '/site-packages/cook.pth'
      - '/site-packages/cook.py'
      - '\site-packages\cook.pth'
      - '\site-packages\cook.py'
  selection_marker:
    TargetFilename|startswith: '/tmp/.pc_once_'
  condition: 1 of selection_*
falsepositives:
  - Unlikely; cook.pth is not a common package file
level: critical
tags:
  - attack.persistence
  - attack.t1546
  - attack.initial-access
  - attack.t1195.001
```

Microsoft Defender XDR (KQL), implant files and collector traffic:

```kql
let hashes = dynamic(["7f191632e7320705d154b85204f1ae546b543acbd7e8861229b76f5042b92bdb",
  "84dc8c82c0a4a4a62552ef826b49fcc86d1a5c4a5d0f2c06665723f93d129d7d",
  "9dd0a3926f96a37eb86cf1ee2310d9be93139cc4ebef3ef9e2efe9531390be25",
  "03ac2a8b752605d1d7710979c17ff18b03dd978203ba23ba97fd8ce3d6f897ea",
  "34bef04fe88ac9d0aae0475630b1738681d15b94f233ac8aa46eacf5968305fa",
  "b6122440d0d9cb1eb1ade9933f49214da8c31288de7710c076c2680dfa528465"]);
union
  (DeviceFileEvents | where Timestamp > datetime(2026-10-21) | where SHA256 in (hashes) or FileName in ("cook.pth","cook.py")),
  (DeviceNetworkEvents | where Timestamp > datetime(2026-10-21)
     | where RemoteUrl has "litellm.dev" or RemoteUrl has "letters9813/pythonclient-test")
| project Timestamp, DeviceName, ActionType, FileName, FolderPath, RemoteUrl, InitiatingProcessCommandLine
```

Microsoft Sentinel (KQL), AWS use of stolen credentials:

```kql
AWSCloudTrail
| where TimeGenerated > datetime(2026-10-21)
| where SourceIpAddress in ("168.100.8.57","165.227.201.8")
    or (EventName in ("GetCallerIdentity","ListFoundationModels","InvokeModel","Converse")
        and UserIdentityType == "AssumedRole" and SourceIpAddress !startswith "10.")
| summarize Events=count(), Names=make_set(EventName, 20), First=min(TimeGenerated)
    by SourceIpAddress, UserIdentityArn
| order by First asc
```

GitHub audit log hunt (publishers and forks): short-lived `ci-tmp-*` branches, workflow files created and deleted within minutes, and releases where the initiator and approver both belong to accounts with recently used CLI tokens [#1][#3].

### 7.3 Detection limitations

- `sitecustomize.py` is a legitimate Python feature: match by hash or content, not name [#4][#7].
- Short-lived containers and CI jobs may have run the collector and gone before EDR saw anything; rely on registry pull logs and egress logs.
- The second stage was never observed, so there is no detection for what it would have done [#3].
- AWS IPs are time-bound; the actor can switch infrastructure, so prefer behavior (role credentials used from outside your network, then Bedrock enumeration).

## 8. Indicators of Compromise

> Network indicators are defanged. All values come from the cited sources; machine-readable versions are available as STIX 2.1 bundles in TI Mindmap HUB. Shared services (GitHub, webhook.site) are listed only with the exact malicious path.

**Network**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| Domain | `litellm[.]dev`, `www.litellm[.]dev` | Collector and operator panel (lookalike; legitimate project domain is different) | High | [#2][#3][#4][#5][#6][#7][#8] |
| URL | `hxxp://www.litellm[.]dev/healthcheck` | Exfiltration endpoint (HTTP in most sources) | High | [#2][#4][#5][#7][#8] |
| URL | `hxxps://www.litellm[.]dev/healthcheck` | HTTPS variant in Wiz/Datadog extraction | Moderate | [#3][#6] |
| URL | `hxxps://raw.githubusercontent[.]com/letters9813/pythonclient-test/main/domain.txt` | Loader dead drop; context needed (GitHub is legitimate) | High | [#3][#4] |
| URL | `hxxps://webhook[.]site/65a42464-3cfa-4b02-a18c-17a6d7b86f37` | 2026-10-10 CI secret-theft workflow; context needed | High | [#1] |
| URL | `hxxps://webhook[.]site/4da03473-a3e7-4dc2-a087-9c564b4208e1` | 2026-10-12 CI secret-theft workflow; context needed | High | [#1] |
| IPv4 | `168.100.8[.]57` | Stolen AWS credential validation, 2026-10-21 16:20-17:01 | High | [#3] |
| IPv4 | `165.227.201[.]8` | Stolen AWS credential use and discovery, same window | High | [#3] |
| Email | `ckdi82fkoos@proton[.]me` | Attacker commit author; not a verified identity | Moderate | [#3] |
| HTTP header | `X-Token: XWiA8gZNa7NcX2XRoAEb` | Hardcoded in collector uploads | High | [#3] |

**Malicious wheels (SHA-256)**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| SHA-256 | `7598727f209d717041db37f7dca271d3a7d328a279890e0e1d55375729aeb86d` | 1.107.0 macOS x86-64 wheel | High | [#2][#3][#4][#5][#6][#7][#8] |
| SHA-256 | `0aaf7ba346d41ef2f40390436738b001180d5a1c03aa093f121078a9969d9a1a` | 1.107.0 macOS ARM64 wheel | High | [#3][#4][#5][#6][#7][#8] |
| SHA-256 | `668169d35b87bf51324080390b1b1c5ab12bd335cfe5f1a99e3689abd5e02ae6` | 1.107.0 manylinux 2.28 ARM64 wheel | High | [#3][#4][#5][#6][#7][#8] |
| SHA-256 | `462d0c9f67ca522d9e0e4acd245e90b36ce0d5353604a66bb7c43a1ec4a6fcf7` | 1.107.0 manylinux 2.28 x86-64 wheel | High | [#3][#4][#5][#6][#7][#8] |
| SHA-256 | `c2e32d0ce2548aa662c18bf5001911a79fe5b30cf8357132275add02fdcde054` | 1.107.0 musllinux 1.2 ARM64 wheel | High | [#3][#4][#5][#6][#7][#8] |
| SHA-256 | `1bbce8caa94f01c0aaa0b7ddae51553a8a32e1ce53d96d44fe583272aff7ad00` | 1.107.0 musllinux 1.2 x86-64 wheel | High | [#3][#4][#5][#6][#7][#8] |
| SHA-256 | `12d4ccc5c6f8d35cf4f2cf233b7f3e418e863e657d81ff5f5fc9e210005b9484` | 1.107.0 Windows AMD64 wheel | High | [#3][#4][#5][#6][#7][#8] |

**Startup components and collectors (SHA-256)**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| SHA-256 | `7f191632e7320705d154b85204f1ae546b543acbd7e8861229b76f5042b92bdb` | Unix `cook.pth` | High | [#2][#3][#4][#5][#8] |
| SHA-256 | `84dc8c82c0a4a4a62552ef826b49fcc86d1a5c4a5d0f2c06665723f93d129d7d` | Windows `cook.pth` | High | [#3][#4][#8] |
| SHA-256 | `9dd0a3926f96a37eb86cf1ee2310d9be93139cc4ebef3ef9e2efe9531390be25` | Unix `cook.py` | High | [#2][#3][#4][#5][#8] |
| SHA-256 | `03ac2a8b752605d1d7710979c17ff18b03dd978203ba23ba97fd8ce3d6f897ea` | Windows `cook.py` | High | [#3][#4][#8] |
| SHA-256 | `34bef04fe88ac9d0aae0475630b1738681d15b94f233ac8aa46eacf5968305fa` | Unix `sitecustomize.py` | High | [#3][#4][#8] |
| SHA-256 | `b6122440d0d9cb1eb1ade9933f49214da8c31288de7710c076c2680dfa528465` | Windows `sitecustomize.py` | High | [#3][#4][#8] |
| SHA-256 | `20a59e5a285799e7cf7fa16cfba1c1414f1e84a8459e14207cfd4e998c2cd24b` | Collector decoded from `sitecustomize.py` | Moderate | [#2] |
| SHA-256 | `6ea3d8ef6cf73a72d8df24f663b7a31ce67494eeb9b0d707b93484e66675d2df` | Collector decoded from `cook.py` | Moderate | [#2] |

**Container digests (prefix with `sha256:` when querying)**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| SHA-256 | `1bbcb1443bc962e45f5aad53fe3d2c30600e0379715fb6c664cdd3ac126c339e` | Multi-platform index | High | [#6][#8] |
| SHA-256 | `bd1aeee419ea36da9aa2b657288da4101887be468f020ac63d22ba6ed84a3ea5` | Standard AMD64 manifest | High | [#3][#8] |
| SHA-256 | `56b74573eed6e4aafe4b50603dbe7853e0345f188c8e44a09f1098caf1f4bcdf` | Standard ARM64 manifest | High | [#3][#8] |
| SHA-256 | `24581ddc30767f16ecb69d2b0517556f2cd7dea56971adb42a3d1beb97d69523` | Database AMD64 variant | High | [#3] |
| SHA-256 | `827dd893c74cf621a860a66a3a447a5c732533f087589ce905573e285c0a239c` | Database ARM64 variant | High | [#3] |
| SHA-256 | `645a67d810628252d63df85dcc8824c58bcc77cf8383f4d3e6321f0ccc3ce9e4` | Non-root AMD64 variant | High | [#3] |
| SHA-256 | `f75c8edae59b72b1ebfd617295833f465c85bb2fab9c1d60f21b496db86cb8da` | Non-root ARM64 variant | High | [#3] |

**Host and repository artifacts**

| Type | Indicator | Context | Confidence | Source |
|---|---|---|---|---|
| File | `cook.pth`, `cook.py`, `sitecustomize.py` | In the `site-packages` root; confirm by hash | High | [#3][#4][#7] |
| File | `/tmp/.pc_once_72129118c59f5636c0bb` | Written after a successful upload; absence inconclusive | High | [#3][#4][#7][#8] |
| File | `/tmp/remote_code_loader.lock` | Loader coordination | Moderate | [#4][#7] |
| File | `/tmp/c.env`, `/tmp/c.b64` | Staging in the 2026-10-10/12 CI workflows | High | [#1] |
| Env var | `PRIVCOLLECT_ACTIVE=1` | Set by the collector | High | [#3] |
| Workflow | `.github/workflows/cache.yml` on branches `ci-tmp-a351cc`, `ci-tmp-4d8517` | Secret-theft workflow, branches deleted after run | High | [#1] |
| Repository | `Berri-AI/litellm` | Lookalike of `BerriAI/litellm`, build source | High | [#3][#8] |
| Git commit | `20535d8fa11f786a6c24df7488a0e449ed5f09ad` | Malicious source revision | High | [#3][#8] |
| Git commit | `b69bc36fd4e23b23ea09f4ce63a92b07258f5044`, `1a6e3c1e41f1b5c8eeaeeb2ae94bcd95390fa891` | 2026-10-10 and 10-12 workflow commits | High | [#1] |

Affected references: `litellm==1.107.0`, `ghcr.io/berriai/litellm:v1.107.0`, `litellm/litellm:1.107.0`, and floating tags `latest`, `main-latest`, `main-stable` as resolved on 2026-10-21 [#3][#5]. Two SafeDep startup-hash strings that differ from the corroborated values are deliberately left out [#7].

## 9. MITRE ATT&CK

| Tactic | Technique | Evidence | Source |
|---|---|---|---|
| Initial Access | T1078 Valid Accounts | Maintainer GitHub OAuth tokens used to run and approve the release | [#3] |
| Initial Access | T1195.001 Compromise Software Dependencies and Development Tools | Trojanized PyPI wheels and images | [#3][#4][#8] |
| Execution | T1059.006 Python | Decoded Python collector and loader | [#4][#7] |
| Persistence | T1546 Event Triggered Execution | `.pth` and `sitecustomize.py` run at interpreter start | [#3][#4] |
| Defense Evasion | T1027 / T1140 Obfuscated Files, Deobfuscate | Base64 and zlib-wrapped payload | [#4][#7] |
| Credential Access | T1552.001 Credentials In Files | Cloud, AI and developer config files | [#3][#4] |
| Credential Access | T1552.004 Private Keys / T1555.003 Web Browsers | SSH, GPG keys and browser stores | [#3] |
| Credential Access | T1552.005 Cloud Instance Metadata API | EC2/ECS metadata targeted | [#3] |
| Command and Control | T1102.001 Dead Drop Resolver | GitHub `domain.txt` pointer | [#3][#4] |
| Exfiltration | T1041 Exfiltration Over C2 Channel | Encrypted POST to `/healthcheck` | [#3][#4] |
| Discovery | T1087.004 Cloud Account Discovery | IAM and Bedrock enumeration with stolen roles | [#3] |
| Resource Development | T1583.001 Domains | Lookalike `litellm[.]dev` | [#3] |

## 10. Sources

| # | Title | Source | Published | TI Mindmap HUB |
|---|---|---|---|---|
| 1 | New Evidence Shows LiteLLM Secret-Stealing Workflows Ran 11 Days Before Supply Chain Attack | socket.dev (primary) | 2026-10-24 | [Open](https://ti-mindmap-hub.com/report/f0b89b99-9224-4c22-b880-711999445bde) |
| 2 | LiteLLM 1.107.0 PyPI Wheel Contains a Credential Stealer and Persistent Python Backdoor | opensourcemalware.com (primary) | 2026-10-23 | [Open](https://ti-mindmap-hub.com/report/e2fb9659-8658-4f2b-ac60-1a76fd42e7f4) |
| 3 | LiteLLM Compromised, Steals Credentials | wiz.io (primary) | 2026-10-23 | [Open](https://ti-mindmap-hub.com/report/2d870f8d-b7c0-4fec-83ea-33795a860065) |
| 4 | Inside the LiteLLM 1.107.0 supply chain compromise: Credential theft through Python startup hooks | microsoft.com (primary) | 2026-10-23 | [Open](https://ti-mindmap-hub.com/report/6e5966c9-098a-48f3-842e-b6aa57788fa8) |
| 5 | LiteLLM compromised again: infostealer and RAT found in version 1.107.0 | aikido.dev (primary) | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/a126b4cb-e84f-4a1f-a721-c21b0e62e3d3) |
| 6 | LiteLLM supply chain compromise: What you need to know | securitylabs.datadoghq.com (primary) | 2026-10-22 | [Open](https://ti-mindmap-hub.com/report/7fbd660b-afb5-4bef-8be8-c2d2b19c7ea3) |
| 7 | Compromised LiteLLM 1.107.0 on PyPI Installs a Credential Stealer and Backdoor | safedep.io (primary) | 2026-10-21 | [Open](https://ti-mindmap-hub.com/report/d54307f9-b50b-4c94-a546-fa85f2fb963d) |
| 8 | LiteLLM PyPI Package and Docker Images Compromised to Steal Cloud and AI Credentials | socket.dev (primary) | 2026-10-21 | [Open](https://ti-mindmap-hub.com/report/6666ce91-79ca-435f-882a-2b0c915cd4fd) |
| 9 | Context: Off Guard: Breaking LiteLLM from authentication bypass to cloud compromise | wiz.io (primary) | 2026-09-11 | [Open](https://ti-mindmap-hub.com/report/7e847626-e193-4e87-b845-fdc7d26cb683) |
| 10 | Context: Inside 90 days of attacks on AI infrastructure | wiz.io (primary) | 2026-08-27 | [Open](https://ti-mindmap-hub.com/report/fc76d093-c2e4-4085-8334-e2d16f51f2ba) |
| 11 | Context: When AI infrastructure becomes the target: Securing gateways and control points | microsoft.com (primary) | 2026-08-26 | [Open](https://ti-mindmap-hub.com/report/35073ed8-a3bb-40f1-b8a0-209580cbf955) |
| 12 | Context: The Rise of LLMJacking: How Threat Actors Monetize Compromised Cloud and Model Resources | cloud.google.com (primary) | 2026-11-02 | [Open](https://ti-mindmap-hub.com/report/4d37d052-3f26-4d50-ade7-825fa4b92d66) |
| 13 | Context: "Black October" for AI Developer Platforms | wiz.io (primary) | 2026-10-31 | [Open](https://ti-mindmap-hub.com/report/6e201bac-4ceb-4fb0-87b5-77949bdfd447) |

Dates are platform ingestion dates; #4's original URL is dated 2026-10-23.

## 11. Pivot in TI Mindmap HUB

- **Read the sources with their mindmaps:** every row of the Sources table opens the platform report, with its summary, mindmap and extracted entities.
- **Search these indicators across all reports:** [IoC Search](https://ti-mindmap-hub.com/ioc-search) · [CVE Search](https://ti-mindmap-hub.com/cve-search). For example, `litellm[.]dev` returns 15 indicator records across seven reports.
- **Load them into your TIP or SIEM:** [STIX 2.1 bundles](https://ti-mindmap-hub.com/stix-bundles)
- **Ask your AI assistant about this campaign:** [MCP integration](https://ti-mindmap-hub.com/mcp-integration)

---

## Methodology & Changelog

- **Method:** cross-source synthesis of 13 reports collected by TI Mindmap HUB between 2026-07-25 and 2026-11-12, retrieved through the TI Mindmap HUB MCP server (keyword searches on LiteLLM, `litellm.dev` and PRIVCOLLECT; IoC pivots on `litellm[.]dev` and `168.100.8[.]57`; CVE lookup for CVE-2026-40217). Duplicates removed: 1 (a second ingestion of the Wiz Off Guard article, [platform record](https://ti-mindmap-hub.com/report/5b6061e3-6498-42fb-9b71-240366ca6b40)). Excluded: weekly roundups that only mention LiteLLM, and March 2026 TeamPCP reporting on LiteLLM 1.82.7/1.82.8, which is a separate incident outside the window.
- **2026-11-12:** restructured to the current template (bottom line, Key Judgments, Am I Affected with checks that do not start Python, Priority Actions, Mermaid flow, Sigma/KQL). No new primary reporting on 1.107.0 was found. Added Wiz details on post-exploitation AWS and Bedrock activity, the `X-Token` header, `PRIVCOLLECT_ACTIVE` and the `LiteLLM_CredentialsTable` query; added Google GTIG and Wiz "Black October" as LLMJacking context; recorded the CVE-2026-40217 description conflict. Raised overall confidence to High given eight consistent primary sources.
- **2026-10-25:** first publication.

*This report is derived from publicly available sources. It is provided for defensive purposes, as is, without warranty.*
