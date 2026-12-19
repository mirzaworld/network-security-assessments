# Firewall Rules: IPFire Ingress and Egress Policy
> Built and tested a GREEN/RED firewall policy on IPFire: default-deny forwarding, targeted egress rules, a host-group block, one source-restricted inbound forward, and a DHCP pool-exhaustion test that showed how an availability attack appears in the logs.

| | |
|---|---|
| **Domain** | Network security: perimeter boundary protection, egress control |
| **Environment** | IPFire 2.29 (aarch64) on VMware Fusion (Apple Silicon host). GREEN: isolated VMware network with Kali Linux clients. RED: uplink through a phone hotspot, with an external Kali client on the outside network |
| **Tools** | IPFire web GUI and logs, curl, ping, NetworkManager (nmcli), dhcpstarv and Yersinia (DHCP test) |
| **Frameworks** | NIST SP 800-53 SC-7, SC-7(5), AC-4, CM-7, SC-5, AU-6; MITRE ATT&CK T1498 (closest fit for DHCP exhaustion) |

## Objective
Enforce a policy between an internal GREEN segment and an untrusted RED segment. Each rule was checked twice: a positive test (allowed traffic works) and a negative test (blocked traffic fails and is logged). A third test measured how a DHCP pool shortfall degrades a segment.

## Test setup
- GREEN 192.168.156.0/24 on an isolated VMware network, with internal Kali clients.
- RED 172.20.10.4/28 on IPFire, DHCP from a phone hotspot (gateway 172.20.10.1). The external client (172.20.10.6) sits on the bridged outside network.
- The IPFire management UI is reachable from GREEN only.
- For a pool-exhaustion test the GREEN DHCP pool was reduced to six addresses (192.168.156.30 to .35).

## Observations
1. **The boundary works for routed traffic only.** An external ping to an internal client failed with 100% loss. Internal clients still pinged each other, because same-subnet traffic never crosses IPFire. A boundary firewall does not segment a shared subnet.
2. **Egress by port.** Outbound TCP 443 was allowed and TCP 80 was dropped. A plain HTTP request did not complete, while an HTTPS request to a university web server returned a response (Figure 6).
3. **Default deny breaks DNS first.** With forwarding set to Blocked, name resolution failed. Explicit UDP and TCP 53 rules to an external resolver restored it, and the log confirmed the allowed flows.
4. **Blocklist as one object.** The ten scanner addresses in scope were entered as host objects, grouped as "Shodan-Scanners", and blocked with one DROP rule (rule 8, Figure 24). Ten separate rules were not needed.
5. **One inbound forward, one source.** A non-standard RED port (223) forwards to internal SSH on port 22. Rule 9 (Figure 24) limits the source to the external client, so the service is reachable from one address only.
6. **DHCP exhaustion.** The pool was reduced to six leases. A first attempt with dhcpstarv timed out and IPFire logged bad UDP checksums. Yersinia DISCOVER traffic and six virtual NICs then filled the pool. A seventh client received no IPv4 address, and the DHCP log showed repeated DHCPDISCOVER from its MAC with "no free leases" (Figures 31 and 35). After the test stopped, a client received 192.168.156.31 again (DHCPACK).

**Figure 1.** IPFire main page: RED 172.20.10.4 connected, GREEN 192.168.156.100/24. Cropped to the browser window.
**Figure 6.** Outbound rules 1 to 3: SMTP blocked, HTTPS allowed, HTTP blocked. Cropped to the rule table.
**Figure 13.** Rules 1 to 5, including the outbound ICMP block (rule 4) and the block-all ICMP rule (rule 5). Cropped to the rule table.
**Figure 24.** Rules 8 and 9: the Shodan-Scanners block and the source-restricted SSH forward. Cropped to these two rows.
**Figure 31.** Dynamic leases .30 to .35 held by the six test clients; the pool is full.
**Figure 35.** DHCP log: repeated "no free leases" for one new client MAC.

## Detection
- Enable logging on every rule that matters. The IPFire firewall log then records each forwarded flow (FORWARDFW) and each DNAT for the inbound forward; the Shodan block and the default-deny drops are visible the same way.
- Lease exhaustion has a clear signature: a burst of DHCPDISCOVER from one MAC with "no free leases". Alert on pool utilisation at 100% and on repeated discovers from a single client.
- Any new port forward should appear as a change to the rule set and as new DNAT entries; review both.

## Mitigation and hardening
- Keep default-deny forwarding and allow by exception only (SC-7(5)).
- Limit DNS to the internal resolver. Permitting arbitrary external port 53 is a covert-channel path and should be closed in production.
- Source-restrict every inbound forward. Prefer a VPN to a port forward, and use key-only SSH on the target.
- Block outbound HTTP; allow HTTPS only where a business need exists.
- ICMP and other same-segment traffic needs host firewalls or switch-level controls, because the perimeter cannot see it.
- Size the DHCP pool to demand, reserve addresses for known hosts, and alert on utilisation. On production switches, add DHCP snooping and port security.
- Maintain the scanner blocklist as a named group with an owner and a review date.

## Framework mapping

| MITRE ATT&CK | NIST SP 800-53 | Where it shows in the test |
|---|---|---|
| n/a (policy control) | SC-7, SC-7(5) | Default-deny forwarding; explicit allows only (Figures 6, 13) |
| n/a | AC-4 | Directional control of HTTP, HTTPS, ICMP and DNS (Figures 6, 13) |
| n/a | CM-7 | Only required services allowed; SMTP egress blocked; one inbound forward |
| T1498 (closest fit) | SC-5 | DHCP pool exhaustion and availability loss (Figures 31, 35) |
| n/a | AU-6 | Firewall and DHCP logs used as the review evidence (Figure 35) |

## Lessons learned
- Rule order and defaults matter more than rule count. A default-deny policy is only as good as its list of explicit allows, and DNS was the first thing to fail.
- A perimeter firewall does not segment a shared subnet. Same-segment traffic bypasses it.
- Test negatives as well as positives. A dropped flow counts as verified only when the log shows it.
- Availability attacks leave strong log signatures. Pool utilisation is a monitored metric, not an afterthought.

## Skills demonstrated
Firewall policy design, default-deny rule sets, ingress and egress filtering, zone segmentation (GREEN/RED), port forwarding with source restriction, log-based verification, DHCP troubleshooting, VMware network design, test documentation.

## Artifacts
- `README.md`: this write-up.
- `assets/`: six screenshots (`ipfire-main-page-red-green.jpg`, `ipfire-http-https-rules.jpg`, `ipfire-icmp-block-rules.jpg`, `ipfire-ssh-forwarding-rule.jpg`, `ipfire-dhcp-dynamic-leases.jpg`, `ipfire-dhcp-no-free-leases-log.jpg`). Figures 1, 6, 13 and 24 are cropped to remove a Kali username and terminal windows; no other edits.
- Not shipped: 31 of the 37 report screenshots (client usernames in terminal prompts, third-party addresses, or overlapping windows that could not be cropped cleanly).
