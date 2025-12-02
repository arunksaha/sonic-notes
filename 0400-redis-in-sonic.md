# 4. Redis in SONiC: Databases, Tables, and Schemas

Redis is the central message bus and state repository in SONiC. Multiple SONiC
containers read and write to different Redis databases, each serving a specific
role within the system.

This section documents the key Redis databases, table naming conventions,
schemas, and examples (focused only on the tables relevant to the use cases
covered later in the document).


## 4.1 Overview of SONiC Redis Databases

SONiC uses a single Redis instance with multiple logical databases, each
identified by an integer DB number.

| Database Name   | DB # | Purpose 
|-----------------|------|-------------------------------------------------------------------
| **APPL_DB**     | 0    | Holds desired ASIC state produced by daemons (FDB, routes, neighbors, etc.) |
| **ASIC_DB**     | 1    | Stores SAI object representations consumed by syncd to program the ASIC |
| **COUNTERS_DB** | 2    | Holds hardware counter data (port, queue, VLAN counters) |
| **CONFIG_DB**   | 4    | Stores user configuration and serves as the source of truth |
| **STATE_DB**    | 6    | Reflects operational state from Linux or daemons (link state, neighbor state) |

These represent the **minimum set** required for understanding the five use
cases (VLAN config, BGP routes, MAC learning, counters, port state changes).

> Note: SONiC contains many more tables across these DBs, but this section only
> lists the tables relevant to our use cases to keep the document focused.


## 4.2 SONiC Key Format

SONiC stores tables using a **flattened key format**:

```
TABLE_NAME|key1|key2|...  → Redis hash
```

Examples:

```
VLAN|Vlan10
PORT|Ethernet0
VLAN_MEMBER|Vlan10|Ethernet0
ROUTE_TABLE:10.1.1.0/24
FDB_TABLE:Vlan20:00:11:22:33:44:55
```

Key characteristics:

- `|` is used to separate table name and keys.
- The table name always appears as a prefix.
- A single Redis hash represents one logical table row.
- Keys may contain 1 component (e.g., port), 2 components (VLAN+port), or more.

This approach emulates relational-style rows within Redis.

SONiC also prefixes some tables using `:` instead of `|`, especially in APPL_DB
and COUNTERS_DB. Both patterns exist and are part of SONiC’s conventions.


## 4.3 Redis CLI Usage

To inspect Redis, use:

```
redis-cli -n <db_number> <command>
```

Example:

```
redis-cli -n 4 HGETALL "VLAN|Vlan10"
```

Sample output:

```
1) "vlanid"
2) "10"
3) "admin_status"
4) "up"
```

Explanation:

- The command reads a single hash entry.
- The output appears as alternating list entries (key, value).
- Human-readable formatting can be done with scripts or tooling.

Please refer to the Appendix for additional details on Redis.


## 4.4 CONFIG_DB Tables (DB 4)

These tables hold the **user configuration**, which *mgrd daemons read* and
apply to Linux kernel state.

A few relevant tables from this DB are described below.


### 4.4.1 PORT Table

**Motivation:**  Defines physical port properties.

**Typical writers:** mgmt-framework, config-engine.  
**Typical readers:** portmgrd.

**Table key format:**

```
PORT|EthernetX
```

**Fields include:**

- `admin_status` — up/down
- `speed` — in Mbps
- `fec` — forward error correction mode
- `mtu` — max frame size

**Example:**

```
redis-cli -n 4 HGETALL "PORT|Ethernet0"
```

Output:

```
1) "admin_status"
2) "up"
3) "speed"
4) "100000"
5) "fec"
6) "rs"
7) "mtu"
8) "9100"
```

### 4.4.2 VLAN Table

**Motivation:**  Declare existence of VLANs.

**Writers:** mgmt-framework.  
**Readers:** vlanmgrd.

**Key:**

```
VLAN|Vlan10
```

**Fields:**

- `vlanid` — VLAN ID
- `admin_status` — up/down

Example:

```
redis-cli -n 4 HGETALL "VLAN|Vlan10"
```

Output:

```
1) "vlanid"
2) "10"
3) "admin_status"
4) "up"
```

### 4.4.3 VLAN_MEMBER Table

**Motivation:**  Defines membership of an interface within a VLAN.

**Writer:** mgmt-framework.  
**Reader:** vlanmgrd.

Key:

```
VLAN_MEMBER|Vlan10|Ethernet0
```

Fields:

- `tagging_mode` — tagged/untagged

Example:

```
redis-cli -n 4 HGETALL "VLAN_MEMBER|Vlan10|Ethernet0"
```

Output:

```
1) "tagging_mode"
2) "untagged"
```

## 4.5 APPL_DB Tables (DB 0)

APPL_DB represents **desired ASIC state**, produced mostly by *syncd daemons*
(fdbsyncd, neighsyncd, fpmsyncd) and consumed by orchagent.


### 4.5.1 ROUTE_TABLE

**Motivation:** Carries routes to be programmed into the ASIC.

**Writer:** fpmsyncd (routes from zebra).  
**Reader:** orchagent.

Key:

