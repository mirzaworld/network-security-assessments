# ARP Cache Poisoning and Cleartext HTTP Capture (Layer 2 MITM)
> Forged gateway ARP replies redirected one host's web traffic through a second host while the victim stayed online, and exposed a cleartext form POST to passive capture. The defensive takeaways are ARP-change detection, Dynamic ARP Inspection, client isolation and enforced HTTPS.

| | |
|---|---|
| **Domain** | Network security: Layer 2 (ARP), traffic analysis, MITM detection |
| **Environment** | Two macOS laptops on one private, phone-hosted Wi-Fi hotspot (RFC1918 172.20.10.0/28), isolated authorised test network; target limited to the victim host |
| **Tools** | Bettercap (ARP-spoofing module, as named in the report), Wireshark, `arp` table inspection |
| **Frameworks** | MITRE ATT&CK T1557.002, T1040; NIST SP 800-53 Rev. 5 SC-7, SC-8, SI-4 |

## Objective
Show how ARP cache poisoning lets an on-path host observe a victim's HTTP traffic, verify that the victim keeps working connectivity during the attack (so the user does not notice), and document what a defender can see and block. The test was scoped to a single authorised victim; no network-wide action was taken.

## Test setup
- **Attacker host:** macOS laptop on the hotspot, Wi-Fi interface capturing traffic in Wireshark.
- **Victim host:** second macOS laptop on the same hotspot, used as the authorised target.
- **Gateway:** the hotspot itself at 172.20.10.1.
- **Test service:** a public HTTP form endpoint, reached by the victim over plain HTTP. Its address is shown as 198.51.100.10 (redacted).
- **Addressing:** MAC addresses are replaced with documentation placeholders (02:00:00:00:00:01 attacker, 02:00:00:00:00:02 victim, 02:00:00:00:00:03 gateway).
- **Host firewall:** the attacker's host firewall initially blocked ICMP replies to the victim. It was switched off for the test window, which is itself a configuration risk worth noting.

## Observations
| Check | Before the attack | During the attack |
|---|---|---|
| Victim ARP entry for 172.20.10.1 | 02:00:00:00:00:03 (genuine gateway) | 02:00:00:00:00:01 (attacker) |
| Victim connectivity (ICMP to a public address) | Replies, no loss | Replies, no loss |
| HTTP form POST, plain HTTP | Not applicable | Readable in capture (field values visible) |
| Same form over HTTPS | Not applicable | Not readable in capture |

Key evidence points:
1. The victim accepted the forged gateway binding and kept full connectivity, so the attack was silent from the user's side.
2. The capture holds 343 packets: 319 ARP frames (the poisoning and replies) and 24 TCP segments of one HTTP connection. The POST body is readable in the clear.
3. The browser first used IPv6, which the IPv4 poisoning did not cover, so the victim was limited to IPv4 to reproduce the interception. Real networks with unmanaged IPv6 have the same gap.
4. When the browser used HTTPS, the form contents were absent from the capture. Transport encryption, not the ARP attack itself, was the control that mattered.

Figures: the before/during ARP-table screenshots and the Wireshark packet screenshot are withheld. Terminal prompts show the operator's account and host name, and the packet view shows the form's personal data. The sanitised capture and the table above carry the same evidence.

## Detection
Recommended monitoring, as a defender would deploy it. The test itself used Wireshark and manual ARP-table checks.
- **Gateway binding change:** alert when the MAC bound to the gateway IP changes. arpwatch raises a "changed ethernet address" event for exactly this case. Observed in the test as the 172.20.10.1 entry changing from the hotspot MAC to the attacker MAC.
- **Packet-level triage:** in Wireshark, the `arp.duplicate-address-detected` filter and a count of unsolicited ARP replies per source MAC expose the attack traffic quickly. The 319 ARP frames in the capture are the signature to baseline against.
- **Cleartext credential exposure:** a network sensor flagging `application/x-www-form-urlencoded` POSTs with password or personal-data fields to plain HTTP surfaces the same leak in production.
- **Switch-side logs:** DHCP-snooping and DAI violation counters on managed switches (see Mitigation) turn this into a logged, attributable event.

## Mitigation and hardening
1. **Dynamic ARP Inspection with DHCP snooping** on access switches. ARP replies that do not match the snooping binding table are dropped and logged. This is the control that stops the attack at the port.
2. **Static ARP entries** for critical gateways and servers on hosts where DAI is unavailable. Useful for small, fixed segments; hard to maintain at scale.
3. **Client isolation (AP isolation or private VLANs)** on Wi-Fi and hotspot-style networks, so hosts cannot reach each other at Layer 2. The hotspot in this test offered no isolation.
4. **Enforce HTTPS with HSTS** on every site that accepts form data. The HTTPS form was unreadable in the capture, which is the cleanest observed mitigation.
5. **IPv6 hygiene:** RA Guard and ND inspection, or disable unused IPv6 on segments. The IPv6-first path showed that an IPv4-only defence leaves a gap.
6. **Keep host firewalls enabled.** The temporary firewall change needed for the test should be reverted and logged.

## Framework mapping
| MITRE ATT&CK | NIST SP 800-53 Rev. 5 | Where it shows in the test |
|---|---|---|
| T1557.002 ARP Cache Poisoning (under T1557 Adversary-in-the-Middle) | SC-7 (boundary and segment protection), SI-4 (monitoring) | Victim's gateway ARP entry changed from hotspot MAC to attacker MAC; connectivity preserved |
| T1040 Network Sniffing | SC-8 (transmission confidentiality and integrity), SC-8(1) (cryptographic protection) | Form field values readable in the HTTP capture; HTTPS capture unreadable |

## Lessons learned
- A silent MITM is easy on a flat Layer 2 network: the victim stayed fully connected. Detection has to come from the network side (ARP-binding changes, DAI drops), not from user symptoms.
- A protocol-level control (HTTPS) defeated the capture even though the ARP poisoning succeeded. Defence in depth needs both layers.
- Dual-stack hosts can route around an IPv4 control. Check IPv6 exposure whenever an IPv4 mitigation is reported as working.
- Turning off a host firewall to make a test work is a finding in its own right. Record it and restore it.

## Skills demonstrated
ARP spoofing analysis, Layer 2 MITM detection, Wireshark protocol analysis, cleartext-credential exposure review, DAI and DHCP snooping, static ARP, client isolation, network segmentation, HTTPS/HSTS enforcement, MITRE ATT&CK mapping, NIST SP 800-53 mapping, technical write-up.

## Artifacts
- `README.md`: this report.
- `captures/arp-poisoning-http-form-sanitised.pcap`: the 343-packet capture from the test (31 KB). Sanitised: form field values replaced with `[REDACTED]`, the public service address and Host header replaced with documentation values, device MACs replaced with placeholders. Checksums were recomputed, and packet count and lengths are unchanged.
