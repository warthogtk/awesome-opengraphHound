# Awesome OpenGraphHound [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of BloodHound OpenGraph collectors, libraries, and tools that extend BloodHound's attack path mapping capabilities beyond Active Directory.

[BloodHound CE](https://github.com/SpecterOps/BloodHound) introduced the **OpenGraph** feature, allowing anyone to ingest arbitrary graph data and query it alongside traditional AD/Azure objects. This list tracks the growing ecosystem of community-built collectors.

---

## Contents

- [Collectors](#collectors)
  - [Windows & Active Directory](#windows--active-directory)
  - [Identity Providers](#identity-providers)
  - [Cloud & Infrastructure](#cloud--infrastructure)
  - [SaaS & Collaboration](#saas--collaboration)
  - [Linux & SSH](#linux--ssh)
  - [DevOps & Automation](#devops--automation)
  - [Credentials & Secrets](#credentials--secrets)
- [Blue Team & Deception](#blue-team--deception)
- [Developer Tools & Frameworks](#developer-tools--frameworks)

---

## Collectors

### Windows & Active Directory

| Tool | Description |
|------|-------------|
| [ShareHound](https://github.com/p0dalirius/ShareHound) | Maps access rights of network shares into BloodHound OpenGraphs. Enumerates SMB share permissions across the domain and surfaces attack paths via misconfigured ACLs. |
| [ConfigManBearPig](https://github.com/SpecterOps/ConfigManBearPig) | PowerShell collector by SpecterOps for adding SCCM / Microsoft Endpoint Configuration Manager attack paths to BloodHound via OpenGraph. |
| [SCCM_SQL_Collector](https://github.com/G0ldenGunSec/SCCM_SQL_Collector) | PoC script that demonstrates collection of SCCM attack paths directly via SQL queries, viewable in BloodHound with OpenGraph. |
| [MSSQLHound](https://github.com/SpecterOps/MSSQLHound) | Go (formerly PowerShell) collector by SpecterOps that maps MSSQL attack paths — linked-server chains, database permissions, and SQL-based lateral movement — into BloodHound via OpenGraph. |
| [TaskHound](https://github.com/1r0BIT/TaskHound) | Enumerates privileged scheduled tasks on remote Windows systems and exposes them as BloodHound attack edges, revealing paths to high-value accounts via task execution. |
| [ProfileHound](https://github.com/m4lwhere/profilehound) | BloodHound OpenGraph collector for user profiles stored on domain machines. Helps red teamers make informed decisions about targeting machines where high-value profiles are actively loaded. |
| [ManagerOfHound](https://github.com/martinsohn/ManagerOfHound) | Collects manager-subordinate relationships from AD and exports them as custom `ManagerOf` edges. Surfaces hidden privilege escalation paths in organisations where managers can reset subordinate passwords via self-service portals. |
| [ADAttributeHound](https://github.com/martinsohn/ADAttributeHound) | OpenGraph extension that exports arbitrary Active Directory custom attributes as BloodHound node properties, allowing organisations to enrich the graph with domain-specific metadata. |
| [ExchangeHound](https://github.com/FilipPwn/exchangehound) | Defensive BloodHound OpenGraph collector for on-prem Microsoft Exchange. Maps mailbox delegation and Exchange privilege relationships to help blue teams identify abuse paths and permission risks. |
| [PrivHound](https://github.com/dazzyddos/PrivHound) | BloodHound OpenGraph collector that models Windows local privilege escalation vectors (weak service permissions, unquoted paths, token abuse, etc.) as interconnected attack paths. |
| [WinSSHound](https://github.com/1r0BIT/WinSSHound) | Maps lateral movement paths through misconfigured SSH services in Active Directory environments. Discovers Windows OpenSSH misconfigurations, authorized keys, and known hosts. |

### Identity Providers

| Tool | Description |
|------|-------------|
| [EntraAuthPolicyHound](https://github.com/MichaelGrafnetter/EntraAuthPolicyHound) | BloodHound OpenGraph collector for Entra ID Authentication Policies. Maps authentication policy assignments and their impact on identity attack paths. |
| [EntraSSSOHound](https://github.com/SpecterOps/EntraSSSOHound) | Small collector by SpecterOps that models abusable Entra ID Seamless Single Sign-On edges in BloodHound, exposing SSO-based authentication bypass paths. |
| [OktaHound](https://github.com/SpecterOps/OktaHound) | Okta data collector for BloodHound CE. Maps Okta users, groups, applications, and policies to surface identity-based attack paths through Okta-managed resources. |
| [PingOneHound](https://github.com/andyrobbins/PingOneHound) | BloodHound OpenGraph collector for PingOne identity platform — "Six Degrees of Organisation Admin". Maps users, groups, roles, and application assignments to identify privilege escalation paths. |
| [idmhound](https://github.com/lvruibr/idmhound) | BloodHound collector for FreeIPA and Red Hat Identity Management (IdM) environments. Enumerates users, groups, hosts, HBAC rules, and sudo policies to map Linux identity attack paths. |

### Cloud & Infrastructure

| Tool | Description |
|------|-------------|
| [NetworkHound](https://github.com/MorDavid/NetworkHound) | Advanced AD network topology analyzer with SMB validation and multiple auth methods (password/NTLM/Kerberos). Discovers hosts, subnets, and assets and exports them as BloodHound-compatible OpenGraph JSON. |
| [DataHound — nmap](https://github.com/toneillcodes/DataHound/tree/main/examples/collection/nmap) | Nmap collector example for the DataHound pipeline engine. Parses nmap XML output and injects hosts, ports, and services into BloodHound as an OpenGraph dataset. |
| [TailscaleHound](https://specterops.io/blog/2026/05/21/tailscalehound/) | OpenGraph collector that transforms Tailscale VPN infrastructure into BloodHound graph data. Maps ~39 node types and 64 relationship types — devices, users, ACLs, SSH rules, subnet routes, and hybrid Azure identities — enabling queries like *"which users can reach this internal service?"*. |
| [TailscaleHound (community)](https://github.com/KingOfTheNOPs/TailscaleHound) | Community OpenGraph collector for Tailscale. Enumerates Tailscale devices, users, and ACLs and outputs them in BloodHound-compatible format. |
| [vCenterHound](https://github.com/MorDavid/vCenterHound) | Collects infrastructure and permissions data from VMware vCenter and exports it as a BloodHound-compatible graph using custom nodes and edges, mapping virtualisation-layer attack paths. |
| [GCP-Hound](https://github.com/F41zK4r1m/GCP-Hound) | Google Cloud security attack path discovery tool. Enumerates GCP IAM bindings, service accounts, and resource hierarchies and models them as BloodHound attack paths. |
| [gcpwn](https://github.com/NetSPI/gcpwn) | GCP pentesting framework modelled after Pacu (for AWS). Provides enumeration, exploit, analysis, and download modules, with an OpenGraph generator for BloodHound-style analysis of GCP environments. |
| [OCInferno](https://github.com/NetSPI/ocinferno) | Pentesting tool for Oracle Cloud Infrastructure (OCI) — enumeration, download, and graphical analysis. Includes an OpenGraph generator for BloodHound-style attack path analysis of OCI tenants. |
| [runZeroHound](https://github.com/runZeroInc/runZeroHound) | Brings runZero Exposure Management data into BloodHound. Maps asset inventory, network exposure, and vulnerability data alongside identity paths for unified attack surface analysis. |

### SaaS & Collaboration

| Tool | Description |
|------|-------------|
| [GitHound](https://github.com/SpecterOps/GitHound) | BloodHound OpenGraph collector by SpecterOps for GitHub organisations. Models orgs, users, teams, repositories, branches, and role assignments as a navigable attack-path graph — ideal for access audits, compliance checks, and incident response. |
| [openhound-github](https://github.com/SpecterOps/openhound-github) | Official SpecterOps GitHub collector built on the OpenHound framework. Next-generation Python implementation with a collect-first, convert-later pipeline. |
| [GitHoundPy](https://github.com/CorvraLabs/GitHoundPy) | Community Python reimplementation of the GitHound collector. Maintains feature parity with the PowerShell version for environments where Python is preferred. |
| [GitLabHound](https://github.com/CompassSecurity/GitLabHound) | BloodHound OpenGraph collector for GitLab. Maps GitLab groups, projects, members, and permissions into attack-path graphs. |
| [SalesforceHound (SFHound)](https://kaibersec.com/blog/salesforcehound) | Maps Salesforce attack paths in BloodHound by collecting profiles, roles, permission sets, and object-level access. Identifies paths to sensitive records or admin-level Salesforce access. |
| [ForceHound](https://github.com/NetSPI/ForceHound) | Salesforce identity and permission graph collector for BloodHound CE by NetSPI. Maps users, profiles, permission sets, roles, groups, sharing rules, connected apps, and field-level security into attack-path graphs. |
| [SnowHound](https://github.com/SpecterOps/SnowHound) | BloodHound extension for Snowflake by SpecterOps. Maps Snowflake's RBAC model — users, roles, databases, warehouses, and integrations — to identify privilege escalation and attack paths within Snowflake tenants. |
| [JamfHound](https://github.com/SpecterOps/jamfhound) | Python collector by SpecterOps that identifies attack paths in Jamf Pro tenants based on object permissions. Outputs data as JSON for BloodHound ingestion. |
| [openhound-jamf](https://github.com/SpecterOps/openhound-jamf) | Official SpecterOps Jamf collector built on the OpenHound framework. Next-generation implementation with standardised collect-first pipeline. |
| [1PassHound](https://github.com/SpecterOps/1PassHound) | BloodHound OpenGraph extension for 1Password for Business by SpecterOps. Models accounts, users, groups, vaults, and items with edges covering view, manage, and recovery permissions to audit credential access paths. |
| [AIHound](https://github.com/netwrix/AIHound) | Credential scanner for popular desktop AI platforms. Discovers credentials and tokens stored by AI assistants and models the resulting exposure as BloodHound attack edges. |

### Linux & SSH

| Tool | Description |
|------|-------------|
| [GoLinHound](https://github.com/RantaSec/golinhound) | Go-based BloodHound collector that discovers Linux and SSH attack paths. Enumerates local users, groups, sudo rules, SSH authorized keys, and running services. Outputs OpenGraph JSON and integrates with existing SharpHound and AzureHound data. |

### DevOps & Automation

| Tool | Description |
|------|-------------|
| [AnsibleHound](https://github.com/TheSleekBoyCompany/AnsibleHound) | Go collector for adding Ansible AWX and Ansible Tower attack paths to BloodHound via OpenGraph. Maps inventories, playbooks, credentials, and role assignments to expose automation-based lateral movement paths. |
| [Dop2Mop](https://github.com/h4wkst3r/Dop2Mop) | DevOps to MLOps OpenGraph collector. Enumerates DevOps and MLOps pipeline infrastructure and maps it as BloodHound attack paths. |

### Credentials & Secrets

| Tool | Description |
|------|-------------|
| [PowerDPAPI](https://github.com/toneillcodes/PowerDPAPI) | Offensive toolkit and BloodHound graph creator for DPAPI blobs and master key files. Decrypts DPAPI-protected credentials and feeds the results into BloodHound to map credential-based attack paths. |

---

## Blue Team & Deception

| Tool | Description |
|------|-------------|
| [F4keH0und](https://github.com/DEF-CON-Group-420/F4keH0und) | Deception implementation driven by BloodHound data analysis. Generates convincing fake OpenGraph nodes and edges to plant honeypot paths, luring attackers and triggering alerts on reconnaissance activity. |
| [BloodSOCer](https://github.com/Scoubi/BloodSOCer) | Python automation tool for SOC teams. Aggregates threat intelligence from MITRE ATT&CK, Sigma rules, and Atomic Red Team and produces OpenGraph JSON for BloodHound ingestion, enabling analysts to visualise detection coverage and identify blind spots. |

---

## Developer Tools & Frameworks

| Tool | Description |
|------|-------------|
| [OpenHound](https://github.com/SpecterOps/OpenHound) | Official SpecterOps framework for building OpenGraph collectors. Built on DLT (Data Load Tool), it enforces a collect-first, convert-later pipeline, auto-generates CLI commands and graph documentation, and minimises boilerplate for new collector development. |
| [gopengraph](https://github.com/TheManticoreProject/gopengraph) | Go library to create BloodHound OpenGraphs easily. Provides typed structs, builders, and HTTP helpers so developers can write custom collectors without dealing with raw JSON or API internals. |
| [bhopengraph](https://github.com/p0dalirius/bhopengraph) | Python library for creating BloodHound OpenGraphs. Provides a high-level API for building nodes, edges, and graph payloads compatible with the BloodHound OpenGraph ingest endpoint. |
| [ScrappyDoo](https://github.com/c0rdyc3ps/ScrappyDoo) | OpenGraph-compatible JSON generator for BloodHound. Scrapes arbitrary data sources and outputs valid OpenGraph JSON, lowering the barrier to building custom collectors. |
| [DataHound](https://github.com/toneillcodes/DataHound) | Advanced data pipeline engine for the BloodHound OpenGraph framework. Handles collection, transformation, and ingestion of arbitrary data sources at scale. |
| [BloodHoundOperator](https://github.com/SadProcessor/BloodHoundOperator) | PowerShell client for the BloodHound API. Provides cmdlets for querying, managing nodes and edges, running Cypher, and automating BloodHound workflows from the command line. |
| [flashingestor](https://github.com/Macmod/flashingestor) | TUI for Active Directory collection. Provides an interactive terminal interface for collecting and ingesting AD data into BloodHound. |
| [HoundTrainer](https://github.com/toneillcodes/HoundTrainer) | Tool for managing custom node types and Cypher queries in BloodHound. Simplifies the creation, storage, and reuse of custom graph schemas and Cypher queries for OpenGraph datasets. |

---

## Contributing

PRs welcome! Please follow the format above — one row per tool with a concise description focused on what data is collected and what attack paths it surfaces.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
