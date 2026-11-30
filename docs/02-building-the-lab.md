# Building the Lab: Setup and a Network Troubleshooting Case

This document covers how the lab was built and verified, then walks through a
real problem that came up during the build: a network failure after adding a
second interface. How a problem gets diagnosed says more about an engineer than
a clean set of steps that happened to work the first time, so the troubleshooting
story gets the most space here.

## Build summary

| Step | What was done |
| --- | --- |
| Virtualization | Installed VirtualBox on the host, then created the Kali attacker VM from an ISO |
| Right-sizing | Tuned CPU and memory to the host, after confirming that over-allocating vCPUs hurts a VM rather than helping it |
| Baseline snapshot | Captured a clean snapshot and tested the restore before relying on it |
| Guest tooling | Confirmed the guest additions were installed, loaded, running, and actually working, treating those as four separate checks rather than one |
| Isolated network | Added a second interface on an internal-only `labnet` segment with its own scoped DHCP |
| Target | Attached an intentionally vulnerable Linux VM to `labnet` only |

One theme runs through all of it: nothing was assumed to work just because it
"should." Every step was backed by evidence, whether that was a restored
snapshot, a running service, or a connectivity test that passed (or, in one case,
deliberately failed).

---

## Troubleshooting case: internet access lost after adding a second NIC

### Symptom

Right after the second network adapter (the `labnet` interface) was added to the
attacker VM, the machine could no longer resolve names:

```
ping: <host>: Temporary failure in name resolution
```

A DNS error invites a DNS explanation. More often than not, though, it is the
last link in a chain rather than the cause.

### Diagnosis: work the layers from the bottom up

Instead of guessing, I checked the network stack from the lowest layer upward,
since each layer depends on the one beneath it. The first layer that fails is the
real problem, and everything above it is just fallout.

| Layer | Question | Result |
| --- | --- | --- |
| Link | Is the interface up? | `eth0` up |
| Address | Does it have an IP? | `eth0` had no address (the failure starts here) |
| Route | Is there a default route? | Missing (a consequence) |
| DNS | Can names resolve? | Failing (a consequence) |

The DNS error turned out to be three layers removed from the actual fault. The
internet-facing interface had come up with no IP address at all, which left it
with no gateway and no DNS. One root cause produced three visible symptoms.

### Hypotheses, and ruling one out with evidence

Two causes seemed plausible:

- **A, the hypervisor config changed.** Checking the VM's adapter settings showed
  interface 1 was still NAT and interface 2 was the internal network, exactly as
  intended. Ruled out.
- **B, the guest's network manager mis-assigned the interfaces.** Inspecting the
  NetworkManager connection profiles with `nmcli` showed that a single profile
  had attached itself to the new interface, leaving the original internet
  interface with no profile at all. Confirmed.

I also matched each virtual NIC to its in-guest interface name by comparing MAC
addresses, rather than trusting that adapter order lined up with interface
numbering. That habit matters any time you need to tie a device to a log entry.

### Root cause

The original setup had only worked by luck. With a single interface, an unbound
connection profile caused no trouble. Adding a second interface exposed the
hidden assumption: an unbound profile can attach to only one interface at a time,
and on this boot it attached to the wrong one.

> The lesson worth keeping: a configuration that leans on an implicit default can
> break, sometimes in an insecure way, the moment the environment changes.
> Explicit configuration beats a lucky default.

### Fix

Each interface was given its own explicit NetworkManager profile:

- The internet interface was bound to its specific interface name.
- A new profile for the `labnet` interface was created and configured so it can
  never become a default route, which means lab traffic can never be sent toward
  the internet.

Binding by interface name instead of by MAC address was a deliberate choice,
because a name-based binding survives a MAC change and keeps the fix durable.

### Verification

The fix was confirmed, then confirmed again after a reboot, since "works now" and
"works after a restart" are two different claims and only the second one proves
the fix is permanent:

- Internet interface: correct address, a single default route, DNS working.
- `labnet` interface: correct address, no default route.
- IP forwarding: disabled for both IPv4 and IPv6, so the dual-homed attacker VM
  will not bridge its two networks.

### Why this matters beyond the lab

This is a small version of a pattern that shows up constantly in real work:

- Diagnosing from the bottom up, finding the lowest failing layer instead of
  chasing the loudest symptom, is how network incidents actually get triaged.
- A dual-homed host that forwards between a protected segment and a less trusted
  one is a classic pivot path, the kind attackers abuse and auditors flag.
  Checking that forwarding was disabled was not a formality; it was verifying a
  real control.

---

## Recoverability in practice

Every VM has a tested baseline snapshot. After an exercise damages a target,
restoring to the clean snapshot brings it back to a known-good state in under a
minute, with no rebuild and no re-download. The restore path itself was tested
rather than assumed, because a recovery mechanism nobody has ever exercised is
only a hope.