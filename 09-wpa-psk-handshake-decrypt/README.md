# WPA2-PSK Handshake Analysis and Passphrase Exposure (Offline)
> Analysed a captured WPA2-PSK four-way handshake, showed that a dictionary-word passphrase can be recovered offline within minutes on commodity hardware, and used the recovered key to decrypt protected traffic. The defensive lessons are passphrase strength, WPA3-SAE, 802.1X, PMF, and wireless monitoring.

| | |
|---|---|
| **Domain** | Wireless network security (802.11 WPA2-PSK), traffic analysis |
| **Environment** | Isolated, offline analysis on a Kali Linux VM using a supplied capture of a WPA2-PSK network; no live network was attacked |
| **Tools** | Wireshark (802.11, EAPOL and decryption analysis), aircrack-ng (offline passphrase verification, as named in the lab report) |
| **Frameworks** | MITRE ATT&CK T1110.002, T1040; NIST SP 800-53 Rev. 5 AC-18, IA-5, SC-13, SI-4 |

## Objective
Understand what a passive observer can learn from a WPA2-PSK network, how exposed the passphrase is to offline guessing, and which controls remove that exposure. The lab was analysis-only. The passphrase, derived key and capture file are withheld.

## Lab setup
- **Input:** a supplied capture containing beacon frames and a complete four-way handshake for one WPA2-PSK network, plus a PMKID.
- **Analysis host:** Kali Linux VM with Wireshark for frame-level review and aircrack-ng for offline verification.
- **Wordlist:** a public common-word list of about 14.3 million entries.
- **Scope:** no transmission toward a live network. All work was offline against the capture.

## Observations
| Step | Result | Evidence |
|---|---|---|
| Network identification | The SSID is broadcast in clear in every beacon frame. | Figure 1 |
| Handshake capture | The capture holds all four EAPOL key messages of one client-AP exchange, and the AP advertises a PMKID. | Figure 2 |
| Offline passphrase guessing | A dictionary-word passphrase in a public list was recovered offline within minutes, on commodity hardware. | Text (aircrack-ng result) |
| Verification | The recovered passphrase was re-checked against the capture and accepted. | Text |
| Decryption | With the passphrase, protected frames decrypted. A DHCP request in the capture became readable. | Figure 3 |

Key observations:
1. **The handshake is enough to attack offline.** A passive observer needs no interaction with the network. Capturing the exchange once is sufficient to test guesses at leisure.
2. **Dictionary words fall in seconds to minutes.** The passphrase was a single common word, so it sat in a public list. The attack's cost scales with the wordlist, not the network's size.
3. **Passphrase compromise is retrospective.** Anyone who records a handshake and later learns the passphrase can decrypt that old traffic. WPA2-PSK has no forward secrecy.
4. **The SSID is a salt, not a secret.** The PSK is derived with PBKDF2 using the SSID as salt (4,096 iterations). A common SSID lets an attacker precompute tables for popular passphrases, which is a reason to prefer unique SSIDs. It is not a substitute for a strong passphrase.

## Detection
WPA2-PSK handshake capture by a passive observer leaves no trace on the air. Detection therefore focuses on preconditions and on the network's own logs.
- **Wireless IDS/WIPS:** alert on rogue or unknown BSSIDs and SSIDs, including copies of the organisation's SSID (an evil-twin pattern).
- **Deauthentication and disassociation bursts:** repeated forged management frames are a common step to force a client to reconnect and re-run the handshake. Alert on rates above a baseline per BSSID.
- **Repeated four-way handshakes:** flag several full EAPOL exchanges for one client in a short window, and handshake traffic from unexpected radios.
- **Controller and AP logs:** forward authentication failures, association churn and channel-level anomalies to the SIEM for review.

## Mitigation and hardening
1. **WPA3-SAE for personal networks.** The SAE exchange resists offline dictionary guessing against a captured handshake. Where legacy clients require it, keep WPA2 transition mode short-lived, since it allows downgrade.
2. **WPA2/WPA3-Enterprise (802.1X with EAP-TLS or PEAP).** Each user or device has its own credential, the client validates the server certificate, and no shared passphrase exists to recover.
3. **If a PSK must remain,** use a random passphrase of at least 20 characters from a password manager, never a dictionary word, and rotate it on role changes.
4. **Protected Management Frames (802.11w) set to required.** This blocks forged deauthentication and disassociation frames.
5. **WIDS/WIPS across all sites,** tuned to alert on rogue APs and management-frame floods, with alerts routed to the SOC.
6. **Segment wireless access.** Place Wi-Fi on its own VLAN with firewall rules toward internal zones, and restrict guest and IoT devices further.
7. **Encrypt above the link layer.** TLS on every application protects data from anyone who recovers the Wi-Fi key.

## Framework mapping
| MITRE ATT&CK | NIST SP 800-53 Rev. 5 | Where it shows in the lab |
|---|---|---|
| T1110.002 Password Cracking (offline) | IA-5 (passphrase strength), SC-13 (approved cryptography, WPA3-SAE) | Dictionary-word passphrase recovered offline from the handshake |
| T1040 Network Sniffing | AC-18 (wireless access), SC-8 (transmission protection), SI-4 (monitoring) | Passive capture of beacon and EAPOL frames; decryption of protected traffic |

## Lessons learned
- A WPA2-PSK handshake should be treated as a credential that can be cracked later. Passphrase length is the main control.
- The fix is in the protocol. WPA3-SAE and 802.1X remove the offline-guessing surface, which passphrase hygiene can only reduce.
- A PSK-holder can decrypt other clients' link-layer traffic once the key is known. Application-layer TLS is the backstop.
- Detection of passive capture is limited, so the monitoring investment belongs at the precursors (deauthentication, handshake churn, rogue APs).

## Skills demonstrated
802.11 frame analysis, WPA2-PSK handshake analysis, offline passphrase risk assessment, Wireshark EAPOL and decryption review, WPA3-SAE and 802.1X design, PMF and WIDS/WIPS control design, wireless segmentation, NIST SP 800-53 and MITRE ATT&CK mapping.

## Artifacts
- `README.md`: this lab report.
- `assets/wpa-beacon-ssid-field.png`: Figure 1. Beacon frame, SSID parameter set (cropped to the SSID tag; the BSSID pane is removed).
- `assets/wpa-eapol-four-way-handshake.png`: Figure 2. Four EAPOL key messages of one exchange (cropped to the packet list; the operator's terminal is removed).
- `assets/wpa-packet99-decrypted-dhcp.png`: Figure 3. Packet list showing the DHCP exchange that became readable after decryption (cropped to the packet list).
- Not shipped: the capture input, the wordlist, the recovered passphrase and key material, the verification outputs, and the other lab screenshots, which show the passphrase or key or the operator's account and host name.
