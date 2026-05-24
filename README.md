# Awesome OpenGraphHound [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of BloodHound OpenGraph collectors, libraries, and tools that extend BloodHound's attack path mapping capabilities beyond Active Directory.

[BloodHound CE](https://github.com/SpecterOps/BloodHound) introduced the **OpenGraph** feature, allowing anyone to ingest arbitrary graph data and query it alongside traditional AD/Azure objects. This list tracks the growing ecosystem of community-built collectors.

---

## Contents

- [Collectors](#collectors)
  - [Windows & Active Directory](#windows--active-directory)
  - [Network & Infrastructure](#network--infrastructure)
  - [Cloud & SaaS](#cloud--saas)
  - [Linux & SSH](#linux--ssh)
  - [DevOps & Automation](#devops--automation)
  - [Credentials & Secrets](#credentials--secrets)
- [Blue Team & Deception](#blue-team--deception)
- [Developer Tools](#developer-tools)

---

## Collectors

### Windows & Active Directory

| Tool | Description |
|------|-------------|
| [ShareHound](https://github.com/p0dalirius/ShareHound) | Maps access rights of network shares into BloodHound OpenGraphs. Enumerates SMB share permissions across the domain and surfaces attack paths via misconfigured ACLs. |
| [ConfigManBearPig](https://github.com/SpecterOps/ConfigManBearPig) | PowerShell collector by SpecterOps for adding SCCM / Microsoft Endpoint Configuration Manager attack paths to BloodHound via OpenGraph. |
| [MSSQLHound](https://github.com/SpecterOps/MSSQLHound) | Go (formerly PowerShell) collector by SpecterOps that maps MSSQL attack paths — linked-server chains, database permissions, and SQL-based lateral movement — into BloodHound via OpenGraph. |
| [TaskHound](https://github.com/1r0BIT/TaskHound) | Enumerates privileged scheduled tasks on remote Windows systems and exposes them as BloodHound attack edges, revealing paths to high-value accounts via task execution. |
| [ProfileHound](https://github.com/m4lwhere/profilehound) | BloodHound OpenGraph collector for user profiles stored on domain machines. Helps red teamers make informed decisions about targeting machines where high-value profiles are actively loaded. |
| [ManagerOfHound](https://github.com/martinsohn/ManagerOfHound) | Collects manager-subordinate relationships from AD and exports them as custom `ManagerOf` edges. Surfaces hidden privilege escalation paths in organisations where managers can reset subordinate passwords via self-service portals. |
| [ADAttributeHound](https://github.com/martinsohn/ADAttributeHound) | OpenGraph extension that exports arbitrary Active Directory custom attributes as BloodHound node properties, allowing organisations to enrich the graph with domain-specific metadata. |
| [PrivHound](https://github.com/dazzyddos/PrivHound) | BloodHound OpenGraph collector that models Windows local privilege escalation vectors (weak service permissions, unquoted paths, token abuse, etc.) as interconnected attack paths. |
| [WinSSHound](https://github.com/1r0BIT/WinSSHound) | Maps lateral movement paths through misconfigured SSH services in Active Directory environments. Discovers Windows OpenSSH misconfigurations, authorized keys, and known hosts. |

### Network & Infrastructure

| Tool | Description |
|------|-------------|
| [NetworkHound](https://github.com/MorDavid/NetworkHound) | Advanced AD network topology analyzer with SMB validation and multiple auth methods (password/NTLM/Kerberos). Discovers hosts, subnets, and assets and exports them as BloodHound-compatible OpenGraph JSON. |
| [DataHound — nmap](https://github.com/toneillcodes/DataHound/tree/main/examples/collection/nmap) | Nmap collector example for the DataHound pipeline engine. Parses nmap XML output and injects hosts, ports, and services into BloodHound as an OpenGraph dataset. |
| [TailscaleHound](https://specterops.io/blog/2026/05/21/tailscalehound/) | OpenGraph collector by SpecterOps that transforms Tailscale VPN infrastructure into BloodHound graph data. Maps ~39 node types and 64 relationship types — devices, users, ACLs, SSH rules, subnet routes, and hybrid Azure identities — enabling queries like *"which users can reach this internal service?"*. |

### Cloud & SaaS

| Tool | Description |
|------|-------------|
| [GitHound](https://github.com/SpecterOps/GitHound) | BloodHound OpenGraph collector by SpecterOps for GitHub organisations. Models orgs, users, teams, repositories, branches, and role assignments as a navigable attack-path graph — ideal for access audits, compliance checks, and incident response. |
| [SalesforceHound (SFHound)](https://kaibersec.com/blog/salesforcehound) | Maps Salesforce attack paths in BloodHound by collecting profiles, roles, permission sets, and object-level access. Identifies paths to sensitive records or admin-level Salesforce access. |
| [AIHound](https://github.com/netwrix/AIHound) | Credential scanner for popular desktop AI platforms. Discovers credentials and tokens stored by AI assistants and models the resulting exposure as BloodHound attack edges. |

### Linux & SSH

| Tool | Description |
|------|-------------|
| [GoLinHound](https://github.com/RantaSec/golinhound) | Go-based BloodHound collector that discovers Linux and SSH attack paths. Enumerates local users, groups, sudo rules, SSH authorized keys, and running services. Outputs OpenGraph JSON and integrates with existing SharpHound and AzureHound data. |

### DevOps & Automation

| Tool | Description |
|------|-------------|
| [AnsibleHound](https://github.com/TheSleekBoyCompany/AnsibleHound) | Go collector for adding Ansible AWX and Ansible Tower attack paths to BloodHound via OpenGraph. Maps inventories, playbooks, credentials, and role assignments to expose automation-based lateral movement paths. |

### Credentials & Secrets

| Tool | Description |
|------|-------------|
| [PowerDPAPI](https://github.com/toneillcodes/PowerDPAPI) | Offensive toolkit and BloodHound graph creator for DPAPI blobs and master key files. Decrypts DPAPI-protected credentials and feeds the results into BloodHound to map credential-based attack paths. |

---

## Blue Team & Deception

| Tool | Description |
|------|-------------|
| [F4keH0und](https://github.com/DEF-CON-Group-420/F4keH0und) | Deception implementation driven by BloodHound data analysis. Generates convincing fake OpenGraph nodes and edges to plant honeypot paths, luring attackers and triggering alerts on reconnaissance activity. |

---

## Developer Tools

| Tool | Description |
|------|-------------|
| [ScrappyDoo](https://github.com/c0rdyc3ps/ScrappyDoo) | OpenGraph-compatible JSON generator for BloodHound. Scrapes arbitrary data sources and outputs valid OpenGraph JSON, lowering the barrier to building custom collectors. |
| [gopengraph](https://github.com/TheManticoreProject/gopengraph) | Go library to create BloodHound OpenGraphs easily. Provides typed structs, builders, and HTTP helpers so developers can write custom collectors without dealing with raw JSON or API internals. |
| [DataHound](https://github.com/toneillcodes/DataHound) | Advanced data pipeline engine for the BloodHound OpenGraph framework. Handles collection, transformation, and ingestion of arbitrary data sources at scale. |

---

## Contributing

PRs welcome! Please follow the format above — one row per tool with a concise description focused on what data is collected and what attack paths it surfaces.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
# awesome-opengraphHound
# awesome-opengraphHound
# awesome-opengraphHound
