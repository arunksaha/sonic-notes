# 6. Linux Kernel Interactions in SONiC

SONiC relies heavily on the Linux kernel for operational state, event
notifications, and underlying network primitives. This section summarizes how
SONiC processes interact with Linux via **netlink**, **bridge**, **iproute2**,
and kernel-maintained data structures.

---

## 6.1 Linux as the Operational State Source

Linux maintains authoritative operational state for:

- Link state (admin/oper)
- IP addresses (IPv4/IPv6)
- Neighbor entries (ARP/ND)
- VLAN membership
- Bridge FDB entries
- Interface MTU, speed, duplex
- Bonding (LAG) behavior

Manager daemons (*mgrd) write configuration to Linux, and syncd-side daemons
listen for resulting operational events.

---

## 6.2 Netlink Overview

SONiC uses **rtnetlink**, a Linux kernel socket interface for networking
events.

Common message types:

| Message Type       | Meaning                         |
|--------------------|---------------------------------|
| `RTM_NEWLINK`      | Link added/changed              |
| `RTM_DELLINK`      | Link removed                    |
| `RTM_NEWADDR`      | IP address added                |
| `RTM_DELADDR`      | IP address removed              |
| `RTM_NEWNEIGH`     | ARP/ND entry added/updated      |
| `RTM_DELNEIGH`     | ARP/ND entry removed            |
| `RTM_GETLINK`      | Query link info                 |
| `RTM_GETNEIGH`     | Query neighbor info             |

Processes listening on netlink:

- `portsyncd` (link events)
- `intfsyncd` (addresses)
- `neighsyncd` (ARP/ND)
- `fdbsyncd` (bridge FDB events)

Please refer to the Appendix for a primer on Linux Netlink.

---

## 6.3 Manager Daemons Writing to Linux

Examples of commands executed by *mgrd:

### Bring up a port:
```
ip link set dev Ethernet0 up
```

### Create VLAN interface:
```
ip link add name Vlan10 type bridge vlan_filtering 1
ip link set Vlan10 up
```

### Add VLAN membership:
```
bridge vlan add dev Ethernet0 vid 10 pvid untagged
```

### Assign IP to interface:
```
ip address add 10.1.1.1/24 dev Vlan10
```

These operations trigger kernel events consumed by syncd-side daemons.

---

## 6.4 syncd-Side Daemons Consuming Netlink

### portsyncd
Consumes:
```
RTM_NEWLINK
```
Writes:
```
STATE_DB.PORT_TABLE
```

### intfsyncd
Consumes:
```
RTM_NEWADDR
```
Writes:
```
STATE_DB.INTERFACE_TABLE
```

### neighsyncd
Consumes:
```
RTM_NEWNEIGH / RTM_DELNEIGH
```
Writes:
```
APPL_DB.NEIGH_TABLE
```

### fdbsyncd
Consumes bridge FDB notifications via:
```
RTM_NEWNEIGH (NUD_NOARP, master bridge)
```
Writes:
```
APPL_DB.FDB_TABLE
```

---

## 6.5 Linux Bridge and FDB

SONiC relies on the kernel bridge for:

- VLAN tagging/untagging behavior
- FDB learning (dynamic MAC learning)
- MAC aging
- MAC move detection

Inspecting bridge state:

```
bridge fdb show
bridge vlan show
bridge link show
```

---

## 6.6 Linux Neighbor Table

The Linux kernel maintains ARP/ND tables.

Show neighbors:

```
ip neigh show
```

These entries generate events to neighsyncd, which updates APPL_DB.

---

## 6.7 Summary

Linux acts as:

- The **operational truth** for network state.
- The **event emitter** via netlink.
- The **FDB learning engine**.
- The **initial packet classifier** before SAI/ASIC rules apply.

SONiC daemons use Linux to translate configuration into kernel state and to
listen for operational updates that eventually drive ASIC programming.
