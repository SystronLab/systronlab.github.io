---
layout: projects
title: "Building 5G RedCap Support in Collaboration with OCUDU"
date: 2026-09-23 19:30:15 +0000
authors:
  - Mohit Bidikar
  - Poonam Yadav
image: "/img/projects/redcap.jpg"
image_rotate: right
desc: Building end-to-end 5G RedCap support in OCUDU through open-source code contributions, in close collaboration with the OCUDU team.
tags: [5G, RedCap, OCUDU]
---

## Project Overview

We are building 5G RedCap support in OCUDU through open-source code contributions, working closely with the OCUDU team on implementation, review and real-device validation.

With five contributions now merged into OCUDU, we have established initial end-to-end RedCap support, covering device identification, radio configuration, capability-aware bearer management and signalling to the 5G core network.

Follow the collaboration and technical discussion in [OCUDU work item #812: RedCap Support](https://gitlab.com/ocudu/ocudu/-/work_items/812).

## Implemented So Far

Five contributions have been merged into OCUDU:

- **RedCap message decoding:** recognising RedCap initial-access messages at the MAC layer, with validation and regression tests.
- **Device identity propagation:** carrying the RedCap indication through the distributed unit (DU) and central unit (CU).
- **Broadcast and radio configuration:** an opt-in Release-17 RedCap profile with access controls and initial bandwidth parts up to 20 MHz.
- **Capability-aware bearer management and access:** enabling controlled RedCap device access, applying appropriate PDCP/RLC sequence-number settings and bearer-count limits based on device capabilities, and preserving these capabilities during mobility procedures.
- **5G core network identification:** introducing the NGAP RedCap indication, enabling compatible 5G core networks to distinguish RedCap devices from conventional NR devices.

The implementation has been validated on our private 5G testbed using a Sierra Wireless EM8695 RedCap module, a Google Pixel 8 Pro, an Ettus USRP X310 and an adapted Open5GS core network.

We have successfully demonstrated device registration, PDU session establishment, bidirectional data communication and correct identification of RedCap and conventional NR devices at the 5G core network.

## Next Steps

Following discussions with the OCUDU maintainers, we plan to:

- Extend **F1AP Served Cell Information** with RedCap broadcast information.
- Further enhance **Release-17 RedCap capability handling**.
- Support **RedCap devices in wider-bandwidth cells** through appropriate bandwidth-part configuration.
