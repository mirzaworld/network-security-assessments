# Local Denial of Service Through SQLite Write-Lock Contention (Self-Hosted Gitea)
> A local process holding a write transaction on a self-hosted Gitea database denied normal write operations and some authenticated pages for about 20 seconds per request, while the homepage stayed up. The report documents the failure mode, the limits of the evidence, and the monitoring that would have caught it.

> **Recognition:** ranked third by the instructor among the denial-of-service studies of a graduate network security cohort (December 2026).

| | |
|---|---|
| **Domain** | Availability and application security: denial of service, database concurrency |
| **Environment** | Self-hosted Gitea 28.4.0 on an Apple-silicon macOS host, bound to loopback, backed by a single-file SQLite database; owned system only |
| **Tools** | Gitea 28.4.0, SQLite, curl (HTTP probes), Safari (authenticated browser sessions), Python standard-library database client, `ps`/`lsof` for process inspection |
| **Frameworks** | MITRE ATT&CK T1499 (Endpoint Denial of Service); NIST SP 800-53 Rev. 5 SC-5, SI-4, AC-6, CP-10 |

## Objective
Demonstrate a local availability failure in a single-writer database backend, measure its effect on user-facing operations, and define the detection and hardening that a service owner needs. The test used only a loopback instance on a machine owned by the author. The attacker prerequisite was local access to the database file. No flooding, remote exploitation or third-party system was involved.

## Lab setup
- **Application:** Gitea 28.4.0 (commit recorded in the report), listening on 127.0.0.1 only, with a test repository and issue workflow.
- **Database:** one SQLite file, shared by the web application and a second local process, in rollback-journal mode.
- **Monitoring:** a probe script recording TCP reachability, HTTP status and latency for the homepage and a repository page at about two-second intervals, plus server-log review.
- **Baseline:** issue creation returned HTTP 200 in 73.9 ms, and comment submission returned HTTP 200 in 69.9 ms.

## Observations
| Operation | During the hold | After release |
|---|---|---|
| Homepage, dashboard | Answered in sampled checks (200 in 19.9 ms at one point); dashboard data loaded | 200 |
| Issue creation (POST) | HTTP 500 after about 20.3 s, `database is locked (SQLITE_BUSY)` | Not separately timed in the final record |
| Repository and issue views | HTTP 500 after about 20.3 s, lock errors on update statements | 200 in 92.3 ms |
| Delayed submission | Succeeded after 19.6 s | n/a |

Key observations:
1. **Failure is selective.** Reads that did not need the writer still returned 200 within milliseconds, while any request that touched a write path waited for the lock and then failed. A GET request could fail too, because it updated read-status metadata.
2. **The failure window is set by the server's busy timeout.** Requests waited about 20 seconds before failing, so each affected user saw a long hang before an error.
3. **Recovery was automatic.** Once the transaction ended, pages and writes returned to normal without a restart, and an integrity check at an intermediate stage returned `ok`.
4. **Health checks missed it.** The structured monitor recorded 90 samples with TCP reachability and HTTP 200 on the homepage and repository page, and the window closed before the worst failures. A listener check alone would not have raised an alert.
5. **The evidence has limits.** Some lock logs lack wall-clock timestamps, so the total outage duration cannot be measured. Nine HTTP 500 responses across several episodes is a count of requests, not independent trials. The report does not claim a process crash or a complete outage.

## Detection
- **Authenticated synthetic transactions.** Probe a login, a read and a low-impact write in a test repository every minute. Alert on any failure or on write latency above a threshold (for example, 5 s). A homepage probe alone is insufficient.
- **Server-log alerting.** Count `database is locked` and `SQLITE_BUSY` entries and HTTP 500 responses per five-minute window. A short burst is noise; a sustained burst is an incident.
- **Latency alerting.** Track p95 response time per route. The same 20-second waits would appear as latency outliers before the 500 responses accumulate, so a latency alert gives earlier warning.
- **Database-level visibility.** On a server database, watch for transactions that stay open ("idle in transaction" beyond a limit in `pg_stat_activity` on PostgreSQL). For SQLite, track busy-timeout events in the application log.
- **Access auditing.** Log and alert on processes other than the service account opening the database file, and on permission changes to it.

## Mitigation and hardening
1. **Restrict the database file.** Give the database file to the service account only, with no shared local accounts. Local file access was the attacker prerequisite (AC-6).
2. **Use a shared database server for any multi-user deployment.** SQLite permits one writer at a time by design. PostgreSQL or MySQL removes the single-file bottleneck and supports connection limits per role.
3. **Enable WAL journal mode for SQLite** if SQLite stays. Readers no longer block on the writer, which reduces read-path stalls. Write paths, including GET requests that update read-status metadata, still need short transactions. Verify the setting after each restore.
4. **Keep transactions short and set explicit busy timeouts.** Retry with backoff for transient lock errors, and fail fast on requests that cannot complete.
5. **Monitor availability on real transactions** (see Detection) and page on sustained 500 rates (SI-4).
6. **Backups and tested restore.** Scheduled backups and a documented restore with an integrity check (`PRAGMA integrity_check`) reduce the cost of a corrupted or overwritten file. An early, unrelated accident replaced the database file with non-database content and produced corruption errors. The report excluded it, but it shows why direct file access needs control (CP-9, CP-10).
7. **Capacity and resource planning.** Size the write path for peak concurrency and set request timeouts at the reverse proxy so clients get a fast failure, not a 20-second hang (SC-5).

## Framework mapping
| MITRE ATT&CK | NIST SP 800-53 Rev. 5 | Where it shows in the lab |
|---|---|---|
| T1499 Endpoint Denial of Service | SC-5 (denial-of-service protection), AC-6 (least privilege on the database file) | Write-lock hold by a local process caused 500 responses and 20-second waits on write paths |
| Detection gap (supporting) | SI-4 (system monitoring) | Listener and homepage checks stayed green while authenticated operations failed |
| Recovery (supporting) | CP-9, CP-10 (backup and reconstitution) | Automatic recovery after release; integrity check and an excluded corruption incident |

## Lessons learned
- Availability monitoring has to exercise the same code paths users depend on. Reachability checks gave a false all-clear.
- A single-writer embedded database under a multi-user web service is a design-level availability risk, not just a tuning issue.
- Timestamps are part of the evidence. Without wall-clock times on lock start and release, the outage cannot be measured and the report's claims must be narrowed.
- Claims should match the data. The reserved-mode result was supported; the "exclusive read blocking" claim in the original script comments was not, and the report says so.

## Skills demonstrated
Availability testing, denial-of-service analysis, SQLite concurrency and locking, web-application failure analysis, synthetic monitoring design, log-based alerting, database hardening, backup and integrity verification, MITRE ATT&CK and NIST SP 800-53 mapping, evidence-limit reporting.

## Artifacts
- `README.md`: this lab report.
- No assets or code are included. The lock-holder and monitoring scripts, the embedded archives and the screenshots are excluded. The figures were in a folder outside this project's source set, so none could be cleared and shipped.
