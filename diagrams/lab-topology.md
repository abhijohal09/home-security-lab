# Lab Topology

Network topology of the home security lab. The design goal is strict isolation:
intentionally vulnerable targets have no path to the internet or the host.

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

See [`../docs/01-lab-design.md`](../docs/01-lab-design.md) for the full design
rationale.