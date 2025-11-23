# 12. Use Case E — Port State Change (Bottom → Up)

This section provides the complete, long-form version of Section 12 exactly as 
we finalized earlier: ASIC link state, SAI port notifications, syncd → 
portsyncd → APPL_DB → orchagent flow, Linux kernel netlink interaction, Redis 
STATE_DB updates, and final propagation to CLI and telemetry.

---

# 12.1 Overview

Port state changes (up/down) originate in **ASIC hardware** and propagate 
upwards through SONiC components. The complete event path is:

```
ASIC → SAI port notification → syncd daemon → portsyncd 
     → STATE_DB / APPL_DB updates → orchagent 
     → ASIC reprogramming (if needed) → kernel netlink
     → show CLI / telemetry
```

A port state change can be triggered by:

- Cable unplug/plug  
- Remote partner link fault  
- Auto-negotiation outcome  
- PHY event  
- LOS (Loss of Signal)  
- Admin down / up  

---

# 12.2 Step 1 — ASIC Detects Link Event

ASIC SerDes and PHY logic monitor signal integrity.

Events detected:

- `PORT_LINK_UP`
- `PORT_LINK_DOWN`
- Auto-negotiation complete
- FEC lock / error thresholds
- Duplex/speed changes

ASIC then generates a **SAI_PORT_STATE_CHANGE** event.

---

# 12.3 Step 2 — SAI → syncd Port Notification

Example vendor SAI callback:

```c
void on_port_state_change(
    uint32_t count,
    const sai_port_oper_status_notification_t* data) 
{
    // Example:
    // data[i].port_id = oid:0x10000000001
    // data[i].port_state = SAI_PORT_OPER_STATUS_UP
}
```

syncd receives these events and places them into a notification queue for 
`portsyncd`.

---

# 12.4 Step 3 — syncd → portsyncd Event Transfer

portsyncd listens on a UNIX channel exposed by syncd to receive port-oper-state 
messages.

Incoming message example:

```
port_id=oid:0x10000000001
state=SAI_PORT_OPER_STATUS_DOWN
```

---

# 12.5 Step 4 — portsyncd Writes to Redis

portsyncd updates:

### **STATE_DB.PORT_TABLE**

Key:
```
PORT_TABLE|Ethernet0
```

Example data:

```
{
    "oper_status": "down",
    "speed": "100G",
    "mtu": "9100"
}
```

### Why STATE_DB?

- STATE_DB reflects **operational** (runtime) hardware state  
- CONFIG_DB reflects administrative intent  

---

# 12.6 Step 5 — orchagent Consumes STATE_DB Changes

orchagent monitors STATE_DB and, upon detecting a port-down:

- Disables dependent objects:
  - Host interfaces
  - Bridge ports
  - Queues
  - Scheduler groups if needed

- Removes or disables SAI objects that require a live port:
  - Neighbor entries  
  - Next-hop objects  
  - Routes via this port (if no alternative)  

- Updates:
  - FDB entries learned on that port  
  - VLAN membership operational state  

---

# 12.7 Step 6 — Linux Kernel Netlink Interactions

When a port link changes:

- SONiC notifies kernel using netlink (`RTM_NEWLINK`)  
- Kernel updates:
  - Interface oper state  
  - `ip link show`  
  - bridge port state if the port belongs to a Linux bridge  

Example kernel view:

```
$ ip link show Ethernet0
2: Ethernet0: <BROADCAST,MULTICAST> mtu 9100 state DOWN ...
```

The kernel oper state follows:

- ASIC oper state (hardware)  
- SAI notifications → syncd → portsyncd → netlink  

---

# 12.8 Step 7 — “show interfaces status” Output

CLI data sources:

- STATE_DB (oper_status)
- CONFIG_DB (admin_state, description)
- APPL_DB (port speed, ifmgrd updates)

Example:

```
$ show interfaces status Ethernet0
Ethernet0  down  100G  N/A  N/A
```

---

# 12.9 Example End-to-End Event Flow

```
[1] Cable unplugged
    ↓
[2] ASIC detects LOSS OF SIGNAL
    ↓
[3] SAI_PORT_STATE_CHANGE event → syncd
    ↓
[4] syncd pushes to portsyncd
    ↓
[5] portsyncd writes STATE_DB PORT_TABLE
    ↓
[6] orchagent reacts:
       - disables bridge_port
       - invalidates neighbors
       - flushes FDB entries on this port
    ↓
[7] Kernel netlink update triggers Linux interface down
    ↓
[8] CLI shows port as operationally DOWN
    ↓
[9] Telemetry exporters send updated state
```

---

# 12.10 Special Case: Admin-Down vs Oper-Down

Admin-controlled:

```
config interface shutdown Ethernet0
```

Writes to:

```
CONFIG_DB PORT|Ethernet0 admin_status=down
```

orchagent sets:

- SAI_PORT_ATTR_ADMIN_STATE = false  

But **oper_status may remain up** until ASIC link-down occurs.

---

# 12.11 Special Case: MAC/Neighbor Flush on Link-Down

orchagent performs:

- `sai_fdb_flush(FDB_FLUSH_PORT, port_oid)`
- neighbor invalidation on RIFs associated with the port  
- route re-evaluations

Redis example:

```
del FDB_TABLE:Vlan10:00:11:22:33:44:55
```

---

# 12.12 VLAN Membership Impacts

When a port goes down, VLAN operational membership is updated:

STATE_DB:

```
VLAN_MEMBER_TABLE|Vlan10|Ethernet0
{
    "state": "inactive"
}
```

This allows upper layers to know:

- L2 connectivity changes  
- Flood domains adjusted  
- ARP/ND behavior changes  

---

# 12.13 Interaction with ifmgrd and intfmgrd

If part of a routed port:

- ifmgrd updates Linux interface IP assignment  
- intfmgrd pushes admin MTU, IP, and VRF information  
- Link-down causes:
  - kernel routes invalidation  
  - ARP behavior changes  

---

# 12.14 Telemetry and Monitoring

Telemetry exporters emit:

```
port_oper_status{port="Ethernet0"} 0
```

Labels include:

- port name  
- speed  
- admin state  
- oper state  
- MAC address  

---

# 12.15 Summary

SONiC propagates port link state bottom → upward using:

- ASIC hardware detection  
- SAI events  
- syncd notification  
- portsyncd Redis updates  
- orchagent reaction  
- Linux netlink propagation  
- CLI & telemetry reflection  

Port state change is one of SONiC’s most important operational fast paths and is
optimized for minimal latency and correctness.

