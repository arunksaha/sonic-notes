# 3. SONiC Architecture Overview

SONiC is built as a collection of modular containers running on a Linux host OS.
Each container has a focused role, and Redis acts as the central state and
messaging fabric.

This section presents the high-level components, the end-to-end flow of
configuration and state, and where each container fits into the system.

## 3.1 High-Level Component Layout

SONiC runs on a Linux host that provides:

- Network interfaces (Ethernet ports, VLANs, bridges)
- Kernel forwarding constructs (link state, ARP/ND, FDB)
- Netlink for notifications
- Container runtime (Docker)
- Logging and system services

On top of this base OS, SONiC runs multiple containers:

- **database** (Redis)
- **mgmt-framework**, **config-engine**
- **bgp** (FRR)
- **swss** (orchestration)
- **syncd** (SAI + vendor SDK)
- **lldp**, **snmp**, **telemetry**, **teamd**, etc.

Almost all state exchange between containers occurs through Redis.

![Architecture Diagram](media/sonic-architecture-diagram.png)


## 3.2 SONiC End-to-End Data Pipeline (Conceptual Model)

```text
+----------------------------------------------------+
|                 User Interfaces                    |
|        CLI / REST / gNMI / Management APIs         |
+----------------------------+-----------------------+
                             |
                             v
+----------------------------------------------------+
|                CONFIG_DB (Redis DB 4)              |
|   Stable configuration: VLANs, ports, BGP, ACLs    |
+----------------------------+-----------------------+
                             |
                    (manager daemons)
                             |
                             v
+----------------------------------------------------+
|                   Linux Kernel                     |
|   ip link / bridge / neigh / addresses / routes    |
|   Netlink events: RTM_NEWLINK, RTM_NEWNEIGH, ...   |
+----------------------------+-----------------------+
                             |
                    (syncd daemons)
                             |
                             v
+-------------------------------------------------------------+
|  STATE_DB (DB 6)  &  APPL_DB (DB 0)                         |
|  Operational state from Linux  |  Desired ASIC programming  |
+----------------------------+--------------------------------+
                             |
                          orchagent
                             |
                             v
+----------------------------------------------------+
|            ASIC_DB (DB 1) & syncd daemon           |
|         SAI create/set/remove object operations    |
+----------------------------+-----------------------+
                             |
                             v
+----------------------------------------------------+
|                      ASIC Hardware                 |
+----------------------------------------------------+
```

---

## 3.3 Container Responsibilities (High-Level Summary)

### **database**
- Hosts Redis.
- Stores all SONiC DBs: CONFIG_DB, APPL_DB, STATE_DB, ASIC_DB, COUNTERS_DB.

### **mgmt-framework / config-engine**
- Process user input (CLI / REST / gNMI).
- Validate and write configuration to CONFIG_DB.

### ***mgrd processes (vlanmgrd, intfmgrd, portmgrd, etc.)**
- Watch CONFIG_DB for configuration changes.
- Apply changes to Linux (via netlink).
- Reflect Linux state into STATE_DB when appropriate.

### **swss container**
Contains:

- `portsyncd`, `intfsyncd`, `neighsyncd`, `fdbsyncd`
  - Receive netlink messages from Linux.
  - Update STATE_DB or APPL_DB accordingly.

- `orchagent`
  - Reads CONFIG_DB, STATE_DB, APPL_DB.
  - Computes the required ASIC state.
  - Writes ASIC operations into ASIC_DB.

### **syncd container**
- Hosts the syncd daemon + SAI vendor library.
- Consumes ASIC_DB operations and converts them into SAI calls.
- Polls hardware counters → writes COUNTERS_DB.
- Receives hardware notifications (MAC learning, port state).

### **bgp container**
Runs FRR daemons:

- `bgpd` — BGP protocol engine
- `zebra` — RIB management
- `staticd` — static routes

Flow: `zebra → fpmsyncd → APPL_DB → orchagent`.

### **Other containers**
- LLDP, SNMP, telemetry, teamd, etc. handle adjacent services.

---

## 3.4 Redis as SONiC’s Central Message Bus

Redis contains:

- CONFIG_DB (DB 4): User configuration  
- APPL_DB (DB 0): Intended ASIC state  
- STATE_DB (DB 6): Linux operational state  
- ASIC_DB (DB 1): SAI operations  
- COUNTERS_DB (DB 2): Hardware counters  

Key format:

```
TABLE_NAME|primary|subkey
```

Examples:

```
PORT|Ethernet0
VLAN|Vlan10
VLAN_MEMBER|Vlan10|Ethernet0
ROUTE_TABLE:10.1.1.0/24
```

## 3.5 Communication Model

Communication occurs via:

- Redis serves as a message bus or a publisher-subscriber broker;
  a large part of the inter-process communication goes through Redis.
- Linux netlink is used to write and read (or be notified) from Linux
- SAI notifications (hardware events)

For Redis communication, the daemons use **libswsscommon** which offers:

- DBConnector  
- Table  
- ProducerStateTable  
- ConsumerStateTable  
- Select  

No daemons communicate using IP sockets inside the device.

---

## 3.6 Routing Stack Architecture (High-Level)

```text
bgpd → zebra → fpmsyncd → APPL_DB → orchagent → ASIC_DB → syncd → ASIC
```

Important:

**The Linux kernel routing table is not used for data-plane forwarding.**  
Forwarding occurs only in the ASIC via SAI.

---

## 3.7 Summary

- SONiC is composed of layered, modular containers.  
- Redis is the shared state fabric tying components together.  
- Linux provides operational truth via netlink.  
- orchagent translates desired state into ASIC object operations.  
- syncd applies SAI calls and handles hardware notifications.  
