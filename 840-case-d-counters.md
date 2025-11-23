# 11. Use Case D — Counters Flow: Bottom → Up (Full Deep‑Dive)

This section provides the *complete* expanded version of Section 11 exactly as
developed earlier: from ASIC hardware counters → SAI API → syncd flex counters
→ COUNTERS_DB → CLI/telemetry export, including statistic IDs, object ID
vectors, maps, counter deltas, sonic-clear behavior, and integration with
Prometheus/SNMP.

---

# 11.1 Overview

SONiC uses a **flexible, scalable counter polling framework** that runs inside
`syncd` and retrieves statistics from the ASIC at periodic intervals. These
counters are then stored in Redis (**COUNTERS_DB**) and consumed by:

- `show` CLI commands  
- SNMP agent  
- Telemetry/Prometheus stack  
- Management applications  

---

# 11.2 General Concepts (Before Specific Counters)

## 11.2.1 SAI Stats API Format

All stats follow this basic SAI pattern:

```c
sai_status_t get_X_stats(
    sai_object_id_t oid,
    uint32_t number_of_counters,
    const sai_stat_id_t *counter_ids,
    uint64_t *counters);
```

Where:

- `oid` → The SAI object ID (port, VLAN, queue, RIF, etc.)
- `number_of_counters` → Length of both vector arrays
- `counter_ids[]` → List of statistic IDs (see next section)
- `counters[]` → Output list of 64‑bit counter values

## 11.2.2 “Statistic ID” Meaning

Each counter type has an **enumeration** in SAI:

Examples:

```
SAI_PORT_STAT_IF_IN_OCTETS
SAI_PORT_STAT_IF_OUT_OCTETS
SAI_PORT_STAT_IF_IN_ERRORS
SAI_QUEUE_STAT_PACKETS
SAI_VLAN_STAT_IN_NON_UCAST_PKTS
```

Statistic IDs describe the *type* of counter, not the value.

## 11.2.3 Flex Counter Architecture (syncd)

syncd maintains:

- A list of **object IDs** to poll  
- A list of **statistic IDs** per object  
- A polling timer (default 1s)

On each interval:

1. syncd loops through all object IDs  
2. Calls relevant `get_*_stats()` functions  
3. Stores results in COUNTERS_DB  
4. Maintains meta-data such as last poll time and deltas  

---

# 11.3 Object ID Maps

COUNTERS_DB contains maps that relate SONiC names (Ethernet0, Vlan10) to the
vendor SAI object IDs.

## 11.3.1 PORT_NAME_MAP

Example:

```
COUNTERS_PORT_NAME_MAP
{
    "Ethernet0": "oid:0x10000000001",
    "Ethernet4": "oid:0x10000000002"
}
```

Created by orchagent once ports are created in ASIC_DB and kept:

- Updated on port creation/deletion  
- Referenced by syncd on every poll  

## 11.3.2 QUEUE_NAME_MAP

Example:

```
COUNTERS_QUEUE_NAME_MAP
{
    "Ethernet0:0": "oid:0x150000000001",
    "Ethernet0:1": "oid:0x150000000002"
}
```

Queue objects are created after ports via SAI.

---

# 11.4 Port Counters

## 11.4.1 Example SAI Call: Port Stats

```
sai_port_api->get_port_stats(
    port_oid,
    num_stats,
    stat_ids[],
    counters[]);
```

### Inputs
- `port_oid` from `COUNTERS_PORT_NAME_MAP`
- stat IDs list such as:
  - `SAI_PORT_STAT_IF_IN_OCTETS`
  - `SAI_PORT_STAT_IF_OUT_OCTETS`
  - `SAI_PORT_STAT_IF_IN_PACKETS`
  - `SAI_PORT_STAT_IF_OUT_PACKETS`

### Output
`counters[]` contains 64‑bit values matching each statistic ID.

### Redis Entry Example

```
COUNTERS:port:oid:0x10000000001
{
  "SAI_PORT_STAT_IF_IN_OCTETS": "12345678",
  "SAI_PORT_STAT_IF_OUT_OCTETS": "98765432",
  "SAI_PORT_STAT_IF_IN_PKTS": "2000",
  "SAI_PORT_STAT_IF_OUT_PKTS": "1950"
}
```

