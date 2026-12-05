# Architecture Directives: agi

## Purpose & Domain Overview
Automation Groups International (`automationgroups.org`) is a non-profit open-source cooperative supporting decentralized local and domain cells, ERP development and adoption (Moqui and Apache OFBiz) for small businesses and developing economies, sliding-scale altruistic licensing (free below revenue thresholds), independent multi-model AI code attestation, and public community collaboration via `mr-pass` (Forum, Smithy, Shop, Blog).

## Platform & Data Model Conventions
- **Mantle UDM Reuse:** Reuse existing Mantle Universal Data Model (`mantle.*`) entities (`Party`, `PartyRole`, `PartyRelationship`, `Agreement`, `WorkEffort`), enumerations, statuses, and services wherever applicable before introducing component-specific entities.
- **mr-pass Integration Boundaries:** Integrate cleanly with `mr-pass` Forum, Smithy, Shop, and Blog boundaries without duplicating community portal entities in `agi`.
- **MR-Moqui XML & QuickJS:** Define entities, services, and screens in standard `mr-moqui` XML and implement script services in pure QuickJS (`.js`), never Groovy or Java.
