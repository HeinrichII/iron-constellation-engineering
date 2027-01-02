# Operation Lifeboat | Catching silent corruption in a workstation backup

**Iron Constellation · Recovery engineering · January 2, 2027**  
**Status** Phase F passed after repair. Full recovery on a replacement laptop and automated scheduling remain open.

All six backup snapshots had been saved when the first full read of the network repository found a damaged pack. Its length was correct. Inside it, **1,024 bytes appeared twice in succession**, displacing data from a screen recording. Neither machine had logged a corresponding hardware error.

The decision that mattered came before the incident. I required each destination to pass a full repository read and independent restore tests before accepting the backup.

## My role

I defined the recovery requirements, chose what to preserve, operated the workstation, and authorized the repair after reviewing the findings. I used Claude Code for implementation and diagnostics and ChatGPT for a second review of the plan, scripts, and results. This was a personal infrastructure project.

## Design for independent recovery

I wanted to recover my Linux workstation even if its internal drive failed and the original backup interface was unavailable. The design used two separately encrypted Restic repositories with distinct passwords.

| Destination | Access and failure isolation |
| --- | --- |
| Removable 1 TB SSD | Local repository on a LUKS-encrypted filesystem. Disconnecting it between runs puts that copy beyond the reach of a compromised workstation. |
| Network host with a separate 1 TB SSD | Client-side encryption and a dedicated SFTP account restricted to the backup area. Shell access and port forwarding were blocked. The account can delete its own backup data, which makes the offline copy important. |

The backup captured the home directory, system recovery material, and Docker application data separately. The Docker inventory uncovered settings and history inside a stopped container that a volume-only backup would have missed.

Before using real data, I tested recovery with synthetic files. The local restore worked without networking. The network restore worked with the removable repository hidden. Both tests bypassed Restic’s cache.

## Incident and recovery

| Local time | Evidence and decision |
| --- | --- |
| 11:31 | All six captures had finished writing. Verification continued. |
| 11:36 | The removable repository passed its full read and sample restores. |
| 11:42 | The network check flagged one of 654 packs. The workflow stopped. |
| 11:55–12:03 | A second read found the same damaged pack. The other 653 passed. The source video and local backup were available. |
| 12:11 | After a repair rehearsal, I authorized targeted repair. We preserved copies of the damaged pack, retained its intact data with `restic repair packs`, and ran another backup to supply the missing data. |
| 12:23 | The network repository passed a fresh full read and sample restores. No existing snapshot was deleted. |

**Root cause remains open.** Repeated reads reproduced the fault. That evidence did not isolate the drive, USB path, memory, or software. I designated the removable SSD as the primary recovery copy and specified a full read after each subsequent network backup while reliability remains under observation.

## Acceptance results

| Test | Removable SSD | Network repository after repair |
| --- | ---: | ---: |
| Home files in accepted snapshot | 42,151 | 42,152 |
| Repository packs passing `restic check --read-data` | 651 / 651 | 656 / 656 |
| Required inclusions and exclusions | 26 / 26 and 11 / 11 | 26 / 26 and 11 / 11 |
| Document, video and Git restore comparisons | 3,847 matched | 3,848 matched |
| Strict comparisons of sensitive recovery items | 39 / 39 | 39 / 39 |
| Restored Git repository | Clean `git fsck`, matching HEAD | Clean `git fsck`, matching HEAD |
| System and Docker samples | Passed | Passed |

The two home snapshots were taken at different times and differed by one file in the reported totals. Each restore sample was compared with its source. The report did not identify the extra file or document a separate post-repair checksum comparison of the specific recording involved in the incident.

## What I would carry into the next deployment

- **Make verification a release criterion.** The network fault surfaced 11 minutes after the last initial capture finished.
- **Preserve evidence before repair.** Retaining the original damaged pack made later investigation possible without delaying recovery.
- **Keep recovery claims precise.** The full read verified stored repository data. Sample restores exercised file recovery. A replacement-machine rebuild and application startup tests remain separate milestones.

**Tools** Linux, Restic, OpenSSH/SFTP, LUKS, Docker, Bash, Python, SQLite, Git and SHA-256.

*Source: sanitized Phase F execution report and Phase B validation results. Operational logs, credentials, host identifiers and recovery artifacts remain private.*
