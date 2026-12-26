---
title: "My Proxmox VM had a default route and no reachable gateway"
date: 2026-08-02
summary: "I moved Kubernetes compute to a second host, rolled back a VLAN cutover and rejected a disk copy that looked complete."
tags: ["Homelab", "Proxmox", "Kubernetes", "Networking", "GitOps"]
author: "Sean"
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
description: "A migration log covering Layer 2 reachability, rollback checks, datastore snapshots and the difference between backup verification and a usable VM disk."
disableShare: false
disableHLJS: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
UseHugoToc: true
cover:
  image: "cover-ai.jpg"
  alt: "Illustrated mini PC and rack server exchanging glowing packets across a home office desk"
  caption: "Moving workloads carefully while the original host remains recoverable."
  hiddenInSingle: true
---

The VM was on the Dell. The address was right. The default route was right. I couldn't reach the gateway.

I put the old network settings back and left the VM on the Dell. That sounds like half a rollback, but I'd made two separate changes. Moving compute had worked. Moving the network hadn't.

My [previous homelab article](/posts/homelab-showcase/) ended with one mini PC doing pretty much everything. I wanted a second Proxmox host to take some of the compute load off it. I also wanted OPNsense to enforce separation between workloads. The slightly embarrassing question I should've asked earlier was: **what happens to the first frame the guest sends to find its gateway?**

## What I could move independently

![Homelab migration topology](migration-topology.svg)

I added the Dell to Proxmox and set up the managed switch and access point. A device's management network tells me where I can administer it, not which VLANs it can carry for other devices.

{{< figure src="tp-link-tl-sg108e-switch.jpg" width="720" align="center" alt="TP-Link TL-SG108E eight-port gigabit switch beside its retail box" caption="I configured the managed switch to carry the networks needed by the original host, the Dell, and the access point." >}}

{{< figure src="tp-link-eap225-access-point.jpg" width="560" align="center" alt="White TP-Link EAP225 wireless access point" caption="The access point keeps client SSIDs separated while using a different network for management." >}}

I restored the public single-node Kubernetes VM onto shared storage and ran it on the Dell. The original disk and VM configuration stayed separate and untouched. I checked that both hosts were online with quorum, that the running VM really used the shared disk and that the guest agent reported the expected interface and route. Kubernetes reported `Ready`. The disk counters showed no failed reads, writes, flushes or unmaps.

The catch with shared storage is in the word *shared*. The mini PC still provided storage and routing. Powering it off wouldn't have been a particularly clever way to celebrate the move.

I also had two very different uses for the word “original”:

- **Original VM disk:** a fallback from before the compute move. It wouldn't pick up writes made on the new disk.
- **Original network settings:** something I could reapply to the running copy without discarding any of those writes.

For a network failure I wanted the second one. Booting the old copy alongside the new one would also risk duplicating the guest's identity.

## The checkpoint before the interruption

I took an embedded etcd snapshot inside the public VM, copied it off the VM, restricted the copy to root and compared the byte count and checksum with the source. Kubernetes was still `Ready` afterwards.

That comparison answers “did I copy these bytes intact?” It doesn't exercise a restore. And an etcd snapshot covers Kubernetes state, not the contents of every volume described by that state.

I saved the active Proxmox VM configuration and the guest network configuration too. I generated and validated the proposed guest config in a separate directory. I wanted the old virtual NIC assignment and the old guest settings as a **pair**. Restoring an address without putting the NIC back on the corresponding network would leave me with exactly the kind of failure I was trying to undo.

## Two tests that both got silence

Before stopping Kubernetes, I created a temporary VLAN interface on the Dell and probed for a duplicate of the proposed guest address. Nothing answered. I removed the interface and checked that the running VM hadn't changed.

Then I stopped Kubernetes cleanly, changed the virtual NIC assignment and applied the staged guest configuration. The new address and default route appeared, but the gateway was unreachable. DNS and internet egress failed too.

Here's the distinction I care about in hindsight:

| Test | What a reply would tell me | What silence tells me |
| --- | --- | --- |
| Probe the proposed guest address | Someone may already be using it | No conflict observed from this vantage point |
| Try to reach the expected gateway | A known peer is reachable by that test | I haven't demonstrated a working path to a required peer |

An empty segment could pass my first test beautifully. I needed a positive control as well.

### Where the first packet goes

Here's an illustrative IPv4 trace, **not a packet capture**. Assume a fresh neighbour cache and a conventional directly connected gateway.

