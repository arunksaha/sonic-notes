# 17. Appendix D — SAI Basics

This appendix provides a full deep‑dive introduction to the **Switch Abstraction Interface (SAI)**, covering:
- SAI fundamentals  
- Object model  
- API function tables  
- Why `sai_api_query()` is required  
- Why each SAI API must be queried separately  
- What `switch_id` is  
- How attribute IDs work  
- Fully worked C examples (VLAN, port, VLAN membership)  
- Relationship between SONiC’s ASIC_DB, syncd, and SAI  

---

# 17.1 What is SAI?

SAI is a **vendor‑neutral, C‑language hardware abstraction API** used by SONiC to program ASIC hardware.  
It defines standardized APIs for:
- L2/L3 forwarding  
- VLANs and bridging  
- Ports and port attributes  
- ACLs  
- Queues, buffers, schedulers  
- Tunnels (VXLAN)  
- Router interfaces, neighbors, routes  
- FDB behavior  
- Statistics counters  
- Notification callbacks  

Vendors implement it in a shared library:

```
/usr/lib/libsai.so
```

The SONiC daemon **syncd** loads this library and becomes the only SONiC process that invokes SAI calls.

orchagent → ASIC_DB → syncd → SAI → ASIC

---

# 17.2 SAI Object Model (High‑Level)

Everything in SAI is an **object**, referenced by a 64‑bit object ID (OID):

```
SWITCH (root)
  ├── PORT
  │      ├── QUEUE
  │      └── HOSTIF
  ├── VLAN
  │      └── VLAN_MEMBER
  ├── BRIDGE
  │      └── BRIDGE_PORT
  ├── ROUTER_INTERFACE
  ├── NEXT_HOP
  ├── ROUTE_ENTRY   (struct, not an OID)
  └── FDB_ENTRY     (struct, not an OID)
```

Objects are created, removed, and configured using dedicated SAI APIs.

---

# 17.3 SAI API Structure

Each API module has its own function pointer table.

Example — **Port API**:

```c
typedef struct _sai_port_api_t {
    sai_status_t (*create_port)(...);
    sai_status_t (*remove_port)(...);
    sai_status_t (*set_port_attribute)(...);
    sai_status_t (*get_port_attribute)(...);
} sai_port_api_t;
```

Other tables:
- `sai_vlan_api_t`
- `sai_bridge_api_t`
- `sai_fdb_api_t`
- `sai_route_api_t`
- `sai_router_interface_api_t`
- `sai_neighbor_api_t`
- `sai_next_hop_api_t`
- `sai_hostif_api_t`
- `sai_queue_api_t`
- `sai_buffer_api_t`
- etc.

---

# 17.4 Why `sai_api_query()` Is Necessary

`sai_api_query(api_id, &pointer)` retrieves the **vendor‑implemented function table** for a specific API module.

Example:

```c
sai_port_api_t *port_api;
sai_api_query(SAI_API_PORT, (void**)&port_api);
```

### Why this is required:

1. **Vendor implementation is loaded at runtime**  
   SONiC does not know which ASIC vendor is present.

2. **Different vendors implement different subsets**  
   VXLAN, MACsec, or ACL features may not be supported everywhere.

3. **Function pointers vary per vendor**  
   The application must discover them dynamically.

4. **Clean modularity**  
   Each API is independent and versioned separately.

Without `sai_api_query()`, all function pointer tables would be NULL.

---

# 17.5 Must We Call `sai_api_query()` for Every API?

### ✔️ YES.

Each API must be queried separately:

```c
sai_api_query(SAI_API_VLAN, (void**)&sai_vlan_api);
sai_api_query(SAI_API_BRIDGE, (void**)&sai_bridge_api);
sai_api_query(SAI_API_FDB, (void**)&sai_fdb_api);
sai_api_query(SAI_API_ROUTE, (void**)&sai_route_api);
sai_api_query(SAI_API_ROUTER_INTERFACE, (void**)&sai_rif_api);
sai_api_query(SAI_API_NEIGHBOR, (void**)&sai_neighbor_api);
sai_api_query(SAI_API_NEXT_HOP, (void**)&sai_nh_api);
...
```

This is by design and ensures:
- Optional APIs are handled cleanly  
- Vendors can partially implement SAI  
- syncd can detect unavailable features  

---

# 17.6 What Is `switch_id`?

`sai_object_id_t switch_id` is the **root object** representing the switch ASIC instance.

Created during initialization:

```c
sai_object_id_t switch_id;
sai_switch_api->create_switch(&switch_id, attr_count, attr_list);
```

All objects must be created “under” a switch:

