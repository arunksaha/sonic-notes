# 15. Appendix B — Redis Primer for SONiC Developers

This appendix delivers the *full, detailed version* of the Redis deep‑dive we finalized,
focusing strictly on:

1. **Basic Redis fundamentals** (relevant commands, data types, and concepts), and  
2. **Exactly how Redis is used in SONiC internally**, including DB layout, table
   modeling, notification mechanisms, interaction patterns, and best practices.

The goal is to give a SONiC developer enough knowledge to *understand, debug, and extend*
Redis‑based interactions across the system.

---

# 15.1 Why Redis?

SONiC relies on Redis as its **central IPC (inter‑process communication) bus**.
Redis gives SONiC:

- Fast in‑memory operations  
- Simple data modeling (hashes)  
- Deterministic update ordering  
- A clean separation between:
  - *Configuration* (CONFIG_DB)
  - *Desired state* (APPL_DB)
  - *Operational state* (STATE_DB)
  - *Hardware model* (ASIC_DB)
  - *Statistics* (COUNTERS_DB)

Redis is therefore a **live operational database**, 
not a general‑purpose key‑value store.

---

# 15.2 Basic Redis Concepts (Independent of SONiC)

This section provides foundational Redis knowledge every SONiC developer needs.

---

## 15.2.1 Redis Databases

Redis supports multiple logical DBs.  
SONiC uses DB numbers heavily.

Connect to a DB:

```
redis-cli -n 4
```

Here:
- `-n 4` selects logical DB #4  
- Redis DBs are independent namespaces  

---

## 15.2.2 Redis Hash (Most Important Type in SONiC)

A **hash** is a lightweight key–value dictionary.

Create/update a row:

```
HSET PORT|Ethernet0 speed 1000 admin_status up
```

Read the row:

```
HGETALL PORT|Ethernet0
```

Delete the row:

```
DEL PORT|Ethernet0
```

Hashes are used because:

- They store structured data  
- Individual fields can be updated atomically  
- They are extremely lightweight in Redis  

---

## 15.2.3 Key Conventions

Key listing:

```
KEYS "VLAN*"
```

Check if a key exists:

```
EXISTS PORT|Ethernet0
```

Monitor changes (live):

```
MONITOR
```

---

## 15.2.4 String Operations (Rarely Used in SONiC)

Example:

```
SET LOGLEVEL "NOTICE"
```

SONiC almost always prefers **hashes** for table rows.

---

# 15.3 SONiC’s Multi‑DB Redis Architecture

SONiC splits responsibilities across several Redis logical DBs:

| DB | Name | Purpose |
|----|------|---------|
| 0  | APPL_DB      | Desired state from daemons → orchagent |
| 1  | ASIC_DB      | SAI object model: orchagent → syncd |
| 2  | COUNTERS_DB  | Polling statistics from flex counters |
| 4  | CONFIG_DB    | Startup + admin configuration |
| 6  | STATE_DB     | Operational status reported by daemons |

(Other DBs exist but are not needed for day‑to‑day development.)

This separation enforces strict boundaries between:

- Admin intent  
- Desired hardware programming  
- Actual hardware state  
- Device operational state  

---

# 15.4 SONiC Table Modeling in Redis

SONiC models every “table” as keys with a **prefix + key** pattern:

```
TABLE_NAME|ROW_KEY
TABLE_NAME|ROW_KEY|SUBKEY
```

Examples:

```
PORT|Ethernet0
VLAN|Vlan10
VLAN_MEMBER|Vlan10|Ethernet0
FDB_TABLE|Vlan20|00:11:22:33:44:55
```

### Why this format?

- Flat strings work fastest in Redis  
- Easy prefix searches  
- Avoids nested JSON overhead  
- Matches Yang‑like hierarchical modeling  

---

## 15.4.1 Schema Example — VLAN Table

```
VLAN|Vlan10
{
    "vlanid": "10",
    "admin_status": "up"
}
```

## 15.4.2 Schema Example — VLAN Member Table