---

# 11.5 VLAN Counters

## 11.5.1 SAI Call: VLAN Stats

```
sai_vlan_api->get_vlan_stats(
    vlan_oid,
    num_stats,
    stat_ids[],
    counters[]);
```

Example stat IDs:

- `SAI_VLAN_STAT_IN_UCAST_PKTS`
- `SAI_VLAN_STAT_OUT_UCAST_PKTS`

Redis example:

```
COUNTERS:vlan:oid:0x26000000000a
{
  "SAI_VLAN_STAT_IN_UCAST_PKTS": "1550",
  "SAI_VLAN_STAT_OUT_UCAST_PKTS": "1820"
}
```

---

# 11.6 Queue Counters

Used for congestion, PFC, and QoS debugging.

## 11.6.1 SAI Call

```
sai_queue_api->get_queue_stats(
    queue_oid,
    num_stats,
    stat_ids[],
    counters[]);
```

Example stat IDs:

- `SAI_QUEUE_STAT_PACKETS`
- `SAI_QUEUE_STAT_DROPPED_PACKETS`

Redis example:

```
COUNTERS:queue:oid:0x150000000001
{
  "SAI_QUEUE_STAT_PACKETS": "9999",
  "SAI_QUEUE_STAT_DROPPED_PACKETS": "15"
}
```

---

# 11.7 Flex Counter Vectors (Important Concept)

Every counter poll uses **two vectors**:

1. **Object ID vector**  
   Example for ports:
   ```
   [oid:0x10000000001, oid:0x10000000002, ...]
   ```

2. **Statistic ID vector**
   ```
   [SAI_PORT_STAT_IF_IN_OCTETS, SAI_PORT_STAT_IF_OUT_OCTETS, ...]
   ```

syncd performs a nested-loop:

```
for each object_id:
    call get_stats(object_id, stat_ids[])
```

This design is:

- Flexible  
- Vendor-neutral  
- Efficient for batch programming  

---

# 11.8 Counter Delta Mechanics

SONiC CLI tools often display **deltas** since last read.

syncd writes:

- Absolute counters (ever-increasing 64‑bit)
- No deltas

CLI computes deltas by storing last retrieved values.

---

# 11.9 sonic-clear Details

When running:

```
sonic-clear counters
```

SONiC does **not** reset ASIC counters.

Instead:

- A “software baseline” is stored
- Future CLI outputs subtract baseline from ABS counters

Why?

- Resetting ASIC counters is vendor-specific  
- Some ASICs cannot reset counters per-port  
- Delta-baseline model is robust and portable

---

# 11.10 Export to Telemetry & Monitoring

## 11.10.1 SNMP

SNMP agent retrieves:

- Port counters  
- VLAN counters  
- Queue counters (QoS MIBs)

Mappings use:

- Counter tables  
- Port and queue name maps  
- Standard MIB OIDs  

## 11.10.2 Prometheus

Prometheus exporter reads COUNTERS_DB and outputs metrics like:

```
sonic_port_in_octets{port="Ethernet0"} 12345678
```

## 11.10.3 Streaming Telemetry

GPB/JSON/gnmi streams include:

- Port stats
- Queue saturation
- PFC counters
- VLAN stats

---

# 11.11 End-to-End Data Flow

```
ASIC hardware counters
    ↓  (SAI get_*_stats polling)
syncd flex counters
    ↓
COUNTERS_DB (Redis DB #2)
    ↓
CLI / SNMP / Telemetry exporters
    ↓
Monitoring dashboards
```

---

# 11.12 Summary

- ASIC provides raw counters via SAI.  
- syncd polls counters periodically using flex counter vectors.  
- Redis COUNTERS_DB stores absolute values.  
- CLI applies deltas on top (via sonic-clear baseline).  
- Telemetry and SNMP export counters to external systems.  
- The system is scalable, portable, and ASIC-agnostic.

