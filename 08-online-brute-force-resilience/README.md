# Online Password Guessing Against a Web Login
> Staged online password-guessing and offline hash recovery against an intentionally weak HTTP Basic-auth target. The run completed unchecked, which makes the lab a clean case for failed-authentication monitoring, lockout and rate limiting, MFA, and logging.

| | |
|---|---|
| **Domain** | Application authentication and identity; web-service security |
| **Environment** | Isolated lab: a web target behind HTTP Basic auth and a form login, reached from a Kali Linux VM and a macOS host that shared one NAT public address |
| **Tools** | Hydra (online guessing, named in the lab report), Hashcat (offline hash recovery), ExifTool (image metadata), Firefox, a common-password list |
| **Frameworks** | MITRE ATT&CK T1110.001, T1110.002, T1110.003, T1078; NIST SP 800-53 Rev. 5 AC-7, IA-2, IA-5, SC-8, AU-6, SI-4 |

## Objective
Measure how far an unthrottled online login can be pushed, which controls would have stopped it, and what the logs would show. Testing was scoped to one assigned target. Targets and addresses are replaced with placeholders in this write-up.

## Lab setup
- **Target:** a web application with two protected areas. The site root and the staged pages use HTTP Basic authentication over plain HTTP (port 80). Stage 2 sat behind a second Basic-auth realm.
- **Account source:** a public university staff directory, from which 105 unique institutional account names were collected. The names are not published here.
- **Network:** both the Kali VM and the host were behind one NAT address, so every request reached the target from a single source IP.

## Results
| Phase | Outcome | Requests | Duration (approx.) | Rate |
|---|---|---|---|---|
| Account discovery | 105 unique accounts from a public directory | n/a | minutes | n/a |
| Stage 1 spraying | 1 valid pair, found at about rank 5,100 of a 10,000-entry list | ~540,000 | 83 min | ~110 req/s |
| Stage 2 guessing | 1 valid pair in a 10,000,000-candidate set | ~4,990,000 | ~10 h 55 min | ~127 req/s |
| Bonus: archive recovery | Password recovered offline from a legacy hash | offline | seconds | n/a |
| Bonus: login guessing | Valid pair found after a prioritised ordering | ~750 | under 1 min | n/a |

Key observations:
1. **No effective throttling or lockout.** Both online runs completed at roughly 110 to 130 requests per second for hours. The target enforced no effective per-account or per-source limit.
2. **Common passwords succeeded.** The first valid credential appeared in the top 10,000 common passwords. A common-password blocklist would have removed it.
3. **Short random secrets fell within a working day.** A 7-character secret resisted only about 11 hours at a laptop-scale request rate.
4. **Credentials were exposed on every request.** Basic auth over plain HTTP sends the credentials with each request. Anyone on the path can read them without cracking anything.
5. **Weak legacy hashing enabled the bonus.** An LM-format hash protecting an archive was recovered in seconds. LM stores no case and splits the secret into two 7-character halves, so offline recovery is trivial.
6. **Hidden data is not secret.** The bonus hint sat in a file served to every visitor. Anything published on a web server should be treated as public.

Screenshots of the runs and credential views are not published. They show recovered credentials, the operator's public address and account names. The table above carries the evidence.

## Detection
- **Per-source failure rate.** Alert on a burst of 401 responses from one source (for example more than 20 in 5 minutes). Both stages would have tripped this within the first minute.
- **Spraying pattern.** Alert when one source fails against many distinct accounts with one or two attempts each. Per-account counters miss this pattern, and it is the signature of Stage 1.
- **Long-running sessions.** Flag sources that keep failing for hours. A 10-hour run is a clear anomaly.
- **Logging content.** Each event should record timestamp, source address, account name (or a hash of it), realm or path, and the result. Without these fields, the spraying and rate patterns cannot be reconstructed.
- **Caveat.** One NAT address carried all traffic. Per-IP banning would have blocked the whole shared network, so detections should combine source, account and time-window signals.

## Mitigation and hardening
1. **Account lockout with progressive delay (AC-7).** Lock or delay per account after repeated failures, with a reset path. Lockout alone does not stop spraying unless the threshold is low enough per account.
2. **Rate limiting** at the reverse proxy or WAF on every authentication endpoint, with separate limits per source and per account.
3. **Multi-factor authentication (IA-2(1)).** A recovered password would not have granted access without a second factor.
4. **Blocklist common and breached passwords and set a length minimum (IA-5(1)).** NIST SP 800-63B requires screening against breached and common-password lists and sets a minimum length: 8 characters when the password is paired with a second factor, and 15 when it is the only factor (SP 800-63B-4). The lab's 7-character secret falls below both.
5. **Retire HTTP Basic auth.** Use form or OIDC login over HTTPS only, with HSTS (SC-8, SC-8(1)).
6. **Disable legacy hash formats** (LM, NTLMv1) and use a modern, salted, memory-hard password hash for any stored secret.
7. **Keep secrets out of public assets.** No hints, archives or credentials in web-served files. Scan published content as part of release.
8. **Logging and review (AU-2, AU-6, AU-12).** Forward authentication logs to a SIEM, alert on the detections above, and retain them long enough for review.

## Framework mapping
| MITRE ATT&CK | NIST SP 800-53 Rev. 5 | Where it shows in the lab |
|---|---|---|
| T1110.001 Password Guessing | AC-7, SI-4 | Stage 2 guessing ran over 10+ hours without a lockout |
| T1110.003 Password Spraying | AC-7, AU-6 | Stage 1 swept 105 accounts with each candidate in turn |
| T1110.002 Password Cracking (offline) | IA-5, SC-13 | Bonus archive password recovered offline from a legacy hash |
| T1078 Valid Accounts | IA-2(1) | Valid credentials gave access to protected pages; MFA would have blocked it |
| Credentials in cleartext transport (supporting) | SC-8, SC-8(1) | Basic auth over plain HTTP sent credentials on every request |

## Lessons learned
- Lockout tuned for single accounts does not stop spraying. Detection has to look across accounts, not just per user.
- Common-password screening and a longer minimum length would have removed both primary wins.
- A shared NAT address makes IP-based blocking unreliable. Pair it with account-level signals.
- Legacy and hidden-data shortcuts are a common path to recovery. Treat every legacy format and every served file as a potential disclosure.

## Skills demonstrated
Password-guessing analysis, password spraying detection, HTTP Basic-auth risk assessment, offline hash weakness analysis (LM), credential exposure review, AC-7 lockout design, rate limiting, MFA, password policy (NIST SP 800-63B), SIEM alert design, authentication logging, MITRE ATT&CK and NIST SP 800-53 mapping.

## Artifacts
- `README.md`: this lab report, including the bonus section.
- No captures, configs or images are included. The source material contains live credentials and account identifiers that cannot be cleared for publication.
