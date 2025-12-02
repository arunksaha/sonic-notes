# 10. Use Case C — MAC Learning (Bottom → Up)

## 10.1 Hardware MAC Learning (ASIC Layer)

ASICs implement hardware-based MAC learning for performance. When a frame arrives, the ASIC extracts the SMAC, checks if it exists in the FDB, and either (1) creates a new entry, or (2) refreshes its aging timer. Hardware learning supports millions of frames per second.

## 10.2 SAI FDB Events

ASICs emit SAI events such as LEARNED, AGED, and MOVED. `syncd` receives these via vendor callbacks and queues them for `fdbsyncd`.

## 10.3 Event Throttling & High-Rate Learning

Only the first arrival of a MAC triggers a hardware learn event. Subsequent packets refresh state silently. In unique-MAC storms, syncd and fdbsyncd rate-limit events. Redis does not mirror the full FDB.

## 10.4 Redis Does Not Mirror Full ASIC FDB

Redis stores only control-plane-relevant MACs. ASIC FDB sizes range from 32K to 256K+. Redis storage is intentionally sparse.

## 10.5 fdbsyncd Behavior

`fdbsyncd` (in `swss` container) receives events from `syncd` and publishes entries into APPL_DB.FDB_TABLE, such as:
```
FDB_TABLE:Vlan20:00:11:22:33:44:55
{
  "port": "Ethernet32",
  "type": "dynamic"
}
```

## 10.6 orchagent Behavior

orchagent processes APPL_DB entries, validates port/VLAN state, and writes SAI operations into ASIC_DB.

## 10.7 MAC Aging

Aging occurs in hardware. Expired entries generate AGED events, which fdbsyncd removes from APPL_DB and orchagent reconciles against ASIC_DB.

## 10.8 MAC Move

When learned on a new port, ASIC emits MOVED. fdbsyncd updates APPL_DB with the new port and orchagent reprograms ASIC state.

## 10.9 Linux FDB Interactions

Linux bridge mirrors some MACs:
```
bridge fdb show
```
It is not a complete mirror of ASIC FDB; updates occur via fdbsyncd and kernel bridge learning.

## 10.10 Warm Reboot FDB Reconciliation

During warm reboot:
- ASIC FDB survives.
- Redis reloads prior state.
- fdbsyncd reconciles differences between hardware and APPL_DB.

## 10.11 Scalability Constraints

Redis does not track all MACs. syncd/fdbsyncd throttle event bursts. ASIC limits determine max MAC table size.

## 10.12 Bottom→Up ASCII Flow

```
Frame →
 ASIC learns →
  SAI event →
   syncd →
    fdbsyncd →
     APPL_DB →
      orchagent →
       ASIC_DB →
        syncd programs ASIC
```

## 10.13 Edge Cases

- Frequent MAC moves.
- VLAN deletion with active MACs.
- Trunk mode ports receiving untagged frames.

## 10.14 Final Summary

MAC learning is primarily hardware-driven. SONiC reflects essential events through syncd and Redis, while orchagent ensures ASIC programming stays aligned with desired and operational state.
