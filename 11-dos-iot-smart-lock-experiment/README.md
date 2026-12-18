# Availability Test on a Consumer Smart Lock over Bluetooth Low Energy
> A stress pattern of repeated BLE GATT writes from a second client stalled the vendor app's unlock function on a consumer smart lock for the length of the test. The lock stayed locked and recovered without a reset. The results point to BLE command-path authentication, rate limiting, firmware lifecycle, and a tested manual override as the controls that matter.

| | |
|---|---|
| **Domain** | IoT and embedded security: Bluetooth Low Energy availability, physical access control |
| **Environment** | Isolated test on a consumer smart lock fitted to a non-essential door owned by the author. Kali Linux VM on an Apple-silicon host with a USB Bluetooth adapter; a smartphone running the vendor app as the legitimate client |
| **Tools** | BlueZ `bluetoothctl` and Bettercap (BLE discovery, as named in the report), nRF Connect (GATT inspection), Python with the Bleak BLE client library (custom stress test) |
| **Frameworks** | MITRE ATT&CK T1499 (closest enterprise technique; no BLE-specific technique exists); NIST SP 800-53 Rev. 5 SC-5, SI-2, SI-4, CM-8, CP-10; NIST SP 800-213 and NIST IR 8259 (IoT context) |

## Objective
Test whether abnormal BLE traffic from a second client affects the availability of a consumer smart lock's mobile unlock function, whether the lock fails safe, and whether service returns without intervention. The test was about availability, not bypassing the lock. No unlock was attempted outside the legitimate app.

## Lab setup
- **Target:** one consumer smart lock on a non-essential door, owned by the author. The device's make and model are withheld.
- **Legitimate client:** the vendor's smartphone app, used for the baseline and the recovery check.
- **Test client:** a Kali Linux VM with a USB Bluetooth adapter passed through, within radio range of the lock.
- **Range:** BLE discovery showed the lock at about −70 dBm, which confirms that an attacker must be physically nearby.

## Observations
| Condition | App unlock result | Notes |
|---|---|---|
| Baseline | Success, about 3 s (estimated from notes) | Lock responds normally |
| During stress | No success during a 20 s recorded window; progress indicator remained | Test client logged a "Not connected" write error at a write counter of 10,931, so the link was unstable |
| After stop | Success, about 3 s (estimated) | No physical reset required |
| Lock state | Remained locked (per the author's notes) | Fail-secure behaviour; the recording shows app state, not the physical latch |

Key observations:
1. **Availability, not confidentiality, was affected.** The unlock function stalled under sustained write traffic, and the link dropped during the test.
2. **The failure was transient.** Normal operation returned after the traffic stopped, with no manual reset.
3. **The lock failed closed.** Users were blocked from entering during the disruption, which is safer than an unlocked door but still an outage for legitimate users.
4. **Limits.** One device, one trial, and times estimated from notes. The 20-second recording is an observation window, not an outage measurement. The internal cause was not determined, and other entry methods were not tested.

## Detection
- **BLE connection monitoring.** Where the lock has a gateway or the operator can run a BLE sniffer, track connection events and alert on rapid connect and disconnect cycles for a known device.
- **Write-rate baselines.** Alert on GATT write rates from a central that is not bonded to the lock, or from any client above the app's normal command rate.
- **Gateway and cloud logs.** If the vendor provides an audit log or hub, alert on repeated unlock timeouts and on unlock events without a matching owner action.
- **Health checks that exercise the command path.** A periodic, authorised unlock test (or a status read from the device) catches failures that an "advertising" check would miss.

## Mitigation and hardening
1. **Require authenticated, encrypted sessions for commands.** Verify that the lock accepts commands only from bonded clients over an encrypted link (LE Secure Connections), and that the command path itself requires authentication.
2. **Rate-limit and back off on the device.** A lock should throttle repeated commands and reset its BLE stack after a flood, rather than stalling.
3. **Track and patch firmware.** Record the firmware version, apply vendor updates, and require a security-update commitment before purchase (SI-2, CM-8).
4. **Fail-secure with a tested manual override.** Keep a mechanical key and a second unlock path that does not depend on BLE, and test it periodically (CP-2, CP-10).
5. **Segment the IoT path.** Put any hub or gateway on an IoT VLAN with no route to general user networks (SC-7). BLE itself is short range, so the segmentation applies to the gateway and cloud channel.
6. **Vendor due diligence.** Assess pairing model, disclosure process and update policy before deployment (SA-4). For fleet use, follow the IoT baseline in NIST SP 800-213 and NIST IR 8259.

## Framework mapping
| MITRE ATT&CK | NIST SP 800-53 Rev. 5 | Lab observation |
|---|---|---|
| T1499 Endpoint Denial of Service | SC-5 (denial-of-service protection), SI-4 (monitoring) | Unlock stalled under sustained GATT write traffic; the link dropped |
| No direct technique (supporting) | SI-2 (flaw remediation), CM-8 (component inventory) | Firmware version and vendor update path were not verified in the lab |
| No direct technique (supporting) | CP-2, CP-10 (contingency and recovery) | Lock stayed locked and recovered without reset; manual override is the continuity path |

## Lessons learned
- Physical access control depends on a wireless link. Design for both fail-secure behaviour and a manual override that works when the link does not.
- A device that advertises or accepts connections is not healthy. Test the command path that users depend on.
- A writable GATT characteristic is not a finding in itself. What matters is whether the command path authenticates the client and limits its rate.
- Document the evidence limits. One trial, estimated times and a recording of the app are not a measurement of outage duration.

## Skills demonstrated
IoT and BLE security assessment, GATT profile analysis, availability testing, fail-secure design, manual-override and contingency planning, IoT network segmentation, firmware lifecycle management, vendor due diligence, NIST SP 800-53 and SP 800-213 mapping, MITRE ATT&CK mapping, evidence-limited reporting.

## Artifacts
- `README.md`: this lab report.
- No code, media or assets are included. The stress-test script is excluded. The report's screenshots and recordings are embedded in the source PDF and cannot be extracted with the tools available, so no figures are shipped.
