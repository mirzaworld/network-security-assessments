# Network Segmentation and Zoning: Flat Versus Routed Address Plan
> Designed a six-zone RFC 1918 address plan inside a /16 and measured what segmentation changed: local discovery was contained, but cross-zone reachability stayed open until an explicit policy was applied.

| | |
|---|---|
| **Domain** | Network security: segmentation, zone design, reachability validation |
| **Environment** | Single Kali Linux VM on VMware Fusion (Apple Silicon). Zones built as Linux network namespaces joined by a router namespace; no physical hardware |
| **Tools** | Test harness for namespace build and reachability matrix, nmap, arp, traceroute, tcpdump, ping |
| **Frameworks** | NIST SP 800-53 SC-7, AC-4, SC-32, CM-7; MITRE ATT&CK T1018, T1046, T1557.002 (analysis only) |

## Objective
Build an address plan for six populations with 30% growth headroom, validate it, then compare a flat network with a segmented one. The goal was to separate what subnetting achieves (broadcast containment) from what it does not (policy).

## Test setup
- Supernet 10.60.0.0/16 (RFC 1918), six zones, and one simulated outside host on a non-RFC 1918 benchmark range.
- The servers zone hosts a payroll file share on TCP 8080. The data is synthetic, but its fields use SSN-format values.
- Test sequence: flat build, then sweep and ARP check, then segmented build, then finance sweep and traceroute, then reachability matrix, then route-based containment of the guest zone, then matrix diff.

**Address plan.** Each subnet is the smallest mask that holds the device count plus 30%.

| Zone | Devices | Need with 30% growth | CIDR | Usable | Gateway |
|---|---|---|---|---|---|
| guest | 3,800 | 4,940 | 10.60.0.0/19 | 8,190 | 10.60.0.1 |
| faculty | 1,200 | 1,560 | 10.60.32.0/21 | 2,046 | 10.60.32.1 |
| iot | 450 | 585 | 10.60.40.0/22 | 1,022 | 10.60.40.1 |
| finance | 90 | 117 | 10.60.44.0/25 | 126 | 10.60.44.1 |
| research | 60 | 78 | 10.60.44.128/25 | 126 | 10.60.44.129 |
| servers | 24 | 32 | 10.60.45.0/26 | 62 | 10.60.45.1 |

Justification for the tightest cases: guest needs 4,940 usable addresses, and a /20 gives only 4,094, so /19 is the minimum. Finance needs 117, and a /26 gives only 62, so /25 is required.

## Observations
1. **A flat network leaks discovery.** One ARP-based sweep from a guest host found 13 responsive addresses: the 12 test hosts plus the gateway. The guest then read the payroll file over HTTP without credentials. No password was guessed and no vulnerability was exploited; the weakness was the design.
2. **Segmentation contains broadcast domains.** The same sweep from a finance host found three addresses: the gateway and two finance hosts. Traffic to the servers zone crossed one routed hop. A capture on a faculty host recorded no ARP or ICMP packets while the guest zone was swept.
3. **Reachability did not improve.** The post-segmentation matrix stayed fully open. Every zone, including the outside host, could reach the payroll service on TCP 8080. The router had routes but no rules.
4. **Route removal is blunt containment.** Removing the guest zone's routes isolated the guest completely. Faculty, IoT, Finance and Research still read payroll, and they legitimately need some internal reachability. A route cannot express "finance may reach payroll on 8080, and nothing else".
5. **Same-subnet threats bypass the router.** Hosts in one zone talk directly at layer 2. An attacker already in the IoT zone can still target a neighbouring IoT device, and no routing change stops that.

## Detection
- Layer 2: unexpected ARP replies or changed MAC bindings within a zone. Dynamic ARP inspection at the switch would log and drop spoofed replies.
- Layer 3: deny logs at zone boundaries. For the payroll service, access logs showing requests from outside the finance allow-list.
- Baseline the reachability matrix and alert on change. The matrix diff used in this test is itself the detection technique.

## Mitigation and hardening
- Default-deny between zones. Allow finance to reach payroll on TCP 8080 only, and restrict the service to finance and HR roles.
- Apply layer-2 controls to guest and IoT ports: port isolation or private VLANs, DAI, and 802.1X or NAC.
- Require authentication on the payroll file share and remove anonymous directory listing.
- Host firewalls on the servers zone, and a sizing review when growth exceeds the 30% allowance.

## Framework mapping

| MITRE ATT&CK | NIST SP 800-53 | Where it shows in the test |
|---|---|---|
| T1018 Remote System Discovery | SC-7 | Flat sweep found 13 hosts; segmented sweep found 3 (Observations 1 and 2) |
| T1046 Network Service Discovery | AC-4 | Payroll reachable from every zone on TCP 8080 (Observation 3) |
| T1557.002 ARP Cache Poisoning (analysis only, not executed) | SC-32 | Subnet versus zone distinction; same-subnet threat (Observation 5) |
| n/a | CM-7 | Unneeded reachability to the file share removed by the route and policy changes |

## Lessons learned
- A subnet is an addressing construct and a zone is a policy boundary. A zone needs both a subnet and an enforcement point.
- Choose masks from demand times 1.3, then let a validator check overlaps and network boundaries.
- Measure before and after with the same matrix. A diff is the simplest proof of what changed.
- Layer-2 threats need layer-2 controls. A router cannot filter a conversation that never reaches it.

## Skills demonstrated
VLSM address planning, zone design, reachability testing, ARP and traceroute analysis, packet-capture validation, policy reasoning, technical reporting.

## Artifacts
- `README.md`: this write-up.
- No images or configs are shipped. Every screenshot shows the author's full name in the run banner and the test username in terminal prompts. Third-party scaffold scripts and the reference network diagram are not included.
