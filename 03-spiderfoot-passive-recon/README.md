# Passive Reconnaissance with SpiderFoot: Defender's View of an External Footprint
> Ran three passive SpiderFoot scans against a consumer health-wearable company (Org-A) and turned the output into an exposure picture a defender can act on, without touching the organisation's systems.

| | |
|---|---|
| **Domain** | Network security: passive reconnaissance, attack-surface management |
| **Environment** | Isolated Linux lab VM running the SpiderFoot v4.0.0 web UI; public DNS resolver override |
| **Tools** | SpiderFoot (passive use case, certificate-transparency and DNS modules), manual certificate-transparency query |
| **Frameworks** | MITRE ATT&CK T1596, T1590, T1589, T1593; NIST SP 800-53 CM-8, SC-20, AC-3, AT-2, RA-5 |

## Objective
Measure what a purely passive collection reveals about one organisation: domains, certificates, DNS and mail records, cloud-storage references and staff email addresses. The defensive question is which of these exposures the organisation should reduce before an adversary assembles the same picture.

## Lab setup
- Three scans, all passive. No port scanning, no login attempts, no requests to the organisation's hosts.
- **Scan 1 (domain, restricted):** certificate-transparency and DNS-resolver modules only, concurrency capped at 10, certificate fetching disabled to limit load on the aggregator. It returned no co-hosted or affiliate domains. A repeat run gave the same result, because the aggregator returned a 502 and its response could not be parsed.
- **Scan 2 (domain, full passive use case):** the main collection. Completed successfully.
- **Scan 3 (pivot):** a staff work-email address discovered in Scan 2 was used as the target, because Scan 1 gave no usable second domain. Passive use case.

## Observations
Aggregate figures from the Scan 2 export and the written report. No hostnames, addresses or individual names are reproduced.

| Area | Result |
|---|---|
| Volume | 3,722 events, 1,993 unique (type, value) results, 34 modules, 59 event types |
| Certificates | 28 raw certificate-transparency events. They name production, identity, development, test and QA services, so pre-launch and non-production names are public by default |
| DNS and mail | Apex domain resolves to CDN-proxied addresses (IPv4 and IPv6). Inbound mail goes through a cloud email-security gateway. Authoritative DNS sits with a CDN provider |
| Web servers | Three public hosts: two behind a CDN proxy, one identity-provider sign-in host on nginx |
| Cloud storage | Two storage endpoints tied to the organisation's name. One was flagged as publicly listable (about 150 objects); the other held a handful of objects. Contents were not accessed |
| Staff | Five individual work-email accounts identified. One was tied to the organisation through registry records |
| Social media, bug bounty, CVE | No results. Absence in these sources is not evidence that risk is absent |
| Reputation and personal-data types | The export also holds 58 reputation-list events (blacklist and malicious types) and about 100 events in phone, postal-address, personnel-name and email categories. The written report did not triage these |

Scan 2's log holds about 186,000 entries, of which about 21,600 are ERROR entries. About 97% come from the core library, consistent with failed upstream queries. Coverage gaps like this need to be stated next to any count.

## Detection
Passive reconnaissance queries third-party sources, so the target sees nothing directly. Detection has to rely on monitoring its own published footprint:
- Certificate-transparency monitoring on owned domains, alerting on new names, especially dev, test, QA and identity hosts.
- Scheduled DNS and certificate inventory diffs, so new public records are noticed within a day.
- Storage access logging, with alerts on any change to public listing or ACLs.
- Triage of blacklist and reputation hits on shared (CDN) infrastructure. Most reflect co-hosting, not compromise.
- DMARC aggregate reports, to catch spoofing of the organisation's domain.

## Mitigation and hardening
- Keep non-production hostnames off public certificates where possible. Use an internal CA, or a wildcard certificate that does not enumerate service names, and keep non-production systems behind VPN or allow-listing.
- Enforce block-public-access on all storage accounts, remove stale buckets, and alert on listing changes.
- Publish role mailboxes in registry and WHOIS records and on contact pages, not named staff addresses. Train staff to recognise phishing built from harvested addresses (AT-2).
- Retire DNS records for decommissioned services so the public inventory matches reality.
- Maintain a reconciled asset inventory across DNS, certificate, and cloud-account data (CM-8).

## Framework mapping
| ATT&CK | NIST SP 800-53 | Where it shows in the lab |
|---|---|---|
| T1596.001 (DNS), T1596.003 (digital certificates) | SC-20, CM-8 | Scan 2 DNS and certificate-transparency results |
| T1590.002 (DNS), T1590.005 (IP addresses) | CM-8 | Apex and CDN-proxied address inventory |
| T1593 (search open websites and domains) | RA-5 | Web-server banners, identity host, exposure of dev names |
| T1589.002 (email addresses), T1589.003 (employee names) | AT-2 | Five staff work-email accounts, public-record linkage |
| T1593 (cloud-storage references) | AC-3, CM-8 | Two storage endpoints, one publicly listable |

## Lessons learned
1. Exposure is cumulative. No single source is damning; DNS, certificate, registry and staff records together give an attacker a usable service map.
2. Failed sources change the answer. Scan 1 produced nothing because the aggregator returned errors. Every result should carry its coverage.
3. Automated OSINT generates false positives. A same-name record was tied to an unrelated organisation and had to be excluded by hand.
4. Triage is part of the output. The export held reputation and personal-data events the written report did not discuss. Those should be reviewed before anyone draws a conclusion.
5. Zero findings in a category is a statement about sources, not about the target.

## Skills demonstrated
Passive reconnaissance, OSINT methodology, SpiderFoot, certificate-transparency and DNS analysis, attack-surface management, result validation, false-positive handling, risk communication for defenders, evidence minimisation.

## Artifacts
- `README.md`: this write-up.
- No images are shipped. Every SpiderFoot capture in the report shows a personal identifier in the scan title, and most also show a local username or target contact data, so none could be cleared. Raw exports and logs are not included.
