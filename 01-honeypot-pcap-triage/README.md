# Honeypot PCAP Triage: SMB Remote Command Execution
> Triaged a 1,415-packet capture, found an SMB-based remote command session from one internal host to a Windows server, separated it from routine domain traffic, and mapped it to detection and containment controls.

| | |
|---|---|
| **Domain** | Network security: traffic analysis and threat triage |
| **Environment** | Kali Linux analysis VM (VMware Fusion), offline analysis of a challenge-set capture; no live targets |
| **Tools** | Wireshark (Capture File Properties, Protocol Hierarchy, Endpoints, Conversations, packet comments), IANA service-name registry |
| **Frameworks** | MITRE ATT&CK T1021.002, T1569.002, T1059.003, T1033; NIST SP 800-53 Rev. 5 SI-4, AU-6, AU-12, AC-4, AC-6, CM-7, SC-7 |

## Objective
Triage one assigned Ethernet capture from a honeypot-style challenge set: what happened, which hosts were involved, which traffic is baseline noise, and what a defender should detect and block. Analysis stays at indicator level; no command lines or payloads are reproduced.

## Lab setup
- Offline analysis only. The capture (pcapng, Ethernet, 1,415 packets over 115.2 s) was opened in Wireshark on an isolated Kali VM. Nothing was sent to the hosts it describes.
- Four RFC 1918 lab hosts: `192.168.1.161` (initiator), `192.168.1.46` (Windows SMB target), `192.168.1.195` (domain and RPC services), `192.168.1.1` (7 packets: name service plus one unidentified UDP flow).
- The capture file and challenge samples are not included in this repository.

## Observations
1. **Capture profile (Figure 1).** 1,415 packets, average 241 bytes, 16:04:29 to 16:06:24 local time (20:04 to 20:06 UTC).
2. **Protocol mix (Figure 2).** TCP carries 98.6% of packets. SMB2 (85.8%) and NetBIOS Session Service (87.5%) dominate; DCE/RPC is 3.3%, of which Service Control is 1.7%.
3. **Endpoints (Figure 3).** Every packet involves `192.168.1.46`. The initiator `192.168.1.161` appears in 1,300 packets, `192.168.1.195` in 108 and `192.168.1.1` in 7. All addresses are private, so no country-level geolocation is possible.
4. **Conversations (Figure 4).** 12 TCP and 8 UDP conversations. The busiest is TCP stream 7 between `.161` and `.46:445`: 994 packets, about 204 kB, 101.6 s. Conversations outnumber hosts because each SMB and RPC call uses its own source port.
5. **Session origin.** The first SYN (frame 86) comes from `.161` to `.46:445`, so the initiator is established from the handshake, not from the port list. SMB negotiation starts at frame 89.
6. **Remote command execution.** Frame 200 carries a RemCom-style command message that starts a command shell on `.46`. Frame 1257 carries an operator command into that shell, and frame 1264 returns the output of a Sysinternals logged-on-user utility (PsLoggedOn). Service-control calls travel over SMB on the `svcctl` named pipe.
7. **Service-level indicators.** Frame 155 contains the `RemComSvc` service name and RemCom stdin/stdout/stderr pipe names. These match PsExec- and Impacket-style remote execution, but pipe names alone do not prove a specific tool.
8. **Refused reverse attempts.** Three TCP attempts from `.46` to `.161` on ports 139 and 445 received reset responses and never established.
9. **Baseline traffic, excluded.** DNS (frames 49 to 50), LDAP and CLDAP (51 to 52) and mDNS (61) are name-service and discovery traffic that predates the session and does not involve `.161`. The RPC endpoint-mapper exchange on TCP 135 (frames 97 to 103), followed by a dynamic port (frame 104, TCP 49158), is normal RPC behaviour between `.46` and `.195`.

**Figure 1.** Capture file properties: packet count, duration and encapsulation. The VM home-directory path line was cropped out.
![Capture file properties](assets/honeypot-capture-properties.png)

**Figure 2.** Protocol hierarchy: SMB2 and NetBIOS session traffic dominate the capture.
![Protocol hierarchy](assets/honeypot-protocol-hierarchy.png)

**Figure 3.** IPv4 endpoints: four private hosts and their packet counts.
![IPv4 endpoints](assets/honeypot-ipv4-endpoints.png)

**Figure 4.** TCP conversations: the busiest stream (994 packets) is the initiator's SMB session to the target.
![TCP conversations](assets/honeypot-tcp-conversations.png)

## Detection
- **Network.** Alert on any SMB session from a workstation to a server that performs a `svcctl` service-control bind or writes to `IPC$` or `ADMIN$`. Zeek SMB and DCE-RPC logs expose these fields; Suricata SMB and DCE-RPC rules can cover the same pattern.
- **Host (target).** Windows Event 7045 (System) and 4697 (Security) for service installation; Sysmon events 17 and 18 for creation and connection of named pipes with RemCom-style names; Security 5145 for access to `ADMIN$` and `IPC$`.
- **Baseline suppression.** Exclude DNS, LDAP and endpoint-mapper flows between clients and domain controllers, so the workstation-to-server SMB path is the only remaining high-priority flow.

## Mitigation and hardening
- **Segmentation.** Permit SMB (445), NetBIOS (137 to 139) and the RPC endpoint mapper (135) only from administration hosts, not between workstations and servers.
- **Least privilege.** Remove local-administrator rights from standard users, give each host a unique local administrator password, and restrict remote use of local admin accounts.
- **Protocol hygiene.** Disable NetBIOS over TCP/IP where unused, require SMB signing and disable SMBv1.
- **Logging.** Forward Security, System and Sysmon logs to the SIEM with rules for events 7045 and 4697 and the pipe names above.

## Framework mapping

| MITRE ATT&CK | NIST SP 800-53 Rev. 5 | Where it shows in the lab |
|---|---|---|
| T1021.002 Remote Services: SMB/Windows Admin Shares | SC-7, AC-4 | SMB2 session from `.161` to `.46:445`, frames 86 to 89 |
| T1569.002 System Services: Service Execution | CM-7, SI-4 | `svcctl` service control over SMB; RemComSvc names in frame 155 |
| T1059.003 Command and Scripting Interpreter: Windows Command Shell | AU-12, SI-4 | `cmd.exe` launched through the remote shell, frame 200 |
| T1033 System Owner/User Discovery | AU-6 | Logged-on user enumeration output returned, frames 1257 and 1264 |

## Lessons learned
- **Baseline before hunting.** Name-service and RPC flows look unusual in an endpoint list, but only the SMB path to `.46` carried command activity.
- **Direction comes from the handshake.** The first SYN settles which host initiated the session; port numbers alone do not.
- **Dynamic ports are not automatically malicious.** The RPC endpoint mapper explains the random high port in frames 97 to 104.
- **Private addresses cannot be geolocated.** Attribution from this capture needs host logs or public addressing.
- **Use AI assistance as a hypothesis aid.** An assistant given the triage findings identified SMB remote execution but could not name the tool; the tool-level indicator came from frame 155. Keep a frame number beside every claim.

## Skills demonstrated
Wireshark, PCAP triage, SMB2 and DCE-RPC analysis, NetBIOS and LDAP analysis, TCP handshake analysis, indicator extraction, lateral-movement detection, MITRE ATT&CK mapping, SIEM event mapping, evidence documentation.

## Artifacts
- `README.md` (this report)
- `assets/` four cleared figures (capture properties, protocol hierarchy, IPv4 endpoints, TCP conversations)
- Not included: the packet-comment screenshot (it reproduces a command line) and the capture file (challenge sample).
