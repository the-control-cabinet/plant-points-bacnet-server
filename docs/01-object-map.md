# 01 Object map

[← Back to README](../README.md)

| Point | HA source | Object | Instance | Units | COV increment |
|---|---|---|---|---|---|
| Boiler flow temperature | plant monitoring NTC | Analog Input | 1 | degrees-Celsius | 0.2 |
| Boiler return temperature | plant monitoring NTC | Analog Input | 2 | degrees-Celsius | 0.2 |
| System pressure | transducer | Analog Input | 3 | bars | 0.02 |
| Boiler current | CT clamp | Analog Input | 4 | amperes | 0.05 |
| Boiler demand | opto input | Binary Input | 1 | n/a | on change |
| Radiator / UFH / cylinder demands | opto inputs | Binary Input | 2-5 | n/a | on change |
| Boiler state | text state | Multi-state Input | 1 | n/a | on change |
| Zone temperatures (×18) | RAMSES-II | Analog Input | 101-118 | degrees-Celsius | 0.1 |

**Naming convention:** `Plant.Boiler.FlowTemp`, `Plant.Boiler.Demand`, `Zone.<Zone>.Temp` (generic in this repo).
**Stale data:** when the HA entity is unavailable or older than 10 min, set `Status_Flags: fault` and `Reliability: no-sensor`.
