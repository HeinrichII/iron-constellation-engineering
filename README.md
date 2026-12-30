# Iron Constellation | Security evaluation and disaster recovery

**Personal infrastructure lab · December 2026 · Proxmox VE · Debian · nftables · Linux auditing**

> **Project status · December 30, 2026**  
> Operation Eight Legs completed its local chat evaluation. **Operation Lifeboat is in progress.** All four virtual machines passed the isolated recovery drill. The workstation backup and standby failover work remains open.

I wanted to run a local AI application without giving it access to the rest of my network. The first build contained it so tightly that I couldn't tell how it would behave in a standard installation. I changed the experiment. Then I tested whether I could recover both environments from a single external SSD.

| Case study | Engineering question | Outcome |
| --- | --- | --- |
| [01 · Operation Eight Legs](#operation-eight-legs) | What would a standard installation do with internet access and no user input? | During 13 hours, the only observed application traffic was a GitHub update check. |
| [02 · Operation Lifeboat](#operation-lifeboat) | Could I boot all four guests from external backups with their network links disconnected? | Four guests restored and booted. New network identities exposed a gateway startup dependency. |

I ran both projects on a three-node cluster of repurposed Dell Wyse 5060 thin clients with 16 GB of RAM each. Two nodes hosted the test environments. The third hosted a separate training range that remained outside the exercise.

## Operation Eight Legs

**Application security assessment · December 23–27**

### Why I changed the experiment

The candidate was Locally Uncensored, a desktop application capable of running language models locally. Before giving it a dedicated workstation, I wanted evidence about unsolicited connections, persistence, access to sensitive files and whether chat actually worked offline.

The first environment used a restricted launcher, a dedicated application account, blocked agent tools and an external Ollama engine. It demonstrated that we could enforce a narrow operating policy. It left a question unanswered. **Was the application quiet because of its defaults, or because we had taken away its options?**

I kept that environment as a reference and commissioned a second build on a separate node. I chose a standard desktop installation, the bundled inference engine and a 13-hour observation window. We kept network containment outside the application so we could observe its behavior without giving it a route to the home or management networks.

| Design choice | Hardened reference | Standard evaluation |
| --- | --- | --- |
| Linux package | 3.1.8 | 3.1.9 |
| Launch path | Restricted launcher and dedicated account | Desktop menu and ordinary unprivileged account |
| Inference | Ollama | Bundled llama.cpp engine |
| Internet access | Short, controlled windows | Monitored web access through a dedicated gateway |
| Model | Llama 3.2 3B Instruct | Llama 3.2 3B Instruct, Q4_K_M |

The release and engine changed together. This comparison supports a deployment decision, but it cannot isolate the effect of any single control.

### Where we collected evidence

```mermaid
flowchart LR
    VM["Desktop VM · local model"] --> GW["Dedicated gateway VM"]
    GW -->|"Timed web access"| Web["Public internet"]
    GW -->|"Denied"| LAN["Private and management networks"]
    VM -.->|"Audit events and canaries"| Host["Proxmox host watchdog"]
    GW -.->|"DNS, flow and lockout records"| Host
```

Before installation, we matched the Debian package's SHA-256 digest to release metadata, verified its minisign signature against the project key and inspected its contents. We found no package-maintainer scripts, setuid files or startup units. We separately verified the model digest before importing it through the application's file picker.

We disabled automatic update downloads while leaving update checks enabled so the build under observation would stay fixed. We skipped optional downloads and used no personal accounts or real credentials. Guest audit logs and before-and-after inventories covered local activity. Gateway records provided a separate view of outbound traffic.

### The alert that looked like credential access

During model import, a canary file named `.netrc` triggered containment. An application reading a credential file would have changed my deployment decision. The first question was which process had opened it.

The audit trail identified `xdg-desktop-portal-gtk`. The desktop file picker had inspected hidden files while browsing the home directory. The application initiated the dialog, but the portal performed the read. We reviewed the event with the guest's network link down before resuming.

Three other setup alerts traced to an operator file search, a download tool checking its usual credentials file and a gateway counter carrying the model download into the next observation window. All four alerts triggered containment within **31–57 seconds**. We changed the operator procedure to keep routine tooling away from the decoys and documented the counter defect.

### Findings and release decision

| Test | Observed result |
| --- | --- |
| 13-hour online idle period | 77 of 77 scheduled samples clean. One application update check. The entire guest uploaded about 6.1 KB, including time synchronization. |
| Offline chat | The local model answered with the gateway closed. No application connection attempt was observed during that test. |
| Local exposure | The new inference listener bound to loopback only. |
| Persistence | No new startup entries, scheduled jobs or privileged services attributable to the application. It stayed closed across a reboot and 12 post-reboot samples over two hours. |
| Desktop behavior | Closing the window left the application running in the tray. Explicitly quitting stopped it. |

**Decision:** I recommended proceeding to a dedicated, isolated workstation evaluation for local chat. The observed traffic and persistence checks gave me no reason to require the custom launcher for that use case.

The assessment covered a specific Linux package and workflow. We could identify update destinations and transfer sizes, but we did not decrypt TLS payloads. Local audit evidence assumes an uncompromised guest kernel. GPU execution, multimedia downloads, computer control, agents, cloud services and remote access remained outside scope. The results cannot establish that the software is malware-free.

### Why recovery came next

The two environments now held configurations, evidence and working reference models worth preserving. Each pair of guests shared a physical SSD with its own snapshots. I wanted to know what would survive a drive failure before standing down the workloads.

---

## Operation Lifeboat

**Project in progress · Four-VM recovery drill completed December 29, 2026**

The drill covered the virtual machines used in Operation Eight Legs. The broader project also covers the engineering repository, the primary workstation and a standby workstation.

| Milestone | Status as of December 30 |
| --- | --- |
| Engineering repository | Verified an off-device archive of the December 27 working tree and Git history. |
| VM backup and recovery | Restored all four guests to temporary IDs on existing hosts and verified isolated boot and service behavior. |
| Workload shutdown | Pending. The plan keeps all three cluster nodes online. |
| Workstation protection | Planned. Configure encrypted, versioned backups and test file recovery. |
| Standby workstation | Planned. Restore the working environment and demonstrate failover. |
| Ongoing maintenance | Planned. Schedule backups, retention checks and recurring restore drills. |

### What the drill uncovered

Both restored gateways booted and reported zero failed systemd units. **Key forwarding safeguards had been skipped on startup.** The restore had generated new network identities, and the services depended on the original ones.

We recovered all four guests from an encrypted external SSD, demonstrated offline inference on both application servers, and caught a gateway dependency that every archive integrity check had passed over.

| 4 of 4 | 46 minutes | 100 minutes | 0 |
| --- | --- | --- | --- |
| Guests restored and booted | Backup and verification | Isolated recovery drill, including cleanup | Original guests interrupted |

The timings cover separate lab runs. The recovery drill included sequential testing and manual authentication. It establishes a baseline for future exercises, not a production recovery time guarantee.

### The risk I wanted to remove

Each node held its virtual disks and snapshot history on a single SSD. A drive failure could take out both the running workload and every local rollback point. I wanted to answer one question before retiring the workloads for the season.

> If I lost a node's SSD tonight, could I recover its guests from the copy sitting on my desk?

I made the external SSD the required source for the drill. The faster copies on the cluster stayed available for emergencies, but using them would have skipped the transfer path I needed to test.

### How the drill worked

```mermaid
flowchart TD
    A["Node A · gateway and hardened AI guest"] -->|vzdump| C["Node-local archives"]
    B["Node B · gateway and standard AI guest"] -->|vzdump| C
    C -->|SSH via Linux workstation| D["External SSD · LUKS · SHA-256 manifest"]
    D -->|Read back and verify| E["Fresh staging on the restore node"]
    E --> F["One temporary VM · all network links down"]
    F --> G["Boot and service checks"]
    G --> H["Verify identity, remove test resources, compare originals"]
```

Running one restore at a time kept the original guests available. We limited the larger running application's test copy to 4 GB and two virtual CPUs to avoid triggering the host's memory watchdog.

**Backup integrity.** Native Proxmox `vzdump` jobs captured three live guests with confirmed filesystem freeze and thaw, plus one powered-off guest. We checked the VMA archives on the nodes, matched their SHA-256 digests to the external copies, and tested the compressed streams directly from the SSD. The four VM archives and supporting host records occupied about **13 GB**.

**Isolation.** Each restore received a temporary cluster-wide ID and new MAC addresses. We verified every virtual link was administratively down before boot. The original gateways stayed closed and the host watchdog remained active. For the hardened guest with no management agent, I required console verification and handled authentication myself. That avoided mounting a sandbox filesystem directly on a hypervisor.

### The failure a green dashboard missed

The gateways used MAC addresses in systemd `.link` files to assign stable names to the external and sandbox interfaces. Proxmox's `--unique` restore option gave the test copies fresh MAC addresses. Linux assigned generic interface names instead.

The traffic-control, forwarding and guard services depended on the expected names. Their start conditions were unmet, so systemd skipped them. A check limited to failed units would have passed both gateways.

We matched the virtual adapter slots to their intended roles, renamed the interfaces at runtime on the isolated copies, and checked the services directly. On the first gateway, the guard started before the outbound drop rule was ready. **It locked the gateway and refused forwarding.** That gave us an unexpected demonstration of the fail-closed design. After documented recovery, both gateways matched their originals' expected closed state.

**Recovery procedure for the next operator**

1. Determine whether the original guest can still appear on the network. Never introduce a duplicate identity alongside it.
2. For a replacement, preserve the original MACs only after retiring the original guest. For a parallel drill, use fresh MACs and map each interface to its intended role while disconnected.
3. Check the actual interface names, traffic-control rules, guard status and forwarding policy. Inspect skipped service conditions alongside failed units.
4. Keep links disconnected until the expected closed state is confirmed. Test live traffic separately on an authorized isolated network.

### Acceptance evidence

| Restored role | What we demonstrated | Result |
| --- | --- | --- |
| Hardened gateway | 46 of 46 reference files matched. Observed lockout and recovery after interface remapping. | Pass |
| Standard gateway | 67 of 67 files matched. Guard, capture and monitoring services active after interface remapping. | Pass |
| Hardened AI guest | Console boot, launcher and model integrity checks, then local inference through Ollama. | Pass |
| Standard AI guest | 138 of 138 application and monitoring files matched. Verified model digest and ran the bundled inference engine offline. | Pass |

Both inference engines answered the same short factual prompt. That smoke test exercised model loading and generation. We did not benchmark model quality or test the full desktop interface.

After each test, cleanup required a matching restore record, temporary identity and disk ownership. The final comparison found **no temporary VMs, disks or network interfaces**, unchanged original configuration hashes and snapshot inventories, and all three nodes in quorum. The external manifest passed before and after the drill.

### What I would sign off on

**Demonstrated** — Recovery of four guest states from independent media onto existing Proxmox hosts, with isolated boot and application or service checks.

**Still unproven** — Rebuilding a bare-metal host, recovering historical snapshots from external storage, and passing traffic through a restored gateway. This drill deliberately kept every restored link down. The external archives capture the backed-up guest states. Earlier snapshots remain local.

---

## My role and evidence

I owned the lab, set the recovery objective and operating boundaries, selected the external recovery source, approved the test sequence and reviewed the results. I used Claude Code as the implementation agent for scripting, execution and evidence collection, and ChatGPT for a second technical review. I retained authorization over changes and performed the interactive console authentication.

These case studies summarize the December application evaluation and the December 29 backup and recovery records. I have kept the raw logs, machine identifiers, credentials and backup images private.