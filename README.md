# SONiC Notes

SONiC (Software for Open Networking in the Cloud) is an open-source
container-based network operating system (NOS). It is designed for efficient
cloud networking use cases, emphasizing simplicity and management at scale.

This repository contains a structured, reader‑friendly collection of notes exploring SONiC architecture, Redis interactions, Linux integration, SAI, and five important flows.

## Table of Contents

### Introduction
- [Introduction](./0100-introduction.md)
- [Assumptions](./0200-assumptions.md)

### Architecture
- [Architecture Coverview](./0300-architecture-overview.md)
- [Redis in SONiC](./0400-redis-in-sonic.md)
- [SONiC containers and processes](./0500-sonic-processes.md)
- [Linux interactions](./0600-linux-interactions.md)
- [SONiC data flow](./0700-sonic-data-flow.md)

### Major flows
- [Port VLAN configuration](./0810-case-a-port-vlan-config.md)
- [BGP route addition](./0820-case-b-bgp-route-addition.md)
- [MAC learning](./0830-case-c-mac-learning.md)
- [Counters](./0840-case-d-counters.md)
- [Port state change](./0850-case-e-port-state-change.md)
- [Troubleshooting](./0870-troubleshooting.md)

### Appendices
- [Linux netlink primer](./0910-appendix-a-linux-netlink-primer.md)
- [Redis primer](./0920-appendix-b-redis-primer.md)
- [libswsscommon API usage in C++](./0930-appendix-c-libswsscommon-api-usage-in-cpp.md)
- [SAI primer](./0940-appendix-d-sai-primer.md)

---

## Contributing

Contributions are very welcome.

If you would like to contribute:

1. Open an issue describing your improvement idea, correction, or enhancement.  
2. Submit a pull request with clear explanations and clean commits.  
3. Keep the writing style consistent: concise, technical, and example‑driven.  
4. Add diagrams or code snippets when they help clarify concepts.  

---

## Meta Notes

These documents started as **personal study notes** created while learning and exploring SONiC internals.  They are shared publicly so that anyone else who finds them useful can benefit.

If a section looks unfinished or sparse, it is likely because the content is still evolving.  
**This entire repository is a living document and a work in progress.**

---

Thanks for exploring — hope this helps deepen your understanding of SONiC!

