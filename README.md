[![CCNA Lab 04 — Switching Concepts](assets/banner.svg)](assets/banner.svg)

![topic](https://img.shields.io/badge/TOPIC-MAC%20TABLE%20%2B%20DOMAINS-00e5ff?style=for-the-badge&labelColor=010b0e)
![broadcast](https://img.shields.io/badge/BROADCAST%20DOMAINS-1-00ffb0?style=for-the-badge&labelColor=010b0e)
![collision](https://img.shields.io/badge/COLLISION%20DOMAINS-5-ffb703?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/PLATFORM-Cisco%20Packet%20Tracer-0078d4?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/AUTHOR-A--straya-00ffb0?style=for-the-badge&labelColor=010b0e)

### Lab 04 — Switching Concepts: MAC Address Table & Domains

*Before touching VLANs, routing, or anything fancier, this lab is about watching a switch actually do its one core job: learn where devices are, and decide where a frame should go. It also answers the question every CCNA student asks at some point — "wait, what's actually the difference between a collision domain and a broadcast domain?"*

---

## `0x00` — Scenario

**Meridian Logistics** has a small, flat network — one switch, no VLANs, nothing complicated. As the person setting it up, you want to actually understand (not just memorize) two things Cisco loves to test:

1. How a switch builds and uses its **MAC address table** to forward frames intelligently instead of flooding everything
2. The real difference between a **collision domain** and a **broadcast domain** — and why a switch changes one of them but not the other

To make the second point unmistakable, one old **hub** is deliberately included in the topology, hanging off one switch port — because a hub is the one device that still shares a single collision domain across multiple PCs, which makes the contrast with switch ports visible instead of theoretical.

---

## `0x01` — Objectives

- [ ] Clear and observe the switch's MAC address table as it dynamically learns device locations
- [ ] Trace how a broadcast (e.g. ARP request) floods out every port except the source
- [ ] Confirm that each switch port is its own separate collision domain
- [ ] Confirm that the entire topology — switch ports and the hub segment together — is still just **one** broadcast domain
- [ ] Explain why adding the hub changes collision domain count but not broadcast domain count

---

## `0x02` — Devices

| Device | Quantity |
|---|---|
| Cisco 2960 Switch | 1 (SW1) |
| Generic Hub | 1 |
| PCs | 5 (PC1–PC5) |

---

## `0x03` — Topology

[![Meridian Logistics switching topology](assets/topology.svg)](assets/topology.svg)

🟢 switch port = its own collision domain &nbsp;·&nbsp; 🟠 hub segment = one shared collision domain &nbsp;·&nbsp; dashed outline = the single broadcast domain covering everything

---

## `0x04` — Key Concepts

| Concept | Definition | In this topology |
|---|---|---|
| **Collision domain** | A set of devices where two simultaneous transmissions can collide | PC1, PC2, and PC3 each get their **own** collision domain (one per switch port). PC4 and PC5 **share one** collision domain because they're both on the hub. |
| **Broadcast domain** | A set of devices that all receive a broadcast frame | **Everything** — all 5 PCs are in the same single broadcast domain, because neither a switch nor a hub stops a broadcast. Only a router (or VLANs) can break up a broadcast domain. |
| **MAC address table** | A switch's map of which MAC address lives behind which port | Built dynamically — empty at boot, filled in as real traffic is seen, aged out if unused |

**The one-line summary CCNA wants you to internalize:** *a switch breaks up collision domains (one per port), but a hub and a switch both still forward broadcasts everywhere — only a router (or VLAN boundary) breaks up a broadcast domain.*

---

## `0x05` — Lab Steps

### Step 1 — Clear the MAC address table and watch it rebuild
```
SW1# clear mac address-table dynamic
SW1# show mac address-table
```
The table should now be empty (or nearly empty). This proves the table isn't static configuration — it's learned.

### Step 2 — Generate traffic and watch learning happen
```
PC1> ping PC2
```
Immediately after, back on SW1:
```
SW1# show mac address-table dynamic
```
You should now see entries mapping PC1 and PC2's MAC addresses to their actual switch ports (`Fa0/1`, `Fa0/2`) — the switch learned this purely from seeing their frames.

### Step 3 — Trace a broadcast
Open Packet Tracer's **Simulation mode**, send a ping from PC1 to a PC it hasn't talked to yet (forces an ARP broadcast first). Watch the ARP request leave PC1 and get flooded out **every port on SW1**, including toward the hub — not just toward the intended destination. This is the broadcast domain in action.

### Step 4 — Compare collision domains: switch port vs. hub segment
```
SW1# show mac address-table dynamic
```
Notice PC4 and PC5 (both behind the hub) show up as reachable through the **same** switch port — because from SW1's perspective, the entire hub segment looks like one single device location, even though two real PCs sit behind it. That single shared port is exactly why PC4 and PC5 are in one collision domain together, while PC1, PC2, and PC3 each got their own.

### Step 5 — Count the domains out loud
- **Collision domains:** PC1's port + PC2's port + PC3's port + the shared hub segment (PC4+PC5 together) = **4 collision domains on the PC side**, or 5 if you count the hub-facing switch port itself as its own too, depending on how strictly you define the boundary — this is a good discussion point to document in your own words.
- **Broadcast domains:** **1** — the whole thing, no exceptions, because nothing in this topology is a router or a VLAN boundary.

---

## `0x06` — Verification Commands

```
show mac address-table
show mac address-table dynamic
clear mac address-table dynamic
show interfaces status
ping
```

- [ ] MAC table is empty immediately after clearing
- [ ] MAC table populates with correct port-to-MAC mappings after traffic
- [ ] A broadcast is visibly flooded to all ports in Simulation mode
- [ ] PC4 and PC5 (hub) map to the same switch port in the MAC table, while PC1–PC3 each map to their own distinct port

---

## `0x07` — Key Concepts Practiced

| Concept | Where it's used |
|---|---|
| Dynamic MAC learning | Clearing and rebuilding the table from real traffic |
| Frame flooding vs. forwarding | Comparing an unknown-destination/broadcast flood to a known-MAC direct forward |
| Collision domains | Counting them across switch ports vs. the shared hub segment |
| Broadcast domains | Confirming the whole flat topology is still just one |
| Switch vs. hub behavior | The core device-level reason those two domain types behave differently |

---

## `0x08` — Repository Structure

```
CCNA-Lab-04-Switching-Concepts/
├── README.md
├── CCNA-Lab-04-Switching-Concepts.pkt
└── assets/
    ├── banner.svg
    └── topology.svg
```

---

🔀 Cisco Packet Tracer lab · Layer 2 switching fundamentals · for learning purposes only
Maintained by **A-straya**
