# 9. Use Case B — BGP Route Addition (Full Flow)

This section describes how a BGP-learned route travels through SONiC—from the
moment it is received from a BGP peer, to its installation in hardware via
SAI/ASIC programming.

---

## 9.1 FRR Learns a BGP Route

Example route learned from a peer:

```
10.1.1.0/24 via 10.0.0.57
```

`bgpd` receives the update and installs it into the FRR RIB (Routing
Information Base).

---

## 9.2 zebra Selects Best Path and Exports It

`zebra` performs:

- best-path selection
- ECMP merging
- redistribution rules

Once the route is selected, zebra exports it via the **FPM (Forwarding Plane
Manager)** Unix socket.

The exported message contains:

- prefix
- nexthop(s)
- outgoing interface(s)
- route type (BGP, static, etc.)

---

## 9.3 fpmsyncd Reads the FPM Stream

`fpmsyncd` is the only SONiC daemon that consumes FPM messages.

Responsibilities:

- Parse zebra route announcements
- Generate APPL_DB entries for final next-hop information

It writes entries to:

```
APPL_DB.ROUTE_TABLE
```

Example:

```
ROUTE_TABLE:10.1.1.0/24
{
    "nexthop": "10.0.0.57",
    "ifname": "Ethernet16"
}
```

---

## 9.4 orchagent Consumes APPL_DB and Programs ASIC State

orchagent reads:

- APPL_DB.ROUTE_TABLE (route intent)
- NEIGH_TABLE (next-hop MAC resolution)
- PORT_TABLE (port operational status)

### Step 1 — Ensure Next-Hop is Resolved

If NEIGH_TABLE contains:

```
NEIGH_TABLE:Ethernet16:10.0.0.57
{
    "neigh": "00:11:22:33:44:55"
}
```

then orchagent knows:

- MAC address
- output port
- VLAN (from port membership)

### Step 2 — Create Next-Hop SAI Object

Example in ASIC_DB:

```
ASIC_STATE:SAI_OBJECT_TYPE_NEXT_HOP:oid:0x500000000010
{
    "SAI_NEXT_HOP_ATTR_TYPE": "IP",
    "SAI_NEXT_HOP_ATTR_IP": "10.0.0.57",
    "SAI_NEXT_HOP_ATTR_ROUTER_INTERFACE_ID": "oid:0x600000000001"
}
```

### Step 3 — Create Route Entry in ASIC

```
ASIC_STATE:SAI_OBJECT_TYPE_ROUTE_ENTRY:{"dest":"10.1.1.0/24", ...}
{
    "SAI_ROUTE_ENTRY_ATTR_NEXT_HOP_ID": "oid:0x500000000010"
}
```

---

## 9.5 syncd Applies SAI Operations

syncd:

- reads ASIC_DB route and next-hop objects
- issues vendor-specific SAI calls:
  - `create_route_entry`
  - `create_next_hop`

Once programmed, hardware is capable of forwarding traffic for the prefix
10.1.1.0/24.

---

## 9.6 Summary Flow

```
bgpd
  → zebra (best-path)
    → FPM stream
      → fpmsyncd writes APPL_DB.ROUTE_TABLE
        → orchagent programs ASIC_DB (next-hop, route)
          → syncd executes SAI calls
            → ASIC installs route
```

---

This end‑to‑end path ensures that BGP routes propagate quickly and consistently
from control plane to the ASIC.
