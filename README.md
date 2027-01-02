# Iron Constellation | Security evaluation and disaster recovery

**Mark Hess** / Personal infrastructure lab / December 2026 - January 2027

I built Iron Constellation to test how software behaves on my network and what I can recover after a failure. Two findings changed my procedures. Both restored gateways reported zero failed services even though key safeguards had never started. A workstation backup finished writing successfully with **1,024 bytes of duplicated data** in one encrypted pack.

[**Read the incident report - Catching silent corruption in a workstation backup**](./LIFEBOAT-PHASE-F.md)

| Investigation | Engineering question | Outcome |
| --- | --- | --- |
| [Operation Eight Legs](#operation-eight-legs) | What does a local AI application do with internet access and no user input? | One application update check in 13 hours. Local chat also worked offline. |
| [Operation Lifeboat / VM recovery](#four-vm-recovery-drill) | Can four guests boot from external backups with their network links down? | All four booted. New network identities exposed a gateway startup dependency. |
| [Operation Lifeboat / Workstation recovery](#workstation-backup-and-repair) | Can two independent repositories recover workstation data? | Full reads and sample restores passed on both destinations after a targeted repair. |

**Status / January 2, 2027.** The local chat evaluation and initial workstation backups are complete. Operation Lifeboat continues. The next milestone is a recovery exercise on a standby laptop. Automated scheduling, retention and recurring restore tests remain open.

## Operation Eight Legs

*Application security assessment / December 23-27, 2026*

### Why I changed the experiment

I wanted to evaluate Locally Uncensored, a desktop application for running language models, before dedicating a workstation to it. The first build used a restricted launcher, a dedicated account, blocked agent tools and an external Ollama engine. It showed that I could enforce a narrow policy. It also left me with a question.

**Was the application quiet because of its defaults, or because we had taken away its options?**

I kept that build as a reference and commissioned a second installation on a separate node. I selected the bundled inference engine and kept network containment outside the application. That let us observe a standard desktop workflow while keeping the home and management networks out of reach.

The lab ran on three repurposed Dell Wyse 5060 thin clients with 16 GB of RAM each. Two Proxmox VE nodes hosted the evaluation environments. The third hosted a separate training range outside the exercise.

| Design choice | Hardened reference | Standard evaluation |
| --- | --- | --- |
| Linux package | 3.1.8 | 3.1.9 |
| Launch | Restricted launcher, dedicated account | Desktop menu, ordinary unprivileged account |
| Inference | Ollama | Bundled llama.cpp engine |
| Internet access | Short controlled windows | Monitored web access through a dedicated gateway |
| Model | Llama 3.2 3B Instruct | Llama 3.2 3B Instruct, Q4_K_M |

The release and inference engine changed together. I used the comparison to make a deployment decision. It cannot isolate the effect of any single control.

### Where we collected evidence

```mermaid
flowchart LR
    A["Debian desktop VM"] --> B["Dedicated gateway VM"]
    B --> C["Permitted internet traffic"]
    B -.-> D["Blocked home and management routes"]
    A --> E["Guest audit logs and system inventories"]
    B --> F["DNS and connection logs"]
```

Before installation, we matched the Debian package's SHA-256 digest to release metadata, verified its minisign signature against the project key and inspected the package contents. We found no maintainer scripts, setuid files or startup units. We verified the model digest separately before import.

I kept update checks enabled and disabled automatic downloads to hold the build constant. We skipped optional downloads and used synthetic credentials. Guest audit records identified local activity. Gateway logs gave us a separate view of outbound traffic.

### The alert that looked like credential access

During model import, access to a decoy `.netrc` file triggered containment. A direct credential read by the application would have changed my deployment decision. We kept the guest's network link down while we checked which process opened the file.

The audit trail identified **`xdg-desktop-portal-gtk`**. The application opened a file dialog, and the desktop portal inspected hidden files while browsing the home directory.

Three other setup alerts traced to an operator search, a download tool checking its usual credentials file and a gateway counter carrying the model download into the next observation window. All four alerts triggered containment within **31-57 seconds**. We changed the operator procedure to keep routine tools away from decoys and documented the counter defect.

### Findings and release decision

| Test | Observed result |
| --- | --- |
| 13-hour online idle period | 77 of 77 scheduled samples clean. One GitHub update check. The entire guest uploaded about 6.1 KB, including time synchronization. |
| Offline chat | The local model answered with the gateway closed. No application connection attempt was observed during the test. |
| Local exposure | The new inference listener bound to loopback only. |
| Persistence | No new startup entries, scheduled jobs or privileged services attributable to the application. It stayed closed across a reboot and 12 samples over two hours. |
| Desktop behavior | Closing the window left the app in the tray. Explicitly quitting stopped it. |

**Decision.** I recommended a dedicated, isolated workstation evaluation for local chat. The observed behavior gave me no reason to require the custom launcher for that workflow.

We observed destinations and transfer sizes without decrypting TLS payloads. Local auditing assumed an uncompromised guest kernel. GPU execution, multimedia downloads, computer control, agents, cloud services and remote access remained outside scope. These results cannot establish that the application is malware-free.

## Operation Lifeboat

Each evaluation node held its virtual disks and local snapshots on the same SSD. A single drive failure could take out both. Before shutting down the workloads, I wanted to know whether I could recover the guests from the external drive on my desk.

### Four-VM recovery drill

*December 29, 2026 / Proxmox VE, vzdump, LUKS, SHA-256*

| Guests restored and booted | Backup and verification | Recovery drill including cleanup | Original guests interrupted |
| --- | --- | --- | --- |
| **4 of 4** | **46 minutes** | **100 minutes** | **0** |

These were separate lab runs with sequential testing and manual authentication. The timings provide a baseline for future exercises.

```mermaid
flowchart LR
    A["Three live guests and one stopped guest"] --> B["Proxmox vzdump archives"]
    B --> C["Encrypted external SSD"]
    C --> D["Temporary guest IDs with links down"]
    D --> E["Two gateways / forwarding safeguards"]
    D --> F["Two AI guests / offline inference"]
    E --> G["Remove test guests and verify cluster"]
    F --> G
```

**Backup integrity.** We confirmed filesystem freeze and thaw on the three live guests, checked the VMA archives, matched SHA-256 digests after transfer and tested the compressed streams on the external SSD. The four archives and supporting host records occupied about 13 GB.

**Isolation.** I required the external SSD as the restore source. We restored one guest at a time onto existing hosts, assigned temporary IDs and new MAC addresses, and verified every virtual link was down before boot. The host watchdog remained active. I handled console authentication for the hardened guest so its filesystem stayed off the hypervisor. We limited the larger application test copy to 4 GB of RAM and two virtual CPUs.

### The failure a green dashboard missed

Both restored gateways booted with **zero failed systemd units**. Their forwarding safeguards had been skipped.

The gateways used MAC addresses in systemd `.link` files to name their external and sandbox interfaces. The Proxmox `--unique` option generated new addresses. Linux assigned generic interface names, so the start conditions for several protective services no longer matched.

We mapped the virtual adapters to their intended roles and renamed the interfaces at runtime on the isolated copies. On the first gateway, the guard started before the outbound drop rule was ready. It locked the gateway and refused forwarding. After recovery, both gateways matched their expected closed state.

| Restored role | Acceptance evidence |
| --- | --- |
| Hardened gateway | 46 of 46 reference files matched. Observed lockout and recovery after interface remapping. |
| Standard gateway | 67 of 67 files matched. Guard, capture and monitoring services active after remapping. |
| Hardened AI guest | Console boot, launcher and model integrity checks, then offline inference through Ollama. |
| Standard AI guest | 138 of 138 application and monitoring files matched. Verified the model digest and ran the bundled engine offline. |

Both engines answered the same factual prompt. The smoke test covered model loading and generation. After cleanup, no temporary guests, disks or interfaces remained. Original configuration hashes and snapshot inventories were unchanged, all three nodes retained quorum, and the external manifest passed again.

**What changed in the recovery procedure**

1. Establish whether the original guest could reappear on the network. Avoid duplicate identities.
2. For a replacement, preserve original MAC addresses only after retiring the original guest. For a parallel drill, use fresh addresses and map each interface while disconnected.
3. Check actual interface names, traffic-control rules, guard status, forwarding policy and skipped service conditions.
4. Keep links down until the expected closed state is confirmed. Test live traffic separately on an authorized isolated network.

The drill demonstrated recovery of archived guest states on existing hosts. Bare-metal host reconstruction, recovery of earlier local snapshots and live forwarding through a restored gateway remain untested.

### Workstation backup and repair

*January 2, 2027 / Restic, OpenSSH/SFTP, LUKS, Docker, Bash, Python and SQLite*

I selected two independent destinations for the workstation's home directory, system configuration and Docker data. One repository lives on a removable encrypted SSD. The other uses a restricted SFTP account on a separate host. Because the SFTP account can delete its own backup data, I keep the removable copy disconnected between runs.

Eleven minutes after all six initial captures finished, a full repository read flagged one damaged network pack. A second read reproduced the same fault. We preserved the evidence, rehearsed the repair and recovered the missing data from the workstation. I accepted the run after both destinations passed the following checks.

| Final verification | Removable SSD | Network repository after repair |
| --- | ---: | ---: |
| Packs passing a full read | 651 / 651 | 656 / 656 |
| Document, video and Git restore comparisons | 3,847 matched | 3,848 matched |
| Sensitive recovery items compared | 39 / 39 | 39 / 39 |
| Restored Git history | Clean, matching HEAD | Clean, matching HEAD |

**The cause remains unresolved.** The removable SSD is the primary recovery copy. I specified a full read after each network backup while that destination remains under observation.

[Read the Phase F incident timeline, repair decisions and verification limits](./LIFEBOAT-PHASE-F.md)

### Recovery milestones

| Milestone | Status as of January 2, 2027 |
| --- | --- |
| Engineering repository | Verified an off-device archive of the working tree and Git history. |
| VM recovery and workload shutdown | Restored all four evaluation guests in isolation. Stood down the workloads with all three cluster nodes online. |
| Workstation protection | Initial encrypted backups, full repository reads and sample restores passed on both destinations. |
| Standby workstation | Replacement SSD installed. Rebuilding the environment and demonstrating failover remain open. |
| Ongoing maintenance | Automated scheduling, retention and recurring restore drills remain open. |

## My role and evidence

I own the lab, set the operating boundaries and acceptance criteria, chose the recovery sources, performed interactive authentication and approved the repair. I used Claude Code for scripting, execution and evidence collection, and ChatGPT for a second technical review.

These case studies summarize my December 2026 application evaluation, VM recovery drill and January 2027 workstation backup records. I keep raw logs, machine identifiers, credentials and backup images private.
