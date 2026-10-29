# 02 Architecture

[← Back to README](../README.md)

```mermaid
flowchart LR
    HA["Home Assistant<br/>(entities)"] -->|"websocket / REST, read-only token"| SRV["BACnet/IP server<br/>(container on HA host)"]
    SRV -->|"BACnet/IP UDP 47808"| CL["Clients: YABE · Trend · Niagara"]
```
- **Read-only:** no writable objects in phase 1, so nothing a BMS client does can command the plant.
- **Network:** BACnet/IP on the local network only; never exposed outside.
- **Device object:** a unique device instance, a vendor name of "The Control Cabinet", and a model.
