# Lab Design

This document describes the architecture of the home security lab: what it is
made of, how the network is segmented, and most importantly, *why* it is
built this way. The guiding requirement is simple: **a deliberately vulnerable
machine must never be able to reach the internet, the host, or any real
network.**

## Goals

1. Provide a safe, legal environment to practice offensive and defensive
   security against intentionally vulnerable targets.
2. Guarantee that vulnerable systems are isolated from the internet and the
   host network.
3. Allow the attacker machine to reach the internet (for updates and tooling)
   *without* giving that path to the targets.
4. Be reproducible and quickly recoverable.

## Components

| Component | Role |
| --- | --- |
| Host | Windows 11 workstation running the hypervisor; also holds documentation. Kept separate from the lab. |
| Hypervisor | Oracle VirtualBox |
| Attacker VM | Kali Linux — tooling, analysis, and the attacker viewpoint |
| Target VM | Intentionally vulnerable Linux system — the practice target |
| `labnet` | Internal-only virtual network shared by the lab machines |

## Network design

The core of the lab is a deliberate split between two networks, achieved by
giving the attacker VM **two** network adapters:

```mermaid
flowchart TB
    internet([Internet])

    subgraph host["Host workstation (Windows 11 + VirtualBox)"]
        subgraph attacker["Attacker VM — Kali Linux"]
            nic1["NIC 1: NAT<br/>internet access"]
            nic2["NIC 2: labnet<br/>10.10.10.x"]
        end

        subgraph labnet["labnet — internal-only network (10.10.10.0/24)"]
            target["Target VM<br/>intentionally vulnerable<br/>labnet ONLY"]
        end
    end

    internet <--> nic1
    nic2 <--> target

    classDef net fill:#1f2d3d,stroke:#4a90d9,color:#fff;
    classDef vm fill:#22313f,stroke:#7fb069,color:#fff;
    classDef danger fill:#3d1f1f,stroke:#d94a4a,color:#fff;
    class internet net;
    class target danger;
    class attacker,target vm;
```

**Isolation summary**

- The attacker VM is the only machine with internet access, through NIC 1 (NAT).
- The target VM has a single interface on `labnet` and no other adapter, so it has
  no route to the internet or the host.
- The attacker VM is dual-homed, so IP forwarding is disabled (IPv4 and IPv6) and
  the `labnet` interface is barred from becoming a default route. Together these
  stop the attacker VM from bridging the two networks.


### Why not bridged or host-only for targets?

- **Bridged** would place a vulnerable machine directly on the real home
  network, exposing it (and its services) to every device there. Unacceptable.
- **Host-only** would let the target reach the host machine's services. Also
  unacceptable for a deliberately vulnerable box.
- **Internal-only** is the tightest option: the target can talk to the attacker
  VM and nothing else.

### Preventing the attacker VM from becoming a bridge

Because the attacker VM touches both the internet (via NAT) and `labnet`, it
could in principle route traffic between them — which would defeat the
isolation. Two controls prevent this:

1. **IP forwarding is disabled** on the attacker VM (verified for both IPv4 and
   IPv6), so it will not pass traffic between its two interfaces.
2. **The `labnet` interface is configured to never become a default route**, so
   lab traffic can never accidentally be sent out toward the internet.

## Verification

Isolation is tested rather than trusted, from both directions:

- **From the attacker VM to the target:** connectivity succeeds (they share
  `labnet`).
- **From the target to the internet:** connectivity **fails** — and that
  failure is the intended result. It confirms the target has no route out.

This two-way check is deliberate: one test could pass by accident, but a
reachability test and an isolation test that *both* give the expected result
is real evidence the design works.

## Recoverability

The environment is snapshot-based. A clean baseline of each VM is captured, so
after an exercise damages a target — which is the point — it can be restored to
a known-good state in under a minute, without rebuilding or re-downloading.

## Security notes

- The host machine, which holds credentials and documentation, is kept separate
  from the lab. Sensitive credentials never live on the vulnerable VMs.
- Intentionally vulnerable systems are never exposed to any untrusted network.