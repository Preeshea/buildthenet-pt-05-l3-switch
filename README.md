# Routing-Capable Switch Network

_Level: intermediate — Enterprise Campus & LAN — SVIs · Layer 3 Switching · Inter-VLAN Routing_

**Status: In progress.** A work-in-progress snapshot; the project is not complete.

Snapshot taken 2026-12-10. Built in a simulation — no physical or production equipment was involved.

## Scenario

Pemberton has doubled in size and the router-on-a-stick link is saturated every afternoon. Move inter-VLAN routing into a Layer 3 switch: switched virtual interfaces for each department, routed in hardware.

### Why it matters

A router-on-a-stick trunk is a bottleneck and a single point of failure. Knowing when to move routing into the switch is a design decision, not a command.

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | Enable routing on the multilayer switch. | Passed | Sandbox check |
| 2 | Create an SVI for each VLAN with the gateway address. | Passed | Sandbox check |
| 3 | Keep the access ports and VLANs from the departmental design. | Passed | Sandbox check |
| 4 | Add a default route or uplink toward the rest of the network. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Switch-1 | Vlan10 | 192.168.100.1/24 | 255.255.255.0 | routed |  |
| Switch-1 | Vlan20 | 192.168.200.1/24 | 255.255.255.0 | routed |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Switch-1](configs/Switch-1.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/projects/proj-pt-05-l3-switch)