```c
port_api->create_port(&port_oid, switch_id, attr_cnt, attrs);
vlan_api->create_vlan(&vlan_oid, switch_id, attr_cnt, attrs);
bridge_api->create_bridge_port(&bp_oid, switch_id, attr_cnt, attrs);
```

Reason:
- Multi‑ASIC systems  
- Chassis architectures  
- Virtual switch instances  
- Namespacing  

---

# 17.7 SAI Attribute IDs

Each SAI object type has a **predefined enum** listing valid attribute IDs.

Example — VLAN:

```c
typedef enum _sai_vlan_attr_t {
    SAI_VLAN_ATTR_START,
    SAI_VLAN_ATTR_VLAN_ID,
    SAI_VLAN_ATTR_MEMBER_LIST,
    SAI_VLAN_ATTR_MAX_LEARNED_ADDRESSES,
    SAI_VLAN_ATTR_STP_INSTANCE,
    SAI_VLAN_ATTR_END,
} sai_vlan_attr_t;
```

Example — Port:

```
SAI_PORT_ATTR_SPEED
SAI_PORT_ATTR_ADMIN_STATE
SAI_PORT_ATTR_MTU
SAI_PORT_ATTR_AUTO_NEG_MODE
SAI_PORT_ATTR_FEC_MODE
```

These values are **not arbitrary integers**.  
Passing an invalid attribute returns `SAI_STATUS_INVALID_ATTRIBUTE_0`.

---

# 17.8 Example — Creating VLAN 10

SONiC CLI:
```
config vlan add 10
```

Equivalent SAI:

```c
sai_attribute_t attr;
attr.id = SAI_VLAN_ATTR_VLAN_ID;
attr.value.u16 = 10;

sai_object_id_t vlan_oid;

sai_vlan_api->create_vlan(
    &vlan_oid,
    switch_id,
    1,
    &attr);
```

---

# 17.9 Example — Creating a Port

```c
sai_attribute_t attrs[2];

attrs[0].id = SAI_PORT_ATTR_SPEED;
attrs[0].value.u32 = 100000;   // 100G

attrs[1].id = SAI_PORT_ATTR_ADMIN_STATE;
attrs[1].value.booldata = true;

sai_object_id_t port_oid;

sai_port_api->create_port(
    &port_oid,
    switch_id,
    2,
    attrs);
```

---

# 17.10 Example — Adding Port to VLAN (Bridge Port + VLAN Member)

VLAN membership requires 2 objects:
- **BRIDGE_PORT**
- **VLAN_MEMBER**

### Step 1 — Create Bridge Port

```c
sai_attribute_t bp_attrs[2];

bp_attrs[0].id = SAI_BRIDGE_PORT_ATTR_TYPE;
bp_attrs[0].value.s32 = SAI_BRIDGE_PORT_TYPE_PORT;

bp_attrs[1].id = SAI_BRIDGE_PORT_ATTR_PORT_ID;
bp_attrs[1].value.oid = port_oid;

sai_object_id_t bridge_port_oid;

sai_bridge_api->create_bridge_port(
    &bridge_port_oid,
    switch_id,
    2,
    bp_attrs);
```

### Step 2 — Create VLAN Member

```c
sai_attribute_t vm_attrs[3];

vm_attrs[0].id = SAI_VLAN_MEMBER_ATTR_VLAN_ID;
vm_attrs[0].value.oid = vlan_oid;

vm_attrs[1].id = SAI_VLAN_MEMBER_ATTR_BRIDGE_PORT_ID;
vm_attrs[1].value.oid = bridge_port_oid;

vm_attrs[2].id = SAI_VLAN_MEMBER_ATTR_VLAN_TAGGING_MODE;
vm_attrs[2].value.s32 = SAI_VLAN_TAGGING_MODE_UNTAGGED;

sai_object_id_t vlan_member_oid;

sai_vlan_api->create_vlan_member(
    &vlan_member_oid,
    switch_id,
    3,
    vm_attrs);
```

---

# 17.11 SAI Programming Pipeline (ASCII Overview)

```
  orchagent          writes desired state to ASIC_DB
      │
      ▼
  ASIC_DB            consumed by syncd
      │
      ▼
  syncd              calls vendor SAI implementation
      │
      ▼
 vendor libsai.so    configures ASIC hardware
      │
      ▼
   ASIC HW
```

---

# 17.12 Summary

This appendix covered:
- SAI object model  
- Why SAI must be queried per API module  
- Why `switch_id` exists  
- How SAI attributes work  
- Full C usage examples  
- The syncd ↔ SAI interaction model  

Understanding SAI is essential for debugging orchagent, syncd, ASIC_DB, and hardware programming paths in SONiC.

