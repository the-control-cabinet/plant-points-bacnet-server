# Plant Points as a BACnet/IP Device: Exposing Home Assistant Data to BMS Clients (Design Stage)

**Turning the heating plant's points list into a BACnet/IP object map: a small BACnet server publishes Home Assistant entities (temperatures, pressures, demands, boiler state) as BACnet Analog/Binary Input and Value objects with engineering units, status flags and COV, so any BMS client (YABE, a Trend controller, a Niagara supervisor) can read them. This is the integration job BMS engineers do every day: map a points schedule to a protocol.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-BACnet%20integration-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **Source:** HA entities from the plant-monitoring and RAMSES-II systems (read-only).
> - **Server:** a BACnet/IP device (a Python BACnet stack such as bacpypes3/BAC0, in a container on the HA host ⟨choose⟩), with one object per point.
> - **Object map:** AI/BI/AV/BV, instance numbering, object names from the points list, units, `out_of_service` and fault flags when data is stale; COV for change-driven updates.
> - **Clients:** YABE first (as in the BACnet lab), then the Trend IQ411 or a Niagara demo.

**Portfolio position:** Field/automation level · protocol integration. Builds on: [BACnet/IP lab](https://github.com/the-control-cabinet/bacnet-ip-network-explorer) · [plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) · [semantic tagging](https://github.com/the-control-cabinet/haystack-semantic-tagging)

---

## Documents

| Doc | Contents |
|---|---|
| [01 Object map](docs/01-object-map.md) | Points list → BACnet objects |
| [02 Architecture](docs/02-architecture.md) | Server design, read-only principle, security |
| [03 Tests](docs/03-tests.md) | Discovery, ReadProperty, COV, stale handling |

## Roadmap
- [ ] Choose the BACnet stack and hosting (container on the HA host)
- [ ] Phase 1: 10 plant points, read-only, YABE tests
- [ ] Phase 2: zones and COV
- [ ] Phase 3: read by the Trend IQ411 / Niagara demo

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| BACnet integration | Points schedule mapped to BACnet objects |
| Object modelling | AI/BI/MSI, units, status flags, reliability |
| COV | Change-of-value subscriptions |
| Secure integration | Read-only design, local network only |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
