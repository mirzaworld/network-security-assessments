# Real-World Reconnaissance Part I: Passive OSINT, Scope and Domain Enumeration
> Defined a passive-only reconnaissance scope for a consumer health-wearable company (Org-A), mapped its public domain and service footprint, and reconciled two subdomain datasets into 179 distinct names, without touching its systems.

| | |
|---|---|
| **Domain** | Network security: passive OSINT, attack-surface discovery |
| **Environment** | Kali Linux lab VM; public sources and passive DNS datasets only; no traffic to target systems |
| **Tools** | SpiderFoot, search-operator queries, GitHub CLI, FCC Equipment Authorization Search, LinkedIn, Wayback Machine, Assetfinder, OWASP Amass v3.23.3 (passive mode) |
| **Frameworks** | MITRE ATT&CK T1590, T1591, T1593, T1596; NIST SP 800-53 CM-8, RA-5, SC-7, SC-20 |

## Objective
Produce a topic and scope statement for a real-world reconnaissance exercise, then enumerate the organisation's publicly discoverable domains and subdomains using passive methods only. The defensive goal is to show how much of an organisation's external inventory is visible before any active testing takes place.

## Lab setup
- **Scope rule:** pre-existing public records, archived copies and local analysis only. No port scanning, vulnerability scanning, exploitation, new archive captures or interaction with the organisation's systems.
- **Method set (topic proposal):** SpiderFoot (DNS and certificate-transparency relationships), search-operator queries, GitHub metadata, FCC equipment filings, LinkedIn, Wayback Machine captures.
- **Enumeration:** Assetfinder on each root domain, then Amass in passive mode on both roots. A repeat Amass run about 77 minutes later was compared with Amass Track.

## Observations
Counts only. No domain or subdomain names are reproduced.

- **Corporate context:** privately held, Boston headquarters, 501 to 1,000 employees.
- **Domains:** one primary domain plus a second-country domain registered to the organisation and operated by an authorised retailer. Ownership evidence was required before a name was treated as in scope.
- **Passive DNS and certificates:** SpiderFoot recorded 3,722 events (1,993 unique results), 157 distinct subdomains and 28 raw certificate events. Public services were CDN-fronted, and one identity host ran nginx.
- **Cloud storage:** six endpoint variants carrying the organisation's name were recorded as leads. Ownership of the buckets and their contents was not verified, and nothing was classified as exposed.
- **Assetfinder:** 61 raw results, of which 56 fell inside the two organisation namespaces (two roots and 54 subdomains).
- **Amass:** 106 entries (two roots and 104 subdomains, 97 under the primary domain and 7 under the second-country domain).
- **Naming patterns (Amass):** 45 names matched development, QA or test patterns, 12 suggested CDN, integration or data-engineering services, and 5 suggested administrative or access functions. These are hints, not confirmed services.
- **Reconciliation:** SpiderFoot and Amass shared 82 subdomains. Amass added 22 that SpiderFoot lacked, and SpiderFoot held 75 that Amass did not return. The union is 179 distinct subdomains plus two roots. Assetfinder added nothing beyond that union.
- **Stability:** the two Amass runs showed no differences. The runs were 77 minutes apart, so this does not show that the organisation made no infrastructure changes.

## Detection
A passive exercise leaves no trace on the target's systems. The useful defensive signals are on the organisation's own published footprint:
- Scheduled enumeration with diffing against a baseline, so new names appear as alerts.
- Certificate-transparency alerts on owned domains, with extra attention to development and test naming.
- Alerts on new DNS records for names that match dev, QA or administrative patterns.
- Storage listing and ACL change alerts.

## Mitigation and hardening
- Maintain one reconciled asset inventory across DNS, certificate and cloud-account data. The fact that no single source was complete is itself the finding (CM-8).
- Decommission names for retired services, and restrict non-production names to private networks or allow-listed access (SC-7).
- Review certificate naming for non-production systems, so pre-launch and test environments do not advertise themselves publicly.
- Disable public listing on storage, and document which storage endpoints are intended to be public.
- Keep a registry of acceptable public names, so new records are reviewed rather than discovered (RA-5).

## Framework mapping
| ATT&CK | NIST SP 800-53 | Where it shows in the lab |
|---|---|---|
| T1590.001 (domain properties), T1590.002 (DNS) | CM-8 | Root-domain and DNS inventory, ownership evidence |
| T1596.001 (passive DNS), T1596.003 (digital certificates) | SC-20 | SpiderFoot and Amass results, 28 certificate events |
| T1593 (search open websites and domains) | RA-5 | Subdomain naming categories, storage leads |
| T1591 (gather victim organisation information) | CM-8 | Corporate profile, public device filings, job postings |

## Lessons learned
1. **Scope must be stated once and enforced everywhere.** The scope statement excluded the second-country domain from technical collection, but the Task 6 enumeration included it passively (two roots and seven subdomains). I would fix the scope in a single document and reference it in every deliverable.
2. **No single tool is complete.** Each dataset contributed names the other lacked, so reconciliation was necessary before any count was meaningful.
3. **Check that enumeration actually resolved.** An earlier Amass run returned only the roots because external DNS lookups failed. It was excluded, and the lesson is to validate output before comparing it.
4. **Report counts and categories, not lists.** A defender gains most of the value from the categories. Publishing names would add risk without adding insight.
5. **Hostname patterns are hypotheses.** Names suggesting development or administrative use need verification before they are reported as findings.

## Skills demonstrated
Passive OSINT, subdomain enumeration, dataset reconciliation, certificate-transparency and DNS analysis, scope control, ethical boundary setting, evidence-based reporting.

## Artifacts
- `README.md`: this write-up.
- No images are shipped. Enumeration screenshots were not captured, and the one available capture on the desktop shows a local username in the browser bar, so it was not cleared. No domain or subdomain lists are included.
