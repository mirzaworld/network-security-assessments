# NetFlow and ntopng Monitoring of an Internet-Exposed Cloud Sensor
> Ran a deliberately exposed cloud VM under ntopng for 24 hours, then triaged 451 critical alerts: most were automated scanning and brute-force traffic, and the highest-scoring flow came from a benign research scanner.

| | |
|---|---|
| **Domain** | Network security: flow monitoring, threat triage, cloud exposure |
| **Environment** | Debian 13 VM in a public cloud (AWS). Public interface monitored by ntopng 7.1 Community. Exposure checked from a separate residential network |
| **Tools** | ntopng (Alerts Explorer, flow details, REST API), OpenSSH, nginx, vsftpd and Samba (intentionally exposed services), nmap (external reachability check), RDAP lookups |
| **Frameworks** | NIST SP 800-53 SI-4, AU-2, AU-6, CA-7, SC-7, CM-7; MITRE ATT&CK T1110, T1190, T1046, T1595 |

## Objective
Practise flow-based monitoring: choose the right interface, read severity and score, triage critical flows into intent categories using host logs as evidence, and show how exposure changes the alert population.

## Test setup
- One Debian 13 VM with key-only SSH, FTP, nginx, Samba, and the ntopng web UI on port 5000 (HTTPS disabled).
- ntopng monitored the public interface and "any". The interface selector was set to the public NIC in every capture.
- The security group allowed all TCP and UDP from 0.0.0.0/0. That is deliberately unsafe, so ntopng would record real scanning. It is not a recommended configuration.
- Capture window: 8 Dec 2026 22:04 UTC to 9 Dec 2026 22:12 UTC, a full 24 hours.

## Observations
1. **Volume.** The last-day Alerts Explorer counted 11,818 warning, 25,200 error, 451 critical, 3,793 notice and 36 emergency flow alerts (Figure 1). Most of the error band was Malicious Fingerprint alerts from internet-wide scanners.
2. **SSH.** Filtering on SSH gave 1,028 flow alerts: remote-to-local insecure flows (444), remote access (230), malicious fingerprints (164) and slow DoS (78). The sshd log recorded 263 invalid-username attempts and 93 root attempts; none could succeed, because password authentication was off.
3. **Critical flows.** The 451 critical alerts came from 144 source addresses against seven ports.

| Target port | Service | Critical alerts |
|---|---|---|
| 80 | HTTP (nginx) | 187 |
| 22 | SSH | 146 |
| 5000 | ntopng web UI | 47 |
| 21 | FTP | 36 |
| 445 | SMB | 22 |
| 139 | NetBIOS | 10 |
| 443 | HTTPS (nothing listening) | 3 |

Malicious Fingerprint accounted for 371 of the 451 alerts, and 111 of the 144 sources raised it. Two entries were the test's own scans and were discounted.

4. **Score is not intent.** The highest-scoring flow of the day (score 420) was a bare HTTP request with no User-Agent from a non-profit internet-measurement scanner. RDAP identified the network owner, and the address is on a community blocklist. ntopng's signals looked like an attack tool; ownership and request content separated it from one.
5. **Three critical flows, three intents.**
   - SSH with an obsolete cipher from a hosting-provider address: five root login attempts closed in pre-authentication within seven minutes, matching an automated brute-force bot (T1110).
   - HTTP to nginx requesting the Tomcat manager path, with a zgrab User-Agent and a 404. An automated probe for default-credential admin consoles (T1190 context). It failed because no Tomcat runs on the host.
   - SMB on 445 from a masscan-flagged source: one 54-byte packet and no data exchange. Discovery of open SMB (T1046). The host runs Samba, and no SMB users existed.
6. **Exposure check from outside.** An external TCP service scan from a separate network showed 21, 22, 80 and 5000 open. Ports 139 and 445 were filtered from that network, yet the VM reached its own public 139 and 445. The drop occurred on the client-side network, not in the cloud firewall.

**Figure 1.** Alerts Explorer, All tab, last day: warning 11,818, error 25,200, critical 451, emergency 36.
**Figure 6.** Security-group inbound rules (SSH, HTTPS, all UDP, HTTP, SMB and all TCP, each from 0.0.0.0/0). Cropped to the rule table.

## Detection
- ntopng filters: Severity at or above Error; Application equals SSH; Severity equals Critical over the last-day window; score-sorted flows with alert text in the details card.
- Correlation: match each flow's source port and time against sshd and nginx logs. This is how the three critical flows were classified.
- Enrichment: RDAP for ownership, and ntopng's blocklist markers.
- Consistency: the REST API returned 451 records for the same filter as the GUI count.

## Mitigation and hardening
- Restrict the security group to SSH from one administrator address, and publish only 80 and 443.
- Remove unused services (FTP, SMB) from the sensor (CM-7).
- Keep SSH key-only, and add rate limiting or a failed-login blocker.
- Forward ntopng alerts to a SIEM with retention and a triage runbook. Keep known research scanners on an allow-list to cut triage time.

## Framework mapping

| MITRE ATT&CK | NIST SP 800-53 | Where it shows in the test |
|---|---|---|
| T1110 Brute Force | SI-4, AU-6 | SSH root and invalid-user attempts (Observations 2 and 5) |
| T1190 Exploit Public-Facing Application | SI-4, SC-7 | Tomcat manager probe against nginx (Observation 5) |
| T1046 Network Service Discovery | SI-4, CA-7 | Masscan-flagged SMB discovery; external port scan (Observations 5 and 6) |
| T1595 Active Scanning | SI-4, AU-2 | Internet-wide scanner traffic in the error band (Observation 1) |
| n/a | SC-7, CM-7 | Security-group scope and unused services on the sensor |

## Lessons learned
- Severity and score measure unusualness, not intent. Triage needs ownership data and host logs.
- An open sensor yields a usable sample, but it must be isolated from production.
- Verify exposure from more than one vantage point. A port that looks closed may be filtered on the client side.
- When GUI and API counts agree, the numbers can be reported with confidence.

## Skills demonstrated
Flow analysis, alert triage, cloud security-group review, log correlation, RDAP enrichment, exposure validation, detection-to-mitigation reasoning, technical reporting.

## Artifacts
- `README.md`: this write-up.
- `assets/`: `ntopng-alerts-explorer-last-day.png` (Figure 1) and `aws-sg-inbound-rules-open.png` (Figure 6, cropped).
- `configs/ntopng.conf.example`: the sensor's ntopng interface and port settings.
- Not shipped: flow tables and flow-detail screenshots (they list third-party source addresses), a critical-flow export, nmap output and VM logs (third-party addresses), a home-network scan capture, and the setup and scan scripts. Report figures 4 and 5 were not cleared for publication.
