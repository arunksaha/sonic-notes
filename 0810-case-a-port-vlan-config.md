# 8. Use Case A — Port VLAN Configuration

This section traces a complete VLAN configuration workflow from the user
command down to the ASIC. It demonstrates how SONiC translates user intent
into Linux constructs, Redis state, SAI objects, and finally ASIC programming.


## 8.1 User CLI Input

Example commands:

```
config vlan add 10
config vlan member add 10 Ethernet0
```

These correspond to:

- Create VLAN 10
- Add Ethernet0 as an untagged member

---

## 8.2 CONFIG_DB Updates (User Intent)

### 1. VLAN table entry
```
VLAN|Vlan10
{
    "vlanid": "10",
    "admin_status": "up"
}
```

### 2. VLAN_MEMBER table entry
```
VLAN_MEMBER|Vlan10|Ethernet0
{
    "tagging_mode": "untagged"
}
```

**Written by:** mgmt‑framework / config‑engine  
**Read by:** vlanmgrd

---

## 8.3 vlanmgrd applies configuration to Linux

### 1. Create Linux bridge for VLAN 10

```
ip link add name Vlan10 type bridge vlan_filtering 1
ip link set Vlan10 up
```

Meaning:

- `type bridge` → creates a Linux bridge device  
- `vlan_filtering 1` → VLAN‑aware bridge  
- `Vlan10` operates as the logical L3 interface associated with VLAN 10

### 2. Add port to VLAN

```
bridge vlan add dev Ethernet0 vid 10 pvid untagged
```

Meaning:

- `vid 10` → VLAN ID  
- `pvid` → default VLAN applied to untagged ingress frames
- `untagged` → egress frames leave without 802.1Q tag

### Linux creates/updates:

- Bridge membership  
- VLAN filtering rules  
- Default ingress/egress tagging  


## 8.4 Linux Emits Netlink Events

Linux notifies:

- Link membership changes  
- VLAN membership  
- Bridge forwarding database (FDB) changes  

Events include:

- `RTM_NEWLINK`
- `RTM_SETLINK`
- `RTM_NEWNEIGH` (for future MAC learning)

These events are consumed by syncd‑side daemons.


## 8.5 syncd‑side helper daemons update Redis

### portsyncd  
Writes operational port state into:

```
STATE_DB.PORT_TABLE|Ethernet0
```

### fdbsyncd  
Later, when MACs are learned on Vlan10:

```
APPL_DB.FDB_TABLE:Vlan10:aa:bb:cc:dd:ee:ff
```

### intfsyncd  
Writes the L3 interface state:

```
STATE_DB.INTERFACE_TABLE|Vlan10
```

---

## 8.6 orchagent Builds ASIC Objects

orchagent reads:

- CONFIG_DB VLAN entries  
- CONFIG_DB VLAN_MEMBER entries  
- STATE_DB port operational state  

It constructs SAI objects:

### 1. Create VLAN object
```
ASIC_STATE:SAI_OBJECT_TYPE_VLAN:oid:0x26000000000a
{
    "SAI_VLAN_ATTR_VLAN_ID": "10"
}
```

**About the OID:**

- OID = “Object Identifier” from the SAI standard  
- Vendor SDK allocates global unique object IDs  
- `0x26000000000a` is an example; actual allocation varies

### 2. Create VLAN member object
Example:

```
ASIC_STATE:SAI_OBJECT_TYPE_VLAN_MEMBER:oid:0x2a0000000012
{
    "SAI_VLAN_MEMBER_ATTR_VLAN_ID": "oid:0x26000000000a",
    "SAI_VLAN_MEMBER_ATTR_BRIDGE_PORT_ID": "oid:0x3a0000000001",
    "SAI_VLAN_MEMBER_ATTR_VLAN_TAGGING_MODE": "UNTAGGED"
}
```

orchagent writes these to **ASIC_DB**.


## 8.7 syncd programs the ASIC

The syncd daemon in syncd container:

- Reads ASIC_DB entries  
- Converts them to real SAI API calls  
- Creates VLAN 10 in hardware  
- Adds Ethernet0 as an untagged member  

From this point, the port participates in VLAN 10 for switching/routing.


## 8.8 Summary Flow

```
CLI
  → CONFIG_DB (VLAN, VLAN_MEMBER)
    → vlanmgrd writes to Linux
      → Netlink events
        → portsyncd / intfsyncd / fdbsyncd update STATE_DB/APPL_DB
          → orchagent generates SAI objects into ASIC_DB
            → syncd applies to ASIC hardware
```

This completes the end‑to‑end flow for VLAN configuration.
