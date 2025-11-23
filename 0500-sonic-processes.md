
# 5. SONiC Processes and Their Read/Write Responsibilities

SONiC consists of multiple containers, each containing one or more daemons.
Communication between these daemons occurs through Redis and Linux netlink.
Understanding which process reads or writes which Redis tables is essential for
tracing system behavior and debugging.

This section groups processes by container and describes their roles, the
tables they interact with, and how they drive configuration or state upward or
downward through the system.

---

## 5.1 Management Plane Processes (mgmt-framework, config-engine)

These processes implement user-facing interfaces:

- CLI (`config ...`)
- REST/RESTCONF
- gNMI

### Responsibilities

- Receive configuration from the user.
- Validate and normalize inputs.
- Write user intent into **CONFIG_DB**.

### Redis Interactions

| Component          | Reads From | Writes To     |
|-------------------|------------|---------------|
| mgmt-framework    | CONFIG_DB  | CONFIG_DB     |
| config-engine     | CONFIG_DB  | CONFIG_DB     |

---

## 5.2 Control Plane Processes (bgp container — FRR)

The `bgp` container hosts the routing stack (FRR). It contains:

- `bgpd` — BGP protocol engine  
- `zebra` — central RIB and FIB manager  
- `staticd` — static route manager  

### Responsibilities

- Learn routes from BGP neighbors.
- Maintain best-path selection.
- Produce routes for SONiC’s data plane.

### Internal Flow

```
bgpd → zebra → fpmsyncd → APPL_DB → orchagent
```

### Key Points

- **Linux kernel routing table is not used** for forwarding.
- zebra sends routes using the **FPM (Forwarding Plane Manager)** socket.
- `fpmsyncd` listens on the FPM socket and writes routes into APPL_DB.

---

## 5.3 Manager Daemons (*mgrd group)

Located in the `swss` container:

- `vlanmgrd`
- `portmgrd`
- `intfmgrd`
- `nbrmgrd` (older versions)

### Responsibilities

- Watch CONFIG_DB for configuration changes.
- Apply those changes to Linux kernel objects using netlink.
- Reflect Linux operational results into STATE_DB.

### Redis Interactions

| Manager Daemon | Reads From  | Writes To   |
|----------------|-------------|-------------|
| vlanmgrd       | CONFIG_DB   | STATE_DB    |
| portmgrd       | CONFIG_DB   | STATE_DB    |
| intfmgrd       | CONFIG_DB   | STATE_DB    |

---

## 5.4 syncd-Side Daemons (*syncd group)

These daemons run in the `swss` container and receive Linux kernel events:

- `portsyncd`  
- `fdbsyncd`  
- `neighsyncd`  
- `intfsyncd`  

### Responsibilities

- Receive link, neighbor, IP, and FDB events via netlink.
- Publish these operational updates to Redis.

### Typical Behavior

| Process     | Event Source | Writes To     |
|-------------|--------------|----------------|
| portsyncd   | RTM_NEWLINK  | STATE_DB       |
| neighsyncd  | RTM_NEWNEIGH | APPL_DB        |
| fdbsyncd    | FDB events   | APPL_DB        |
| intfsyncd   | RTM_NEWADDR  | STATE_DB       |

---

## 5.5 orchagent (Core Orchestration Engine)

Runs in the `swss` container.

### Responsibilities

- Reads CONFIG_DB, STATE_DB, and APPL_DB.
- Determines required ASIC state.
- Writes SAI operations to ASIC_DB.

### Redis Interactions

| Orchagent | Reads From              | Writes To |
|-----------|--------------------------|-----------|
| orchagent | CONFIG_DB, STATE_DB, APPL_DB | ASIC_DB |

---

## 5.6 syncd Container (SAI Execution Engine)

The `syncd` container hosts:

- syncd daemon  
- SAI vendor library  
- ASIC SDK  

### Responsibilities

- Apply SAI operations from ASIC_DB.
- Poll ASIC counters and store them in COUNTERS_DB.
- Emit hardware notifications (MAC learn, port state) to swss daemons.

### Redis Interactions

| Component    | Reads From | Writes To     |
|--------------|------------|---------------|
| syncd daemon | ASIC_DB    | COUNTERS_DB   |

---

## 5.7 Summary Table (Read/Write Matrix)

| Process         | CONFIG_DB | STATE_DB | APPL_DB | ASIC_DB | COUNTERS_DB |
|-----------------|-----------|----------|---------|----------|--------------|
| mgmt-framework  | W         | -        | -       | -        | -            |
| config-engine   | W         | -        | -       | -        | -            |
| vlanmgrd        | R         | W        | -       | -        | -            |
| portmgrd        | R         | W        | -       | -        | -            |
| intfmgrd        | R         | W        | -       | -        | -            |
| portsyncd       | -         | W        | -       | -        | -            |
| neighsyncd      | -         | -        | W       | -        | -            |
| fdbsyncd        | -         | -        | W       | -        | -            |
| intfsyncd       | -         | W        | -       | -        | -            |
| fpmsyncd        | -         | -        | W       | -        | -            |
| orchagent       | R         | R        | R       | W        | -            |
| syncd daemon    | -         | -        | -       | R        | W            |

---