```text
Destination outside the guest prefix
  route lookup     -> default via gateway, out guest NIC
  neighbour lookup -> need an Ethernet address for gateway
  ARP request      -> broadcast: who has gateway?
  ARP reply        -> gateway MAC, if the peer hears and answers
  outbound frame   -> gateway MAC, IP destination still the remote host
```

I can install the first line entirely inside the guest. To get the reply I need a working Layer 2 path in both directions. A default route in the output of `ip route` says nothing about that exchange.

For a repeat attempt I'd compare `ip route get <off-link-address>` with `ip neigh show` after generating traffic. An unresolved next hop would send me looking at bridge membership and tagging. A resolved neighbour with failed external connections would move forwarding and firewall policy higher up my list. A failed ping alone can't distinguish those cases.

## Roll back first, diagnose second

I didn't start Kubernetes on the broken network. I restored the guest configuration and virtual NIC assignment, applied the old network state and checked the previous address. Kubernetes started and the node returned to `Ready`. The shared disk still showed zero I/O failures.

{{< figure src="network-diagnosis-stack.svg" width="760" align="center" alt="Network diagnosis stack separating host capability, VLAN configuration, DHCP, DNS, firewall policy, and the public origin" caption="The failed gateway check stopped the cutover before Kubernetes or application health could be mistaken for network success." >}}

The switch and the Dell bridge were carrying the VLAN. The break was at the other end: the incoming trunk and the gateway interface landed on separate software bridges without a forwarding path between them. The broadcast couldn't get from one to the other. Having the right VLAN on the switch didn't join those bridges.

The fix would involve changing the bridge design or where OPNsense handles the VLAN. That's a change to a shared dependency, with quite a few more potential victims than my one VM. I left it for a separate cutover.

Next time I'd use a disposable endpoint with the same intended attachment as the guest and verify a known gateway responds **before** scheduling downtime. I'd still check for an address conflict separately.

## A negative test needs a working control

For the private workload I checked the source VM, datastore, persistent volumes, routes, memory pressure, allocated disk, backups and available capacity on the Dell. The cluster was healthy. Its persistent volumes were inside the VM's main disk, so a Kubernetes datastore copy alone wouldn't get me very far.

I used an empty, disposable network namespace to exercise the proposed isolation boundary without moving the VM. The intended untagged path could reach its gateway. Guest-generated tagged traffic for two other networks couldn't resolve their gateways. I removed the probe afterwards.

That positive result is important. If every test had failed, I could've built a wonderfully secure unplugged cable.

I also checked representative private destinations and ports from the public side. Those attempts were blocked, while required DNS and outbound access still worked on the private side. That's evidence for those particular flows. It doesn't tell me which rule stopped them. I still want matching firewall logs for the routed tests before cutover. A frame dropped at Layer 2 might never reach the firewall at all.

## The backup said OK. The copy said broken pipe.

This cluster used SQLite rather than embedded etcd. I made a consistent online datastore copy, ran an integrity check and recorded a checksum. Separately, I created an encrypted Proxmox Backup Server recovery point and waited for verification on that exact snapshot to show `OK`.

The later disk transfer failed with a broken pipe. It left a large raw file on shared storage. It wasn't attached to anything and hadn't passed a consistency check.

Here's why I didn't care how convincing the file size looked. Imagine a copy tool sets a destination's logical length to match the source before streaming blocks. If the stream dies halfway through, the length can still match perfectly. That's an illustrative failure mode, not a diagnosis of how my transfer failed. A broken pipe tells me the writer lost its reader, not why the reader went away or which blocks made it to stable storage.

The backup verification belonged to the backup. It couldn't vouch for a different file produced by a failed transfer. I left the raw file unattached and the production VM on its original disk.

{{< figure src="migration-gates.svg" width="760" align="center" alt="Six workload migration gates from preserving the source through backup verification, real-journey testing, cutover, and observation" caption="These are the gates I used while doing the work, including the rollback points." >}}

## Where I stopped

| Workload | Running state | What I'd require next |
| --- | --- | --- |
| Public | Compute moved to the Dell, shared disk active, network change reverted | Repair the Layer 2 path, prove gateway reachability, then retest DNS, egress and an application request |
| Private | Original VM and disk still authoritative, encrypted backup verified | Correlate isolation checks with firewall logs and produce a consistent replacement disk that I can validate in isolation |

I haven't demonstrated a full restore or finished either cutover. The useful result is that I can point to the disk taking writes for each workload, and I know which change to undo without winding back those writes. That's a much better stopping point than “there's a really big file on the Dell somewhere.”
