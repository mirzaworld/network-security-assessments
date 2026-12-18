# Public Exposure Assessment and Executive Report (Part II)
> Ran a ten-source passive exposure review of a consumer health-wearable company (Org-A), ranked the exposures for an executive audience, and mapped each to an owner-level action on a 14/30/90-day plan. Public sources showed no compromise of the company's own systems.

| | |
|---|---|
| **Domain** | Network security: external exposure assessment, executive risk communication |
| **Environment** | Kali Linux lab VM with Firefox; public web, web-archive, registry, regulatory, code-hosting and app-store sources only; no contact with company systems |
| **Tools** | SpiderFoot, search-operator queries, Gitleaks (GitHub history), FCC Equipment Authorization Search, LinkedIn, Wayback Machine, ICANN RDAP, Hudson Rock, Have I Been Pwned, Shodan (free lookup), Apple App Store lookup |
| **Frameworks** | MITRE ATT&CK T1589.001, T1552.001, T1078, T1566, T1596.005, T1593, T1591; NIST SP 800-53 IA-2, IA-5, AC-22, CM-5, SA-9, AT-2, RA-5 |

## Objective
Turn passive, public-source evidence into an executive decision document: what an outsider can establish, which exposures matter most to members and the business, and which owner should act by when. The emphasis is on the controls that remove each exposure.

## Lab setup
- Ten passive tools, each covering a different category of public information, plus extra tools to cross-check results. Coverage spans about 30 years of records.
- Method rule, as the report states it: every lookup read records held by third parties, and nothing was sent to the company's systems. Archived pages were read on the archive site only.

## Observations
Category-level findings, ranked by likely harm:

1. **Critical: customer credentials captured by malware.** Infostealer logs hold company login credentials from thousands of customer devices, mostly captured on checkout pages. European storefronts account for a large share, which raises GDPR questions. No staff accounts appear, and no breach of the company itself is listed.
2. **High: internal material in a public archive.** A support-staff article on a sensitive product topic remains in a web archive. An archived password-reset URL carried personal data. The review did not use it.
3. **High: domain control rests on two accounts.** A registrar account and a DNS-provider account together control every web and email path. The domain has registrar locks but no registry lock, and its DNS records are not digitally signed.
4. **Medium: development systems named publicly.** Public notes and certificate records name development systems, and all of the named systems were still visible on the review date. Some pre-launch names appear in certificate transparency.
5. **Medium: historical credential in public code.** A chat-integration credential was committed to a public repository history in 2016, and no cancellation is on record. Staff addresses also appear in commit metadata.
6. **Medium: regulatory filings reveal engineering detail.** Device approvals show a product family and test-mode behaviour. Some files carry a confidential label, and device photographs are scheduled for public release after a confidentiality period.
7. **Medium: possibly unused third-party reference.** A subdomain still points to a sales-email provider, with no certificate issued since late 2025.
8. **Lower: recruiting and campaign surface.** Heavy hiring and promotions give impersonators believable pretexts.
9. **Strengths.** A CDN hides origin servers, one identity host is the only public staff sign-in page, and forged domain email is rejected.

## Detection
- Monitor infostealer and breach-intelligence feeds for the company's customer-login domains, and alert on new entries.
- Alert on reset-flow bursts, registrar or DNS-provider changes, and new certificates for owned names.
- Run secret scanning with push protection on every repository, and review existing history.
- Re-check the organisation's own archived URLs on a schedule, and watch app stores for copies of the official listing.

## Mitigation and hardening
Prioritised to match the report's plan:
- **Next 14 days:** screen new passwords against known-compromised lists at sign-in and checkout (IA-5). Sign members out everywhere after a reset. Ask the archive operator to remove the internal article and the reset URL. Confirm the 2016 integration credential is revoked and record the date.
- **Next 30 days:** add a registry lock and hardware security keys on registrar and DNS accounts (IA-2, CM-5). Test and enable DNSSEC. Replace named registry contacts with role mailboxes. Remove the unused third-party reference. Publish a security contact file and a disclosure page that uses common search terms.
- **Next 90 days:** offer passkeys or two-step sign-in to members and require it for staff (IA-2). Make reset links single-use, short-lived and free of personal data. Move staff-only help-centre articles behind sign-in (AC-22). Review outside providers that use the company's name each year (SA-9).

## Framework mapping
| ATT&CK | NIST SP 800-53 | Where it shows in the lab |
|---|---|---|
| T1589.001 (credentials) | IA-5 | Infostealer-log exposure of customer logins |
| T1078 (valid accounts) | IA-2, IA-5 | Reuse risk for captured logins; staff sign-in host |
| T1552.001 (credentials in files) | IA-5, SA-11 | 2016 integration credential in public repository history |
| T1566 (phishing) | AT-2 | Fake-recruiter, supplier and promotion pretexts |
| T1596.005 (scan databases), T1593 | RA-5, CM-5 | Shodan lookups, archive and certificate review |
| T1591, T1589.002 (email addresses) | AC-22 | Public profile, staff addresses in registries and commit metadata |

## Lessons learned
1. **Exposure is not confined to the perimeter.** The perimeter was strong. The gaps were in customer devices, archives, code history, regulatory filings and supplier references.
2. **Archives keep what organisations remove.** Removal is an active request and needs monitoring to confirm it worked.
3. **Report categories, not specifics.** Executives need enough to decide, not the sensitive material itself.
4. **Make recommendations owner-specific.** Each action has an owner, a deadline and a success measure.
5. **Passive evidence supports a risk statement, not a conclusion of compromise.** The report states this limit explicitly.

## Skills demonstrated
External exposure assessment, passive OSINT, infostealer-log interpretation (defensive), certificate and registry analysis, executive risk communication, control mapping to NIST 800-53 and ATT&CK, remediation planning.

## Artifacts
- `README.md`: this write-up.
- No images are shipped. The report's exhibits are raw third-party lookup captures holding customer, staff and credential-related data. They could not be cleared, so they are withheld.
