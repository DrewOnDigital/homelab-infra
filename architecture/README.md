# Architecture

How the lab is put together, and why. Last reviewed December 25, 2026.

For addresses and routes, see [`networking/`](../networking/README.md). For machine
specs, see [`environments/`](../environments/README.md).

---

## Layers

```mermaid
graph TD
    EDGE["Edge<br/>Osiris: household router"] --> FW["Security boundary<br/>Jesus: OPNsense firewall"]
    FW --> CORE["Core<br/>Zeus: Layer 3 switch"]
    CORE --> COMPUTE["Compute<br/>Genesis: Proxmox VE"]
    COMPUTE --> WORK["Workloads<br/>Windows Server, Ubuntu, Kali"]
```

## Design decisions

### Why put the lab behind its own firewall?

The household uses the edge router directly. If the lab breaks, nobody else loses
internet. The cost is double NAT for the lab, which is fine because nothing in it is
published to the internet.

### Why does the switch route between VLANs instead of the firewall?

Server-to-desktop traffic stays on the switch and never crosses the firewall's single
LAN link. The cost is that the firewall can't filter that traffic, so access lists on the
switch are a planned security step.

### Why bare-metal Proxmox?

The first version of this lab nested Proxmox inside VMware on a shared Windows desktop.
It was retired in mid-2026 in favor of one dedicated machine, which removed a layer of
overhead and a dependency on a daily-use PC.

### Why separate address ranges for infrastructure and workloads?

`172.16.x` is infrastructure and `10.x` is workloads, so a log line shows which kind of
machine is talking. See the
[migration record](../changes/2026-12-21_management-plane-migration.md).

## Known limitations

| Limitation | Impact | Direction |
|---|---|---|
| One firewall, one switch, one hypervisor | Each is a single point of failure | Redundant pairs, long term |
| USB adapter on the WAN path | It was the WAN link in both December 2026 outages | Router-on-a-stick, or new hardware |
| No access lists between VLANs | East-west traffic is unfiltered | Access lists on the switch |
| No central logging or monitoring | Troubleshooting is device by device | SNMP graphs first, then flow data |
