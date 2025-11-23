# 13. Troubleshooting Tools & Techniques

This section provides the complete, expanded version of Section 13 exactly as
finalized earlier. It includes:  
- Redis debugging  
- Linux debugging  
- SAI/syncd debugging  
- orchagent tracing  
- Log analysis  
- Port/LAG/VLAN/FDB/route inspection tools  
- How to look up logs for specific processes, objects, and time windows  
- Common failure patterns and diagnostic checklists

---

# 13.1 Overview

Troubleshooting SONiC requires visibility into four layers:

```
Linux Kernel   ← netlink, interfaces, bridge, routes
Redis DBs      ← CONFIG_DB / APPL_DB / STATE_DB / COUNTERS_DB
syncd/SAI      ← ASIC programming & hardware status
Orchestration  ← orchagent, *mgrd daemons
```

SONiC provides rich tools at each layer. This section organizes them
systematically.

---

# 13.2 Redis Debugging

## 13.2.1 Basic Redis Inspection

Each database is indexed:

- CONFIG_DB = 4  
- APPL_DB   = 0  
- STATE_DB  = 6  
- COUNTERS_DB = 2  
- ASIC_DB = 1  

List keys:

```
redis-cli -n 4 KEYS "*PORT*"
```

Get a specific entry:

```
redis-cli -n 4 HGETALL "PORT|Ethernet0"
```

Monitor live updates:

```
redis-cli -n 0 MONITOR
```

---

# 13.3 Linux Debugging Tools

## 13.3.1 Interface State

```
ip link show
ip -d link show Ethernet0
```

## 13.3.2 IP Routes

```
ip route show
ip -4 route get 8.8.8.8
```

## 13.3.3 ARP/ND

```
ip neigh show
ip -6 neigh show
```

## 13.3.4 Bridge

```
bridge vlan show
bridge fdb show
```

---

# 13.4 syncd and SAI Troubleshooting

## 13.4.1 Enable SAI Logging

```
sudo sai.profile set SAI_LOG_LEVEL NOTICE
```

Vendor-specific, but typically written to `/var/log/swss/sairedis.rec`.

## 13.4.2 View syncd Logs

```
sudo less /var/log/swss/swss.rec
sudo less /var/log/swss/sairedis.rec
```

Shows SAI create/set/remove operations.

---

# 13.5 orchagent Debugging

## 13.5.1 orchagent Logs

```
sudo tail -f /var/log/swss/orchagent.log
```

Look for:

- FDB/route programming  
- Neighbor updates  
- VLAN/port events  
- SAI object errors  

## 13.5.2 Tracing SAI Objects Created by orchagent

In `ASIC_DB`:

```
redis-cli -n 1 KEYS "*SAI_OBJECT_TYPE_ROUTE_ENTRY*"
```

Dump one object:

```
redis-cli -n 1 HGETALL "ASIC_STATE:SAI_OBJECT_TYPE_ROUTE_ENTRY:{...}"
```

---

# 13.6 Daemon-Specific Tools

## 13.6.1 portsyncd

Check operational state transitions:

```
sudo tail -f /var/log/swss/portsyncd.log
```

## 13.6.2 intfmgrd / ifmgrd

```
sudo tail -f /var/log/swss/intfmgrd.log
sudo tail -f /var/log/swss/ifmgrd.log
```

Shows MTU, IP, VRF, and admin-state handling.

## 13.6.3 fdbsyncd

For FDB issues:

```
sudo tail -f /var/log/swss/fdbsyncd.log
```

---

# 13.7 Inspecting VLAN / FDB / LAG State

## 13.7.1 VLANs

```
show vlan brief
show vlan config
```

## 13.7.2 FDB Table

```
show mac
show mac count
```

For Redis-level view:

```
redis-cli -n 0 KEYS "FDB_TABLE*"
```

## 13.7.3 LAGs

```
show interfaces portchannel
show lacp internal
```

---

# 13.8 Queue, QoS, and PFC Debugging

```
show queue counters
show pfc counters
show priority-group counters
```

Inspect syslogs for PFC storm detection or headroom issues.

---

# 13.9 How to Find Logs by Process / Object / Time Window

## 13.9.1 Logs for a Specific Process

Processes log to `/var/log/swss/*.log`.

Examples:

```
grep -i "Ethernet0" /var/log/swss/orchagent.log
grep -i "Vlan10" /var/log/swss/vlanmgrd.log
```

## 13.9.2 Logs for a Specific Object

Look for:

- MAC  
- IP  
- Port name  
- VLAN name  
- Route prefix  

Examples:

```
grep "00:11:22:33:44:55" /var/log/swss/fdbsyncd.log
grep "10.1.1.1" /var/log/swss/neighsyncd.log
grep "0.0.0.0/0" /var/log/swss/orchagent.log
```

## 13.9.3 Logs in a Specific Time Window

```
sed -n '/2025-01-05 14:10/,/2025-01-05 14:30/p' /var/log/swss/orchagent.log
```

Or using journal:

```
journalctl -u swss.service --since "14:00" --until "14:30"
```

---

# 13.10 Common Failure Scenarios & Diagnostics

## 13.10.1 Ports Down Unexpectedly

Checklist:

- `ip link`  
- `show interfaces status`  
- `portsyncd.log`  
- SAI link-status events  
- Cable / module issues  

## 13.10.2 FDB Not Learning

Checklist:

- VLAN membership correct?  
- Port state up?  
- Flooding allowed?  
- bridge fdb shows entries?  
- fdbsyncd receiving events?  

## 13.10.3 Routes Missing

Checklist:

- BGP session state  
- zebra logs  
- fpmsyncd → APPL_DB  
- orchagent → ASIC_DB  
- ASIC SAI create failures  

## 13.10.4 Neighbors Stale / Unreachable

Checklist:

- ARP/ND table  
- Port down?  
- VLAN tagging correct?  
- MAC aging?  
- orchagent resolving neighbors?  

---

# 13.11 Summary

Troubleshooting in SONiC spans the Linux kernel, Redis databases, SAI/syncd,
orchagent, and the mgmt/control-plane daemons. Effective debugging uses a
combination of:

- Redis queries  
- Linux network tools  
- SAI/SAIREDIS logs  
- orchagent traces  
- Per-daemon logs  
- CLI and telemetry  

This completes Section 13 with all the deep-dive details.

