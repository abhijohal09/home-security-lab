# Home Security Lab

An isolated virtualization lab for hands-on security practice, built and
documented from the ground up. The focus is not just *running tools*, but
understanding what each action does, what evidence it leaves behind, and how
it would be detected and remediated.

> Built and maintained by Amitoj Singh Johal — SOC student analyst, studying
> toward security engineering / AI security. This lab pairs offensive activity with the
> defensive telemetry it generates.

## What makes this lab different

Most practice labs stop at "I ran the tool, here's the output." This one
follows each activity through to the **defender's view**: after an action is
performed against a target, the lab examines the logs and telemetry it
produced, and how a SOC would detect and respond to it. That offense-to-
detection loop reflects how security actually works in an operational setting.

## Design principles

- **Isolation first.** Intentionally vulnerable targets live on an
  internal-only network with no route to the internet or the host.
- **Verified, not assumed.** Connectivity and isolation are tested from both
  directions, not taken on trust.
- **Reproducible.** The environment rebuilds from documentation and restores
  from snapshots in minutes.
- **Least privilege.** Elevated access is used deliberately, never by default.

## Lab overview

| Component | Role |
| --- | --- |
| Attacker VM (Kali Linux) | Tooling, analysis, and the attacker viewpoint |
| Target VM (intentionally vulnerable) | Isolated practice target |
| Internal lab network | Segment with no external route |
| Host | Hypervisor + this documentation, kept separate from the lab |

*(Network diagram: see [`diagrams/`](diagrams/).)*

## Documentation

Writeups are added as the lab grows. Each investigation follows a consistent
shape: objective, approach, what was done, what was observed (attacker **and**
defender view), analysis, and remediation.

- **Lab design** — architecture and the isolation model *(in progress)*
- **Building the lab** — setup, snapshots, and real troubleshooting *(in progress)*
- *Further investigations added per module.*

## Skills demonstrated

- Virtualization, network segmentation, and isolation verification
- Linux administration and command-line proficiency
- Safe handling of intentionally vulnerable systems
- Reading activity from the defender's side (logs, telemetry, detection)

## Status

Actively developed alongside structured self-study across Linux internals,
networking, security tooling, and defensive engineering.