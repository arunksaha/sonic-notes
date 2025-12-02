# 7. SONiC Data Flow Architecture (Top-to-Bottom Overview)

This section provides a unified view of how configuration, operational state,
and hardware state propagate through SONiC. It ties together processes,
databases, and Linux interactions into a coherent layered model.


## 7.1 Data Flow Layers (Conceptual Overview)

SONiC can be viewed as a layered pipeline:

```
+------------------------------------------------------+
|                 User Interfaces                      |
|    CLI / REST / gNMI / Management Tools              |
+-------------------------------+----------------------+
                                |
                                v
+------------------------------------------------------+
|                 CONFIG_DB (User Intent)              |
+-------------------------------+----------------------+
                                |
                        (*mgrd daemons)
                                |
                                v
+------------------------------------------------------+
|                  Linux Kernel State                  |
|   Link state / IPs / VLANs / FDB / Neighbors         |
+-------------------------------+----------------------+
                                |
                      (syncd-side helper daemons)
                                |
                                v
+------------------------------------------------------+
|       APPL_DB (Intent derived from operations)       |
|       STATE_DB (Operational Truth from Linux)        |
+-------------------------------+----------------------+
                                |
                           orchagent
                                |
                                v
+------------------------------------------------------+
|       ASIC_DB (SAI Object Operations for ASIC)       |
+-------------------------------+----------------------+
                                |
                              syncd
                                |
                                v
+------------------------------------------------------+
|                   ASIC Hardware                       |
+------------------------------------------------------+
```

---

## 7.2 Explanation of Flow

### **Step 1 — User Input**
Configuration is entered through:
- CLI (`config ...`)
- RESTCONF
- gNMI
- Startup configuration files

### **Step 2 — CONFIG_DB**
User intent is written here by management-plane processes.

Examples:
- PORT|Ethernet\*
- VLAN|Vlan10
- VLAN_MEMBER|Vlan10|Ethernet0

### **Step 3 — \*mgrd Applies Changes**
Daemons such as:
- vlanmgrd
- portmgrd
- intfmgrd

convert CONFIG_DB rows into Linux objects using equivalent of:
- `ip link`
- `bridge vlan`
- `ip address`

### **Step 4 — Linux Kernel Generates Events**
Linux updates:
- link status
- ARP/ND changes
- VLAN membership
- MAC learning
- MTU and operational speed

Events are emitted via netlink.

### **Step 5 — \*syncd Daemons Reflect Events**
The following are *syncd helper daemons in the swss container,
different from the syncd container or the syncd daemon inside it.
- portsyncd → STATE_DB.PORT_TABLE
- intfsyncd → STATE_DB.INTERFACE_TABLE
- neighsyncd → APPL_DB.NEIGH_TABLE
- fdbsyncd → APPL_DB.FDB_TABLE

These represent the operational reality of the device.

### **Step 6 — orchagent Computes ASIC State**
orchagent reads:
- CONFIG_DB (configuration)
- STATE_DB (operational state)
- APPL_DB (intent from protocol/learning)

orchagent builds SAI object requests:
- Create VLAN
- Add VLAN members
- Program routes
- Program neighbors
- Program next-hop groups
- Add/remove MAC entries

It writes these to **ASIC_DB**.

### **Step 7 — syncd container daemon programs the ASIC**
syncd daemon:
- Reads ASIC_DB
- Converts entries into SAI API calls
- Applies them using vendor SDK
- Receives notifications (MAC, port state)
- Writes counters into COUNTERS_DB

### **Step 8 — Hardware Behavior**
The ASIC performs:
- L2 switching
- L3 routing
- ECMP
- ACL
- Buffer management
- Queue scheduling

---

## 7.3 Key Insight

The system is **not** a push-only architecture.
It is a **feedback loop**:

```
CONFIG_DB → Linux → STATE_DB/APPL_DB → orchagent → ASIC_DB → ASIC → notifications → syncd-side daemons → Redis → orchagent
```

This ensures resiliency and consistency across reboots and operational events.

---

## 7.4 Summary

This section ties together concepts introduced earlier:

- CONFIG_DB = Intent  
- Linux = Operational Source of Truth  
- STATE_DB + APPL_DB = Reflected State  
- orchagent = Decision Maker  
- ASIC_DB = SAI commands  
- syncd = Executor  
- ASIC = Final dataplane  

These relationships form the backbone of all use cases (VLAN config, routes,
MAC learning, counters, port state transitions) covered in subsequent sections.
