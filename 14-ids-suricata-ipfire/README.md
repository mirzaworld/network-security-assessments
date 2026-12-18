# Suricata on IPFire: Custom Detection, Evasion Testing and Inline Drop
> Wrote 13 custom Suricata rules on an IPFire appliance, tested each with a trigger and a control, found five evasion gaps, and converted one detection from alert to inline drop.

| | |
|---|---|
| **Domain** | Network security: intrusion detection and prevention, signature engineering |
| **Environment** | IPFire 2.29 (Core Update 205) on VMware Fusion (Apple Silicon). Suricata 8.0.7 with IPS on RED and GREEN. Kali Linux client on GREEN |
| **Tools** | Suricata (rule engine, fast.log), IPFire IPS GUI and system logs, curl, dig, netcat, nmap (one scan trigger), SSH |
| **Frameworks** | NIST SP 800-53 SI-4, SI-3, SC-7, AU-6, IR-4; MITRE ATT&CK T1190, T1110.001, T1046, T1595.002, T1071.001 |

## Objective
Show that each signature fires on its trigger and stays silent on a control, and document what it cannot see. Then test evasion variants and move one rule to prevention.

## Lab setup
- IPFire between GREEN (internal Kali client) and RED, with IPS enabled on both interfaces. A free ruleset provider unlocked the IPS settings, but no vendor categories were enabled, so every alert came from local rules.
- Test targets were a public vulnerable web application and a public HTTP test service. The configs show them as example.com placeholders.
- Each reload was checked in the IPS system log ("0 rules failed"), and `fast.log` was tailed during every test.

## Observations

| SID | Detects | Logic | Result |
|---|---|---|---|
| 1000001 | ICMP echo with a lab marker | `itype:8` plus content | 3 alerts for 3 requests; 6 without `itype` (requests and replies) |
| 1000002 | DNS query for a watched domain | `dns.query`, dot-prefixed, end-anchored | Fired on the watched name; silent on control and look-alike |
| 1000003 | Host header for a watched domain | `http.host`, end-anchored | Fired; one page load gave 7 alerts (no threshold). Commented out afterwards |
| 1000004, 1000005 | Scanner User-Agent (sqlmap, Nikto) | `http.user_agent`, `nocase` | Fired on the tool UAs; curl's UA silent |
| 1000006 | SQL injection keywords in URI | `http.uri`, `nocase`, `distance:0` | Fired on both encodings; missed the POST-body variant |
| 1000009 | Path traversal to a system file | `http.uri` (normalised) | Fired on plain and percent-encoded forms |
| 1000011 | Script tag in POST body | `http.method` plus `http.request_body` | Fired; silent on benign form data; missed the URL-encoded body |
| 1000012 | Login brute force on one path | `detection_filter` 10 per 60 s | 5 alerts for 15 attempts (11 to 15) |
| 1000013 | HTTPS to a watched name | `tls.sni`, start- and end-anchored | Fired on SNI; silent on another name |
| 1000014 | Outbound SYN scan to one destination | `flags:S,12`, threshold 21 per 10 s | One alert per scan run; silent on a single connection |

**Findings**
1. **Normalisation decides matches.** Percent-encoded spaces matched a space-based rule, while a literal "+" did not, although the target decoded it as a space. The IDS and the application saw different requests.
2. **Buffer choice matters.** The normalised URI buffer caught both traversal encodings; the raw buffer caught only the literal form.
3. **Thresholds need time discipline.** A control sent inside the 60-second window counted as attempt 16 and alerted.
4. **TLS exposes the hostname only.** The SNI is visible; path, headers and body are not, so one article on a site cannot be matched.
5. **Alerts carry the pre-NAT source.** Alerts named the internal GREEN host, so per-host thresholds work.

**Evasion testing (Part 5)**
- E1, mixed case with an inline SQL comment: detected (`nocase` and `distance` tolerate both).
- E2, percent-encoded keyword: detected after normalisation.
- E3, same keywords in the POST body: missed, because the rule inspects only the URI.
- E4, URL-encoded form body: missed, because the body buffer is not normalised.
- E5, alternate XSS vector with no script tag: missed, because the signature matches one payload, not the class.

**Detect to prevent.** Rule 1000006 was copied as a drop rule (SID 1000015). The malicious request timed out at the client, and `fast.log` recorded a `[Drop]` for the SID. A control request still returned normally. The drop rule was then removed and the alert rule restored, so the lab ended in detect mode.

## Detection
- Verify every reload: "rules failed" must read 0.
- Triage `fast.log` by SID. Each match carries source, destination, timestamp and message.
- Repeated single-keyword hits with no matching body hit point to bypass attempts the rule set does not cover.

## Mitigation and hardening
- Inspect HTTP request bodies for SQL injection keywords, and URL-decode body buffers used for XSS and SQLi.
- Detect XSS by its building blocks (event-handler attributes, `javascript:` scheme), not one tag.
- Use normalised buffers for attack content, and keep raw-buffer rules for encoding anomalies.
- Test drop rules offline, then promote them only after control traffic shows no false positives.
- Decide the TLS policy at the boundary. SNI allow or deny is available now; full inspection is a separate design decision.

## Framework mapping

| MITRE ATT&CK | NIST SP 800-53 | Where it shows in the lab |
|---|---|---|
| T1190 Exploit Public-Facing Application | SI-4, SI-3 | SQLi, XSS and traversal rules (1000006, 1000009, 1000011) |
| T1110.001 Password Guessing | SI-4, AU-6 | Brute-force threshold rule 1000012 |
| T1595.002 Active Scanning: Vulnerability Scanning | SI-4 | Scanner User-Agent rules 1000004 and 1000005 |
| T1046 Network Service Discovery | SI-4, SC-7 | Outbound SYN scan rule 1000014 |
| T1071.001 Web Protocols | SC-7 | Host and SNI watch rules 1000003 and 1000013 (visibility, not a malware claim) |
| n/a | IR-4 | Inline drop of rule 1000006, then rollback |

## Lessons learned
- Test every rule with a trigger and a control. Controls expose over-broad matches.
- Most evasion gaps come from buffer choice and body handling, not weak keywords.
- Time-window rules need disciplined tests, or the control becomes part of the traffic.
- Write the rollback step before deploying a prevention rule.

## Skills demonstrated
Suricata rule authoring, IPS deployment on IPFire, detection validation (trigger and control), evasion analysis, buffer normalisation, TLS visibility analysis, alert triage, inline prevention and rollback.

## Artifacts
- `README.md`: this write-up.
- `configs/local.rules`: the final Part 5 ruleset (three test rules commented out, as in the lab). Domains and one destination address are placeholders; logic, SIDs and classtypes are unchanged.
- `configs/offline-rule-test-results.txt`: outcomes of the offline replay, including the 12 December rerun.
- `assets/`: IPS status and system-log rule-load screens, cropped to the browser window.
- Not shipped: 31 of 33 report screenshots (third-party addresses in alert lines, the client username, an SSH host fingerprint, or test values). Trigger commands are described, not reproduced. The shipped `configs/local.rules` keep the detection logic and SIDs; its match strings are signature content, and the two SQL-injection evasion variants (`-1 union`, `-1+union`) are the only attack-specific fragments, flagged for owner review.
