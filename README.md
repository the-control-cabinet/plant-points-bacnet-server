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

## Status at a glance

| Item | Status |
|---|---|
| Object map (types, instances, units, COV increments, naming) | 📐 Drafted ([doc 01](docs/01-object-map.md)) |
| Architecture (read-only server in a container) | 📐 Drafted ([doc 02](docs/02-architecture.md)) |
| Test plan (discovery, ReadProperty, COV, stale data) | 📐 Drafted ([doc 03](docs/03-tests.md)) |
| BACnet/IP client experience (YABE) | ✅ From the [BACnet/IP explorer](https://github.com/the-control-cabinet/bacnet-ip-network-explorer) lab |
| Source points in HA (flow/return, pressure, RAMSES-II zones) | ✅ Live |
| Stack chosen, phase 1 server running | ⏳ To do |

## Why expose the plant as a BACnet device

BACnet/IP is how most commercial BMS head ends talk to controllers. Publishing the house's plant points as a proper BACnet device (with object types, units, status flags and change-of-value reporting) means any BMS tool (YABE, a Trend controller, a Niagara station) can read the plant as if it were a third-party controller. It's the integration engineer's job seen from the device side.

## Architecture

```mermaid
flowchart LR
    HA["Home Assistant<br/>(plant + zone entities)"] -->|"websocket / REST,<br/>read-only token"| SRV["BACnet/IP server<br/>(container on the HA host)"]
    SRV -->|"BACnet/IP, UDP 47808<br/>local network only"| CL["Clients: YABE · Trend · Niagara"]
```

- **Read-only in phase 1:** no writable objects, so nothing a BMS client does can command the plant.
- **Local only:** never exposed outside the house network.
- **Device object:** a unique device instance, vendor name "The Control Cabinet", a model name.

## Object map (phase 1-2)

| Point | Source | Object | Instance | Units | COV increment |
|---|---|---|---|---|---|
| Boiler flow temperature | Plant-monitoring NTC | Analog Input | 1 | degrees-Celsius | 0.2 |
| Boiler return temperature | Plant-monitoring NTC | Analog Input | 2 | degrees-Celsius | 0.2 |
| System pressure | Transducer | Analog Input | 3 | bars | 0.02 |
| Boiler current | CT clamp | Analog Input | 4 | amperes | 0.05 |
| Boiler demand | Opto input | Binary Input | 1 | | on change |
| Radiator / UFH / cylinder demands | Opto inputs | Binary Input | 2-5 | | on change |
| Boiler state | Derived state | Multi-state Input | 1 | | on change |
| Zone temperatures ×18 | RAMSES-II | Analog Input | 101-118 | degrees-Celsius | 0.1 |

**Naming:** `Plant.Boiler.FlowTemp`, `Plant.Boiler.Demand`, `Zone.<Zone>.Temp`, generated from the [semantic tag map](https://github.com/the-control-cabinet/haystack-semantic-tagging).

**Stale data:** when the HA entity is unavailable or older than 10 minutes, the object reports `Status_Flags: fault` and `Reliability: no-sensor`, rather than a frozen last value. (A lesson the house learned the hard way: a gateway that kept saying "online" while sending nothing.)

## Tests

| Test | Pass when |
|---|---|
| Who-Is / I-Am | YABE discovers the device |
| ReadProperty | Every object's Present_Value, Units and Status_Flags read correctly |
| COV subscription | Updates arrive when values change by more than the increment |
| Stale source | Status_Flags shows fault within 10 min of the source going unavailable |
| Third-party client | A Trend IQ411 or Niagara station reads a point |

## Phases

1. **Phase 1:** ten plant points, read-only, tested with YABE.
2. **Phase 2:** the 18 zones and COV.
3. **Phase 3:** read by other BACnet clients: Home Assistant's BACnet integration (as a second client after YABE), the Trend IQ411 if its firmware supports BACnet/IP, and Niagara (software access through the Niagara 4 TCP course).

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
- [ ] Phase 3: read by HA's BACnet integration, the Trend IQ411 (if BACnet/IP) and Niagara (via the TCP)

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| BACnet integration | Points schedule mapped to BACnet objects |
| Object modelling | AI/BI/MSI, units, status flags, reliability |
| COV | Change-of-value subscriptions |
| Secure integration | Read-only design, local network only |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
