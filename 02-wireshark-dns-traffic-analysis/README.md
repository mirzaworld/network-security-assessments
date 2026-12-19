# Baseline Traffic Triage: DNS, TLS and HTTP in a Workstation Capture
> Profiled a live-class workstation capture to separate expected background traffic from unexpected DNS destinations, then recorded a negative result for malicious indicators in the TLS and HTTP traffic.

| | |
|---|---|
| **Domain** | Network security: traffic baselining and egress monitoring |
| **Environment** | Wireshark on a laptop during a live session; 7,932-packet Ethernet capture, 185.6 s, analysed offline |
| **Tools** | Wireshark display filters (`dns.flags.response == 0`, TLS handshake and HTTP request filters), Statistics > Protocol Hierarchy and Conversations, stdlib-only pcap parser for count verification |
| **Frameworks** | MITRE ATT&CK T1071.004 (detection concept); NIST SP 800-53 Rev. 5 SI-4, AU-12, SC-7, SC-8, SC-20, SC-21, CM-7 |

## Objective
Use a short, real capture to practise baselining: list every DNS name, TLS version and plaintext HTTP request, classify each one, and decide what a defender would alert on, allow or ignore. The write-up names categories, not individual browsing destinations.

## Test setup
- One laptop capture taken during class on a campus-connected workstation. The file is not included because it holds device traffic and browsing destinations.
- Display filters isolated DNS queries, TLS handshakes and HTTP requests. Counts were re-checked against the raw file with a stdlib-only parser, and the two methods agreed.

## Observations
1. **DNS volume.** 58 DNS query packets for 29 unique names. The exercise asked for 100 DNS requests; the capture held 58 query packets, so the count was reported as found.
2. **Query types.** A records (29), HTTPS service-binding records (19), SRV records (9) and one SVCB record. No TXT or NULL queries, which are the usual carriers for DNS tunnelling.
3. **Out-of-baseline names.** Five names stood out. All map to known vendor or campus services, not to unknown infrastructure:

| Category | Queries | Placeholder |
|---|---|---|
| Collaboration-app settings and service endpoints (one vendor) | 6 | `host-a.example.com`, `host-b.example.com` |
| Mobile OS relay or proxy resolver | 2 | `host-c.example.com` |
| Browser password-breach check | 2 | `host-d.example.com` |
| Campus DNS-SD (service discovery) namespace | 9 | `host-e.example.com` |

   The host name listed in the notes for the printer-discovery entry did not appear among the captured query names. The campus namespace queries were all DNS-SD service-discovery names.
4. **TLS.** 31 ServerHello messages: 25 negotiated TLS 1.3 and 6 negotiated TLS 1.2. No TLS 1.0 or 1.1 was negotiated, so the oldest version in use was TLS 1.2.
5. **Plaintext HTTP.** 33 HTTP requests, all from one commercial VPN client's connectivity checks, spread across three connectivity-check endpoints at about 11 requests each. The client identifies itself in the User-Agent header.
6. **Negative results.** No TXT or NULL queries, no TLS below 1.2, no non-check plaintext requests and no DNS label longer than 21 characters.

## Detection
- **DNS baseline.** Keep a per-device list of expected names and alert on first-seen names, especially under newly registered domains or unusual record types from a single host.
- **Record-type rules.** Do not alert on HTTPS or SVCB records alone; modern browsers and operating systems send them routinely. Alert on TXT or NULL bursts from one host, which are common tunnelling signals.
- **TLS.** Alert on any negotiated version below TLS 1.2 and on SNI values outside the approved list.
- **Plaintext HTTP.** Allow only known connectivity-check endpoints. Alert on any plaintext POST or on plaintext requests to unapproved hosts.

## Mitigation and hardening
- Force DNS through an internal resolver with query logging, and block direct DNS to the internet (SC-7, SC-20, SC-21).
- Scope mDNS and DNS-SD to the printer segment with a reflector policy so that service-discovery traffic does not cross segments (CM-7).
- Require HTTPS for all application traffic. Plaintext connectivity checks are acceptable only for captive-portal probes.
- Apply DNS categories for breach-check and relay names according to policy. Those names are legitimate, so blocking them by default would break the device.

## Framework mapping

| MITRE ATT&CK | NIST SP 800-53 Rev. 5 | Where it shows in the test |
|---|---|---|
| T1071.004 Application Layer Protocol: DNS (detection concept; no technique observed) | SI-4, AU-12 | 58 DNS query packets and 29 names profiled; five out-of-baseline names triaged |
| None (plaintext HTTP connectivity checks) | SC-8, SC-7 | 33 plaintext HTTP requests to three connectivity-check endpoints |
| None (mDNS and DNS-SD discovery) | CM-7 | DNS-SD namespace queries that should stay on the printer segment |
| None (resolver visibility) | SC-20, SC-21 | Name resolution path and logging for every query |

## Lessons learned
- **Report the negatives.** Showing that TXT, NULL and sub-TLS-1.2 traffic were absent is as useful as listing the anomalies.
- **Check numbers before reporting them.** The notes claimed 100 DNS requests; the capture held 58 query packets. Re-count with a second method.
- **A known vendor is not automatically safe.** Each name still needs an owner, a device link and a policy decision.
- **Describe categories, not destinations.** Aggregating by category and replacing host names keeps the analysis useful without publishing browsing history.
- **Know what a record type means.** HTTPS and SVCB records are normal browser traffic; treating them as suspicious creates noise.

## Skills demonstrated
Wireshark, DNS analysis, TLS handshake analysis, plaintext HTTP triage, traffic baselining, egress monitoring, indicator classification, count verification, privacy-preserving reporting.

## Artifacts
- `README.md` (this report)
- No figures: the screenshots show the owner's browsing destinations and public third-party addresses that cannot be cleared by cropping.
- Not included: the capture file (device and browsing traffic), a second sample capture, and working notes that contain personal device data.
