# Network Security Labs: Defensive Analysis of Attacks and Their Controls
Fifteen lab write-ups that show how each attack looked from the defender's side: what was observed, how it was detected, and which controls stop it.

**Author:** Mirza Saad Ali Baig

## Highlights
- Triaged a 1,415-packet honeypot capture, isolated an SMB remote-command session from routine domain traffic, and mapped it to detection and containment controls (MITRE ATT&CK T1021.002, NIST SI-4, AU-6).
- Demonstrated ARP cache poisoning in a two-host lab with a cleartext form captured in transit, then documented ARP-change monitoring, Dynamic ARP Inspection and enforced HTTPS as the fixes (T1557.002, SC-8).
- Wrote 13 custom Suricata rules on IPFire, tested each with a trigger and a control, found five evasion gaps, and converted one detection from alert to inline drop (SI-4, SC-7).
- Ran a passive reconnaissance and exposure review of a consumer health-wearable company without touching its systems, reconciling 179 distinct subdomain names into a 14/30/90-day executive action plan (T1596, RA-5).
- Measured what network segmentation changed in a six-zone RFC 1918 plan, and triaged 451 critical NetFlow alerts from a deliberately exposed cloud sensor (SC-7, AC-4, SI-4).

## Projects
| # | Project | Focus | Key tools | Frameworks |
|---|---------|-------|-----------|------------|
| 01 | [Honeypot PCAP triage: SMB remote command execution](01-honeypot-pcap-triage/) | Traffic triage, threat separation | Wireshark | T1021.002, T1569.002 / SI-4, AU-6, AC-4 |
| 02 | [Baseline traffic triage: DNS, TLS and HTTP](02-wireshark-dns-traffic-analysis/) | Traffic baselining, egress monitoring | Wireshark display filters | T1071.004 / SI-4, SC-7, SC-8 |
| 03 | [Passive reconnaissance with SpiderFoot](03-spiderfoot-passive-recon/) | External footprint, attack-surface management | SpiderFoot, certificate transparency | T1596, T1590 / CM-8, RA-5 |
| 04 | [Internet exposure study: passive Shodan and Censys](04-org-b-shodan-exposure-study/) | Exposure management (aggregate only) | Shodan, Censys | T1596.005, T1190 / RA-5, CM-8, SI-2 |
| 05 | [Real-world reconnaissance Part I: passive OSINT](05-passive-osint-footprinting/) | Scope definition, domain enumeration | Amass, Assetfinder, SpiderFoot | T1590, T1593 / CM-8, RA-5, SC-7 |
| 06 | [Real-world reconnaissance Part II: exposure assessment](06-external-exposure-assessment/) | Executive risk communication | Gitleaks, RDAP, Wayback Machine | T1589.001, T1552.001 / IA-5, RA-5, AC-22 |
| 07 | [ARP cache poisoning and cleartext HTTP capture](07-arp-poisoning-mitm/) | Layer 2 MITM, detection | Bettercap, Wireshark | T1557.002, T1040 / SC-7, SC-8, SI-4 |
| 08 | [Online password guessing with bonus](08-online-brute-force-resilience/) | Authentication controls | Hydra, Hashcat | T1110.001 to .003 / AC-7, IA-5, AU-6 |
| 09 | [WPA2-PSK handshake analysis](09-wpa-psk-handshake-decrypt/) | Wireless passphrase strength, WPA3, 802.1X | Wireshark, aircrack-ng | T1110.002, T1040 / IA-5, SC-13, AC-18 |
| 10 | [Local DoS through SQLite write-lock contention](10-dos-gitea-sqlite-contention/) 🏅 ranked 3rd in cohort | Availability, database concurrency | Gitea, SQLite | T1499 / SC-5, SI-4, CP-10 |
| 11 | [Availability test on a BLE smart lock](11-dos-iot-smart-lock-experiment/) | IoT availability, fail-safe design | BlueZ, nRF Connect | T1499 / SC-5, SI-2, CM-8 |
| 12 | [Firewall rules lab: IPFire ingress and egress](12-firewall-policy-engineering/) | Boundary protection, egress control | IPFire | SC-7, SC-7(5), AC-4, CM-7 |
| 13 | [Network segmentation and zoning](13-network-segmentation-zoning/) | Zone design, reachability validation | nmap, tcpdump | SC-7, AC-4, SC-32, CM-7 |
| 14 | [Suricata on IPFire: custom detection and inline drop](14-ids-suricata-ipfire/) | IDS/IPS signature engineering | Suricata, IPFire IPS | T1190, T1110.001 / SI-4, SI-3, IR-4 |
| 15 | [NetFlow and ntopng monitoring of an exposed sensor](15-netflow-ntopng-monitoring/) | Flow monitoring, alert triage | ntopng, nmap | T1110, T1190, T1046 / SI-4, AU-6, CA-7 |

Each project folder contains a `README.md` (the lab report), an `assets/` folder for evidence figures where they could be cleared for publication, and, where relevant, sanitised `configs/` or `captures/`.

## Skills demonstrated
- **Attack-path understanding (for detection):** ARP spoofing and MITM, online password guessing, WPA2-PSK handshake analysis, local DoS and availability testing, BLE command-path stress
- **Detection and monitoring:** Suricata rule engineering and evasion testing, inline IPS drop, NetFlow and ntopng triage, traffic baselining, failed-authentication monitoring, ARP-change detection
- **Network architecture:** Layer 2 security, 802.11 security, zone and segmentation design, RFC 1918 address planning, DHCP, ingress and egress policy
- **Governance and risk (GRC):** NIST SP 800-53 Rev. 5 control mapping, MITRE ATT&CK mapping, exposure management, executive risk ranking, remediation planning
- **Reconnaissance and exposure management:** passive OSINT, certificate transparency, internet-scan indexes (methodology and aggregate reporting), attack-surface discovery
- **Tooling:** Wireshark and TShark, Suricata, IPFire, ntopng, SpiderFoot, Shodan, Python standard library (pcap parsing and verification)
- **Reporting:** precise, evidence-backed write-ups with figure captions, limitations stated, and sensitive values redacted

## Ethics & scope
All testing was performed in isolated lab environments, on owned devices, or on authorised targets within authorised training environments. No unauthorised systems were accessed. Real-organisation OSINT is limited to passive, publicly available sources and has been anonymised: the consumer health-wearable company is referred to as Org-A and the university as Org-B, and all hosts, domains, IP addresses and e-mail addresses in the write-ups are documentation placeholders. Attack commands, scripts, payloads, wordlists and recovered credentials are not reproduced; each write-up describes attack steps at a high level and focuses on detection and mitigation. Packet captures are excluded by default and only sanitised captures are included.

## Use
Shared for professional evaluation. All rights reserved; see [LICENSE](LICENSE).
