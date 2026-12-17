# Awesome-Osint-Intelligence-Analysis

# Top OSINT & Intelligence Analysis Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Link Analysis, Threat Intelligence & Self-Hosted Investigation Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **OSINT & Intelligence Analysis**. These tools help investigators, analysts, and security teams collect publicly available information, resolve entities across sources, map relationships, and turn scattered data points into structured intelligence—replacing manual browser tabs and spreadsheets with link analysis, knowledge graphs, and automated enrichment.

**Examples** include Palantir, Maltego, Recorded Future, Babel Street, Sayari, Kharon, Fivecast, Flashpoint, Mandiant, Chainalysis, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine and growing open-source presence**, concentrated in **link analysis, threat intelligence, and crypto investigation**. **Flowsint** is the most direct open-source Maltego alternative—a Dockerized graph investigation platform with automated enrichers and local-first privacy . **MISP** and **OpenCTI** are the established open-source threat intelligence platforms—MISP for indicator sharing and correlation, OpenCTI for STIX-based knowledge graphs . **Estorides** reimagines Palantir-style aggregation with 99+ free OSINT sources, entity resolution, and STIX/MISP export . **crypttrace** covers crypto investigations across Ethereum, Bitcoin, Tron, and Solana with fund-flow tracing and exchange alerts . The gap versus SaaS is **curated intelligence supply and dark-web access**—commercial platforms like Recorded Future and Flashpoint provide closed-forum monitoring and analyst-validated context that open-source tools cannot .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir](https://www.palantir.com/)**  
  Enterprise intelligence and operations platform with ontology-driven analysis, link exploration, and decision workflows. The benchmark for integrating disparate data sources into a coherent investigative picture.

- **[Maltego](https://www.maltego.com/)**  
  The industry standard for **graph-based link analysis**—visual node-and-edge exploration with a mature Transform library for automated enrichment. Commercial with freemium tiers; cited as the primary tool Flowsint aims to replace .

- **[Recorded Future](https://www.recordedfuture.com/)**  
  Commercial threat intelligence platform with closed-forum access, dark web monitoring, and analyst-validated context. Provides the **curated intelligence supply** that open-source tools lack .

- **[Babel Street](https://www.babelstreet.com/)**  
  Multilingual OSINT and risk intelligence platform with global data coverage and entity resolution across languages.

- **[Sayari](https://sayari.com/)**  
  Commercial intelligence platform focused on **corporate ownership, supply chain, and beneficial ownership** analysis—mapping relationships across global corporate registries and trade data.

- **[Kharon](https://www.kharon.com/)**  
  Research and analytics platform specializing in **sanctions, export controls, and trade compliance**—mapping restricted party networks and supply chain risk.

- **[Fivecast](https://www.fivecast.com/)**  
  OSINT platform with AI-powered risk detection across open sources, including social media and deep web coverage.

- **[Flashpoint](https://flashpoint.io/)**  
  Commercial threat intelligence with **closed-forum and dark web access**, credential monitoring, and analyst-curated intelligence .

- **[Mandiant (Google)](https://www.mandiant.com/)**  
  Threat intelligence and incident response with **analyst-validated context** on threat actors, campaigns, and malware—combining proprietary research with platform tooling.

- **[Chainalysis](https://www.chainalysis.com/)**  
  Blockchain investigation platform with **labeled addresses, risk scoring, and fund-flow tracing** across major chains. The commercial benchmark for crypto investigations.

## Open-Source GitHub Projects

- **[Flowsint](https://github.com/reconurge/flowsint)**  
  Open-source **graph-based OSINT investigation platform** positioned as the Maltego alternative . **Visual graph exploration**: create entities (domains, IPs, individuals, organizations, email addresses, crypto wallets) and explore relationships through **automated enrichers** and manual linking . **Local-first privacy**: all data stored on the user's machine by default; no cloud dependency or telemetry. **Docker Compose deployment** (`make prod`) with internal frontend proxy architecture—only port 5173 exposed; PostgreSQL, Redis, Neo4j, and API bound to localhost . **Security caveats**: early development with reported CVEs including OS command injection (CVE-2026-32311), access control (CVE-2026-44352, patched in 1.2.3), and Cypher query injection (CVE-2026-42156). **Not production-ready**—best suited for research and testing environments . **Best for**: analysts wanting a self-hosted Maltego-style graph investigation tool with local data sovereignty.

- **[MISP](https://github.com/MISP/MISP)**  
  The most established open-source **threat intelligence sharing platform**—began inside the Belgian defence ministry, now maintained by CIRCL, Luxembourg's national CERT . **Core strength**: structured indicator sharing across trusted communities—national CERTs, ISACs, and sector groups run MISP instances to push and pull events, attributes, and sightings in near real time . **Features**: taxonomies, galaxies, tags, sightings for context; STIX import/export via MISP-STIX library; APIs and automation; SIEM/IDS/IPS integrations . **MISP 3.0** entered Early Access Oct 2026—not a stable replacement for 2.x; production teams should treat as preview . **Limitation**: stores and distributes intelligence well but does little to tell you which of 50,000 indicators matter; requires ongoing administration and intelligence supply . **Best for**: teams in sharing communities or ISACs wanting structured indicator exchange.

- **[OpenCTI](https://github.com/OpenCTI-Platform/opencti)**  
  Open-source **cyber threat intelligence knowledge base** built natively on **STIX 2.1**—originally built with ANSSI and CERT-EU . **Relationship-driven analysis**: models threat actors, campaigns, malware, vulnerabilities, infrastructure, observables, reports, and TTPs as a connected graph—walk from a single hash to the group behind it and the other tools that group uses . **Features**: MITRE ATT&CK integration, connector ecosystem for ingestion/enrichment, GraphQL API, intelligence visualization . **Community vs. Enterprise**: Community Edition is free; **SSO is an Enterprise Edition feature**—a surprise for teams assuming open source means every security feature is free . **Operational weight**: runs on several backing services; production deployment needs real infrastructure and someone who owns it . **Best for**: CTI teams wanting structured knowledge and relationship mapping rather than flat indicator lists.

- **[Estorides](https://github.com/grisuno/estorides)**  
  Open-source **OSINT aggregator and correlation engine** inspired by Palantir, Bellingcat, Maltego, and Citizen Lab workflows . **99+ free public OSINT sources** fanned out in parallel (async), fused into a single intelligence picture—no payloads, no active scanning . **Outputs**: STIX 2.1 bundle, MISP event JSON, GraphML for Gephi, JSONL for training . **Capabilities**: structured parsers (50+), entity extraction with dedup, **knowledge graph** (NetworkX + GraphML), **multi-LLM analyst** (Ollama/OpenAI/Anthropic), OFAC SDN cross-check, MITRE ATT&CK mapper, audit log with per-IP trail . **v1.1 additions**: cross-feed entity resolver (Wikidata + OFAC + IP-API + NVD), fuzzy entity clustering (difflib SequenceMatcher, 0.85 threshold), +7 keyless endpoints (BGP, MAC, phone, GitHub, leaks, CISA KEV, malware C2) . **Best for**: analysts wanting a self-hosted Palantir-style aggregation engine with STIX/MISP export and local LLM analysis.

- **[crypttrace](https://pypi.org/project/crypttrace/)**  
  Open-source **OSINT toolkit for crypto investigations**—give it a suspicious address, get public on-chain history, labeled entities (exchanges, mixers, sanctioned wallets), risk scoring, and fund-flow mapping across **Ethereum, BSC, Polygon, Arbitrum, Optimism, Base, Bitcoin, Tron, and Solana** . **Tracing**: forward and backward recursive tracing following largest transfers, stopping at identifiable entities—the OSINT handoff point . **Watch & alerts**: `crypttrace watch` raises HIGH alert when funds move toward an exchange (directly or via detected deposit address)—the lever that stops stolen stablecoins while still there . **Victim lists**: walks money backwards from consolidation wallets, writes CSV for exchange compliance or police reports . **Timing analysis**: buckets activity into histogram, finds tightest window—separates automated theft (hundreds of transfers in minutes) from normal wallet use . **Bitcoin clustering**: common-input-ownership heuristic ties "unrelated" wallets to one controller . **Cross-chain tracing**: follows bridges between chains . **Address poisoning detection**: finds look-alike addresses planted in wallet history and whether real money was sent to them . **Freeze guidance**: reads issuers' contracts (USDT `isBlackListed`) for law enforcement freeze route . **Honest limitations**: EVM chains require free Etherscan key; Bitcoin/Tron/Solana work out of the box via public endpoints . **Best for**: investigators tracing stolen funds, exchange compliance teams, and analysts mapping crypto laundering.

- **[PhantomSignal](https://pypi.org/project/phantomsignal/)**  
  Community-powered **OSINT intelligence framework** combining web scraping, network reconnaissance, people intelligence aggregation, and threat analysis . **Web reconnaissance**: Scrapy-powered deep crawler with JS rendering, technology fingerprinting (50+ CMS/frameworks/CDNs/WAFs), API endpoint hunter (REST, GraphQL, Swagger, `.env` leaks), security header analysis . **Network intelligence**: nmap-powered port scanner (99 common ports default, 1,000+ profile, or full 65,535), DNS recon (A/AAAA/MX/NS/TXT/SOA/CAA, zone transfer attempts, subdomain brute-force), certificate transparency via crt.sh, SPF/DMARC analysis . **46+ intelligence API integrations**: Shodan, Censys, VirusTotal, AbuseIPDB, GreyNoise, AlienVault OTX, Hunter.io, HaveIBeenPwned, SecurityTrails, URLScan.io, WhoisXML, IPInfo.io, Pipl, FullContact, WhitePages, Spokeo, Clearbit, GitHub, Twitter/X, Reddit, and more . **Shadow Profiler**: LexisNexis-style identity aggregation from public records—cross-correlates people-search APIs, discovers emails/phones/addresses/relatives/employers, breach correlation, **Shadow Score** (0-100 digital exposure), social graph building . **Exports**: STIX 2.1, Markdown reports . **Best for**: security researchers and investigators wanting a broad-spectrum OSINT toolkit with people intelligence and network recon in one framework.

- **[OSINT Nexus](https://github.com/rjaada/OSINT-NEXUS)**  
  Production-deployed **multi-source intelligence fusion system** for active conflict zones—ingests news feeds, Telegram channels, flight tracking, maritime AIS, satellite fire data, and market signals into a unified pipeline . **Five-layer architecture**: ingestion, verification, LLM-powered reasoning, **adaptive confidence calibration via Bayesian source reliability weighting**, and autonomous situation report generation . **ICD 203 analytic standards** for confidence levels; temporal knowledge graph (Neo4j) stores entity relationships with exponential edge decay . **Running continuously on live conflict data since March 2026** . **Best for**: analysts working with real-time conflict or crisis data wanting a production-tested fusion architecture.

### Additional Strong Open-Source Options

- **Clearfront** — Open-source AI intelligence on digital footprint (MIT). Give it an email, username, domain, IP, or name; AI security analyst scans public sources and returns a calibrated report with interactive evidence graph. Runs locally with your own API keys; sends nothing externally. **MCP server** exposable to Claude Code/Desktop. Supports Sherlock, WhatsMyName, Maigret (3,000+ sites), holehe, phoneinfoga, VirusTotal, Censys, AbuseIPDB, GreyNoise, and more . **Best for**: individuals or investigators wanting AI-orchestrated footprint analysis with local execution.
- **ASM (Actually Safe Multitool)** — Ethical OSINT toolkit (MIT) with 60+ built-in functions: network reconnaissance (IP geolocation, subdomain enumeration, port scanning, SSL analysis), social media/account intelligence (username enumeration across 100+ platforms), breach analysis (HIBP, password leak checking), dark web search integration, threat intelligence feeds, metadata extraction, image reverse search, and **Maltego-style link analysis** . **Best for**: security professionals wanting a broad, modular OSINT toolkit with ethical-use guardrails.
- **Yeti** — Open-source threat intelligence platform (mentioned in 2026 comparisons) . Lighter to stand up than OpenCTI—sensible for small teams or individual researchers wanting something better than a spreadsheet .

**Frameworks for building custom systems**: For **graph-based link analysis** (Maltego alternative), **Flowsint** provides Dockerized visual investigation with local-first privacy—but evaluate CVE exposure before production use . For **threat intelligence sharing and IOC correlation**, **MISP** is the industry standard for structured indicator exchange across trusted communities . For **STIX-based CTI knowledge management**, **OpenCTI** models relationships between actors, campaigns, malware, and TTPs—accepting operational weight and Enterprise SSO gating . For **Palantir-style multi-source aggregation with LLM analysis**, **Estorides** fans out to 99+ sources and exports STIX/MISP/GraphML . For **crypto investigations**, **crypttrace** traces fund flows across nine chains with exchange alerts and victim lists . For **broad-spectrum OSINT with people intelligence**, **PhantomSignal** combines web recon, network recon, and identity aggregation . **No open-source project provides closed-forum or dark-web intelligence supply**—that requires commercial platforms (Recorded Future, Flashpoint) .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source OSINT tools lack curated intelligence supply**: MISP and OpenCTI **store, correlate, and share** intelligence—they do not provide closed-forum access, dark web monitoring, leaked credential detection, or analyst-validated context . Many teams run MISP/OpenCTI as an internal hub fed by a commercial intelligence source . **Recorded Future, Flashpoint, and Mandiant provide the supply that open-source tools cannot.**
- **Flowsint is early development with reported CVEs**: CVE-2026-32311 (OS command injection), CVE-2026-42156 (Cypher query injection), and CVE-2026-44352 (access control, patched in 1.2.3) . **Not production-ready**—deploy in isolated VLAN or dedicated analysis VM, do not expose to public internet, rotate default secrets .
- **OpenCTI SSO is Enterprise-only**: Community Edition is free but SSO sits in Enterprise—a surprise for teams assuming open source means every security feature is free . OpenCTI also runs on several backing services—production deployment needs real infrastructure .
- **MISP 3.0 is Early Access**: Not a stable replacement for 2.x; production teams should treat it as preview .
- **crypttrace requires Etherscan key for EVM chains**: Bitcoin, Tron, and Solana work via public endpoints; Ethereum/BSC/Polygon/Arbitrum/Optimism/Base need a free Etherscan v2 key .
- **PhantomSignal and ASM are broad-spectrum tools**: PhantomSignal combines web scraping, network scanning, and people intelligence—evaluate ethical and legal boundaries before use . ASM claims "ethical" design with input validation and error handling, but OSINT collection always carries jurisdiction-specific legal considerations .

---

**Made for intelligence analysts, threat researchers, and investigators evaluating OSINT and link analysis infrastructure.**  
Let's be honest about the gap between open-source collection/correlation and commercial intelligence supply.