```
VLAN_MEMBER|Vlan10|Ethernet0
{
    "tagging_mode": "untagged"
}
```

## 15.4.3 Schema Example — FDB Table

```
FDB_TABLE:Vlan20:00:11:22:33:44:55
{
    "port": "Ethernet4",
    "type": "dynamic"
}
```

---

# 15.5 Redis Read/Write Patterns in SONiC

SONiC provides a very consistent read/write pattern across DBs:

---

## 15.5.1 CONFIG_DB → *mgrd → Linux + APPL_DB

Example:

```
config vlan add 10
```

1. CLI writes into **CONFIG_DB**  
2. Daemon (`vlanmgrd`) reads CONFIG_DB  
3. Daemon updates Linux (bridge, VLAN interface)  
4. Daemon writes into **APPL_DB** (desired state)  

---

## 15.5.2 APPL_DB → orchagent → ASIC_DB → syncd → ASIC

Orchagent:

- Reads APPL_DB  
- Writes corresponding entries to ASIC_DB  
- syncd programs ASIC via SAI  

---

## 15.5.3 Hardware → syncd → *syncd → APPL_DB → orchagent

For MAC learning / aging / port link‑state:

- ASIC raises SAI event  
- syncd receives  
- fdbsyncd or portsyncd writes APPL_DB / STATE_DB  
- orchagent updates ASIC programming  

---

# 15.6 Redis Notification Model in SONiC

SONiC **does not use raw Redis pub/sub**.  
It uses a more reliable mechanism provided by *libswsscommon*.

Key abstractions:

---

## 15.6.1 ProducerStateTable

Used by writers (daemons) to insert/update “desired state” with notification.

```
ProducerStateTable("VLAN_TABLE")
```

Operations:

- `set(key, field_value_pairs)`
- `del(key)`

A notification is queued to orchagent.

---

## 15.6.2 ConsumerStateTable

Used by readers (orchagent or other daemons) to consume events.

Supports multiple-table selection:

```
Select()
ConsumerStateTable("PORT_TABLE")
ConsumerStateTable("VLAN_TABLE")
ConsumerStateTable("FDB_TABLE")
```

Event-driven, not polling.

---

## 15.6.3 Table (direct access)

For daemons reading CONFIG_DB or STATE_DB:

```
Table("PORT_TABLE")
hget()
hgetall()
```

No notifications generated.

---

# 15.7 Redis Persistence Model in SONiC

Redis in SONiC:

- Runs **in-memory** (no RDB/AOF persistence)
- CONFIG_DB is rebuilt from `/etc/sonic/config_db.json`
- Other DBs rebuilt dynamically by daemons

During **warm reboot**:
- Redis container is **not restarted**
- All DBs remain intact
- syncd + orchagent reconcile ASIC state

This enables:
- MAC table rebuild  
- Neighbor table rebuild  
- Route replay  
- Rapid warm reboot  

---

# 15.8 Debugging Redis in SONiC

### List all keys:

```
redis-cli -n 0 KEYS "*"
```

### Dump a table row:

```
redis-cli -n 4 HGETALL "PORT|Ethernet0"
```

### Live monitor:

```
redis-cli -n 0 MONITOR
```

### Check Redis container log:

```
docker logs redis
```

### Identify table usage:

```
redis-cli -n 0 KEYS "FDB_TABLE*"
redis-cli -n 6 KEYS "PORT_TABLE*"
```

---

# 15.9 Summary

This appendix covered:

- Redis fundamentals (hashes, keys, commands)
- How SONiC models tables using prefix-based keys
- Multi‑DB organization and purpose
- ConsumerStateTable / ProducerStateTable usage
- Direct read/write patterns
- Redis persistence and warm reboot behavior
- Debugging Redis in a running SONiC system

Redis is the **core data bus** that enables SONiC’s modular, multi-process architecture.

Understanding Redis deeply is essential for:

- Developing new SONiC daemons  
- Extending features  
- Debugging complex system interactions  
- Performing system bring‑up  
- Reading ASIC programming pipelines  



