# Internet Exposure Study: Passive Shodan and Censys Methodology
> Audited, passive search of internet-scan indexes for six exposure classes across a US university's public footprint and common services. Reports method and aggregate counts only; no hosts, banners or screenshots.

| | |
|---|---|
| **Domain** | Network security: external attack-surface and exposure management |
| **Environment** | Passive analysis of Shodan and Censys indexed observations; no direct connections to third-party systems |
| **Tools** | Shodan search and host views, Censys documentation (refresh cadence), owner-written collection and audit scripts (not shipped), CSV-based audit |
| **Frameworks** | MITRE ATT&CK T1596.005, T1190, T1078.001, T1133; NIST SP 800-53 Rev. 5 RA-5, CA-7, CM-7, CM-8, IA-5, SC-7, SI-2, SI-7 |

## Objective
Measure how much of an institution's public footprint, and of common exposure classes, can be found by passive internet-scan search. Produce the evidence trail a defender needs to reduce exposure, and show why version and banner matches must be audited before they are reported.

## Test setup
- **Passive only.** All data came from Shodan's indexed observations: service banners, HTTP headers and structured FTP fields. Shodan's main view covers roughly the latest 30 days, so every finding is historical.
- **Boundaries.** No login attempts, no exploitation and no direct probing of third-party systems. A self-hosted control host from the exercise is excluded. No IP addresses, hostnames, banners, screenshots or raw results are reproduced; the institution is anonymised as Org-B.

## Method
1. **Query design.** One question per exposure class. Each has a positive fingerprint, a filter that excludes common web ports where relevant, and a unique-IP rule:
   - default-credential wording in service banners
   - institution-domain hosts with non-web services (country filter, web ports excluded, protocol checked manually)
   - HTTP 200 on uncommon ports (six common web ports excluded)
   - anonymous FTP, checked by Shodan's structured flag rather than banner text
   - AXIS-branded web interfaces (camera candidates)
   - product and version fingerprints for two releases with published advisories
2. **Collection.** Records kept with observation timestamps. Each host counted once per question.
3. **Audit.** Each record was checked against its structured record. Every question received a decision: verified, candidate or rejected.
4. **Reporting.** Aggregates only.

## Observations
Unique hosts per question, from the corrected audit set and the repaired set:

| Exposure class | Verified hosts | Breakdown | Audit decision |
|---|---:|---|---|
| Default-credential wording in banners | 61 | 39 on alternate web ports; 7 identified as VNC | Verified (wording present, credential use not proven) |
| Institution-domain non-web services | 18 | SSH 5; LDAPS 7; other 6 (NTP, SMTP, unidentified) | Verified after manual protocol check |
| HTTP 200 on uncommon ports | 100 | 37 high ports; 19 alternate web ports; 44 other low ports; 6 IP-camera web UIs | Verified |
| Anonymous FTP (structured flag true) | 100 | First banner query matched 530 denial messages and verified 0; repaired query verified 100 | Verified after repair |
| AXIS-branded web interfaces | 7 model-identified | Brand-only pool changed between working files (30 to 91 records) | Candidate; camera function unproven |
| vsFTPd 2.3.4 greeting (CVE-2011-2523) | 15 | 6 on FTP port 21; 9 on other ports | Version match only; backdoor not proven |
| PHP 8.1.21 header (CVE-2023-3824) | 87 | 65 on standard web ports; 11 alternate; 10 other; 1 high | Version match only; exploitability not proven |

The audit caught a false-positive anonymous-FTP query, and the brand-only AXIS pool moved between versions, so that class is not reported as a camera count.

## Detection (exposure monitoring)
- Run passive exposure checks on a fixed schedule and diff them. Alert on new listening services, default-credential wording in banners, anonymous FTP, and version strings inside a published vulnerable range.
- Record observation timestamps and treat data older than the index window as stale.
- Confirm version matches against an authenticated inventory (package manager or asset record) before opening a ticket.

## Mitigation and hardening
- **Remote management.** Move SSH and LDAPS behind a bastion or VPN with MFA, and remove direct internet reachability where it is not needed (SC-7, AC-17).
- **Anonymous FTP.** Disable anonymous login and move transfers to SFTP with key-based or MFA-backed authentication (AC-3, IA-2).
- **Default credentials.** Replace vendor defaults on devices and cameras during onboarding, and add default-credential checks to acceptance testing (IA-5).
- **Vulnerable releases.** Replace vsFTPd 2.3.4 and upgrade PHP 8.1.21 to a fixed release. Verify vendor binaries by checksum before reinstalling (SI-2, SI-7).
- **Camera and VNC interfaces.** Place IP cameras and VNC on a management segment behind VPN or network access control; disable VNC where it is not needed (SC-7, CM-7).

## Framework mapping

| MITRE ATT&CK | NIST SP 800-53 Rev. 5 | Where it shows in the study |
|---|---|---|
| T1596.005 Search Open Technical Databases: Scan Databases | RA-5, CA-7 | The method itself: passive scan indexes reveal the footprint |
| T1190 Exploit Public-Facing Application | SI-2, RA-5 | vsFTPd 2.3.4 and PHP 8.1.21 version exposures |
| T1078.001 Valid Accounts: Default Accounts | IA-5 | 61 hosts with default-credential wording |
| T1133 External Remote Services | SC-7, AC-17 | SSH, VNC and camera web interfaces reachable from the internet |
| (asset inventory) | CM-8 | 18 institution-domain non-web services requiring an owner |

## Lessons learned
- **A string is not a field.** A banner search for anonymous login matched denial messages. Structured flags fixed it, and the rejected query stays in the audit log.
- **A version match is a lead.** Vendor backports and patched distribution packages can make a banner misleading in both directions.
- **Count unique hosts per question.** A host with several open ports should count once per question.
- **Passive data goes stale.** Record observation times and set a freshness window before a finding is reported.
- **No single engine finds every CVE.** Libraries such as Log4j are usually internal dependencies and rarely appear in external banners, so they need authorised dependency review.

## Skills demonstrated
Passive reconnaissance, Shodan and Censys query design, exposure management, evidence audit, unique-host deduplication, attack-surface reduction, NIST SP 800-53 and MITRE ATT&CK mapping, technical report writing.

## Artifacts
- `README.md` (this report)
- No assets. Screenshots display hosts, and the CSV and JSON data and collection scripts contain hosts or API usage, so none are shipped.