```
ROUTE_TABLE:10.1.1.0/24
```

Fields include:

- `nexthop`
- `ifname`

Example:

```
redis-cli -n 0 HGETALL "ROUTE_TABLE:10.1.1.0/24"
```

Output:

```
1) "nexthop"
2) "10.0.0.57"
3) "ifname"
4) "Ethernet16"
```


### 4.5.2 FDB_TABLE

**Motivation:**  Reflects MAC learning, moves, and aging.

**Writer:** fdbsyncd.  
**Reader:** orchagent.

Key:

```
FDB_TABLE:Vlan20:00:11:22:33:44:55
```

Fields:

- `port` — SONiC port name
- `type` — dynamic/static

Example:

```
redis-cli -n 0 HGETALL "FDB_TABLE:Vlan20:00:11:22:33:44:55"
```

Output:

```
1) "port"
2) "Ethernet16"
3) "type"
4) "dynamic"
```

### 4.5.3 NEIGH_TABLE

**Motivation:**  Tracks neighbors (ARP/ND).

**Writer:** neighsyncd.  
**Reader:** orchagent.

Key:

```
NEIGH_TABLE:Ethernet16:10.0.0.57
```

Fields:

- `neigh` — MAC address

Example:

```
redis-cli -n 0 HGETALL "NEIGH_TABLE:Ethernet16:10.0.0.57"
```

Output:

```
1) "neigh"
2) "00:11:22:33:44:55"
```


## 4.6 STATE_DB Tables (DB 6)

These tables reflect **Linux operational state**, not configuration intent.


### 4.6.1 PORT_TABLE (State)

**Motivation:**  Provide real-time Linux link state.

**Writer:** portsyncd.  
**Reader:** orchagent.

Key:

```
PORT_TABLE|Ethernet16
```

Fields may include:

- `oper_status` — up/down
- `speed` — observed speed
- `mtu` — actual configured MTU

Example:

```
redis-cli -n 6 HGETALL "PORT_TABLE|Ethernet16"
```

Output:

```
1) "oper_status"
2) "down"
```


### 4.6.2 VLAN_MEMBER_TABLE (State)

**Motivation:**  Reflects whether Linux successfully applied VLAN membership.

**Writer:** vlanmgrd.  
**Reader:** orchagent.

Key:

```
VLAN_MEMBER_TABLE|Vlan10|Ethernet0
```

Fields:

- `state` — ok/error

Example:

```
redis-cli -n 6 HGETALL "VLAN_MEMBER_TABLE|Vlan10|Ethernet0"
```


## 4.7 ASIC_DB Tables (DB 1)

ASIC_DB stores **SAI object representations** that orchagent wants syncd to
apply to the ASIC.

**Motivation:**  Provide syncd with instructions on SAI create/set/remove operations.

**Writer:** orchagent.  
**Reader:** syncd.

Example key:

```
ASIC_STATE:SAI_OBJECT_TYPE_VLAN:oid:0x26000000000a
```

Fields include:

- `SAI_VLAN_ATTR_VLAN_ID`
- `SAI_VLAN_ATTR_MEMBER_LIST`

Example snippet:

```
redis-cli -n 1 KEYS "ASIC_STATE:SAI_OBJECT_TYPE_VLAN*"
```


## 4.8 COUNTERS_DB Tables (DB 2)

COUNTERS_DB holds **hardware counters** for ports, queues, VLANs, etc.

### 4.8.1 COUNTERS_PORT_NAME_MAP

This table maps from port name to SAI OID.

Example 1:
```
redis-cli -n 2 HGETALL "COUNTERS_PORT_NAME_MAP"
```
Output
```
1) "Ethernet0"
2) "0x100000000001"
3) "Ethernet4"
4) "0x100000000002"
5) "Ethernet8"
6) "0x100000000003"
7) "Ethernet12"
8) "0x100000000004"
```

Example 2:
```
redis-cli -n 2 HGET "COUNTERS_PORT_NAME_MAP" "Ethernet0"
```
Output
```
"0x100000000001"
```

### 4.8.2 COUNTERS
This table stores counters indexed by OID.

Example
```
redis-cli -n 2 HGETALL "COUNTERS:oid:0x100000000001"
```
Output
```
1) "SAI_PORT_STAT_IF_IN_OCTETS"
2) "9834759384"
3) "SAI_PORT_STAT_IF_OUT_OCTETS"
4) "13847598347"
5) "SAI_PORT_STAT_IF_IN_UCAST_PKTS"
6) "43827592"
7) "SAI_PORT_STAT_IF_OUT_UCAST_PKTS"
8) "42839485"
9) "SAI_PORT_STAT_IF_IN_ERRORS"
10) "0"
11) "SAI_PORT_STAT_IF_OUT_ERRORS"
12) "0"
```

## 4.9 Summary

This section covered:

- Key Redis databases relevant to SONiC data flow
- Table naming conventions
- Schema structures
- Example redis-cli queries with explanations
- Writer/reader responsibilities for each table

Subsequent sections link all of this to real-world flows (VLAN configuration,
BGP routes, MAC learning, counters, and port state transitions).
