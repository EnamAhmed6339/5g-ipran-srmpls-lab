# 5G IPRAN SR-MPLS Lab Build

Companion repository for the **5G IPRAN SR-MPLS Lab Build** series on
[The Packet Path With Partha](https://www.youtube.com/@ThePacketPathWithPartha).

▶ **[Watch the series playlist](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ)**

Twelve labs that build a 5G transport network from bare routers to a working,
monitored, end-to-end service — every command typed on screen with real output,
in a lab you can rebuild yourself in EVE-NG.

This repository holds everything the videos reference: the device configuration
for every node in every lab, the command packs, the final as-built configs, and
the topology and addressing plan.

---

## The lab

12 nodes in EVE-NG:

| Role | Nodes | Platform |
|---|---|---|
| Cell Site Gateways | CSG-1, CSG-2 | IP Infusion OcNOS SP-Plus 7.0 |
| Aggregation Site Gateways | ASG-1, ASG-2 | IP Infusion OcNOS SP-Plus 7.0 |
| RAN Site Gateways (PE) | RSG-1, RSG-2 | IP Infusion OcNOS SP-Plus 7.0 |
| IP core | CORE-1, CORE-2 | Huawei NE40E, VRP 8.180 |
| Radio sites | gNB-1, gNB-2 | Linux |
| 5G core / user plane | UPF-5GC | Linux + FRRouting |
| Management | NMS | Linux + gnmic, Prometheus, Grafana |

Nine core links carry IS-IS and SR-MPLS. Three CLIs appear across the series —
OcNOS, Huawei VRP and Linux — because the interesting failures in real networks
live at the boundaries between vendors.

**Design numbers**

| | |
|---|---|
| IS-IS | one Level-2-only area, `49.0001`, wide metrics |
| Loopbacks | `10.255.0.1` – `10.255.0.8` |
| Core links | `10.0.<lo><hi>.x/30`, numbered after the two node indices |
| SRGB / SRLB | `16000–23999` / `24000–24999`, label = `16000 + index` |
| Flex-Algo | 128 (link-delay), 129 (IGP metric, excluding BLUE) |
| VRFs | `5G-N3`, `5G-OM`, `5G-SYNC`, `INET-N6` |
| AS numbers | IPRAN 65000, core 65100, UPF 65200 |

Full addressing and the topology figures are in [`topology/`](topology/).

---

## The labs

| # | Lab | Configs |
|---|---|---|
| 0 | [Introduction](labs/lab00/) — scenario, topology, numbering | — |
| 1 | [Interfaces and addressing](labs/lab01/) | [`step01-interfaces`](build-steps/step01-interfaces/) |
| 2 | [IS-IS Level-2 underlay](labs/lab02/) | [`step02-isis`](build-steps/step02-isis/) |
| 3 | [SR-MPLS: SRGB, SRLB, prefix-SIDs](labs/lab03/) | [`step03-srmpls`](build-steps/step03-srmpls/) |
| 4 | [TI-LFA fast reroute](labs/lab04/) | [`step04-tilfa`](build-steps/step04-tilfa/) |
| 5 | [Flex-Algo 128 and 129](labs/lab05/) | [`step05-flexalgo`](build-steps/step05-flexalgo/) |
| 6 | [BGP overlay: VPNv4 and EVPN](labs/lab06/) | [`step06-bgp`](build-steps/step06-bgp/) |
| 7 | [L3VPN across four VRFs](labs/lab07/) | [`step07-l3vpn`](build-steps/step07-l3vpn/) |
| 8 | [EVPN E-LAN and E-Line](labs/lab08/) | [`step08-evpn`](build-steps/step08-evpn/) |
| 9 | [Option-A handoff to the Huawei core](labs/lab09/) | [`step09-coreiface`](build-steps/step09-coreiface/) |
| 10 | [CE routing on the UPF](labs/lab10/) | [`step10-ce`](build-steps/step10-ce/) |
| 11 | [gNMI telemetry and NETCONF](labs/lab11/) | [`step11-telemetry`](build-steps/step11-telemetry/) |
| 12 | [End-to-end validation and report](labs/lab12/) | [`step12-validate`](build-steps/step12-validate/) |

Each lab folder has a `README.md`, the `commands.md` pack shown in the video,
and the video `description.txt` with its chapter list.

---

## How to use this

Each lab builds on the one before it, so work through them in order.

1. Build the topology in EVE-NG and address it per [Lab 1](labs/lab01/).
2. For each lab, read `labs/labNN/commands.md`, then apply the per-node scripts
   from `build-steps/stepNN-*/<NODE>.txt`.
3. Run the verification commands at the end of each script and compare with
   what the video shows.

**Reading the config scripts.** Lines beginning with `!` are comments and are
not typed in the video. Everything else is typed exactly as written.

**OcNOS is transactional.** Nothing takes effect until `commit`, and `commit` is
not the same as `write memory` — the first applies to the running config, the
second is what survives a reload. `abort transaction` discards uncommitted
changes (`abort` on its own is not a command).

`as-built/` holds the final running configuration of all eight routers at the
end of Lab 12, as a reference to diff against. The user passwords in those
configs are redacted to `<SET-YOUR-OWN>` — substitute your own before
pasting them into a device.

---

## Platform notes

This lab runs on the OcNOS **DEMO_VM** image, which is not identical to
hardware. These were measured during the build and are called out in the
videos where they matter:

- **MTU 8950 on every core link is mandatory.** IS-IS pads its hellos to the
  interface MTU; the EVE-NG bridges are 9000, so a larger value kills the
  adjacency with no error message at all.
- **`metric-style wide` is required.** The narrow metric field caps at 63 and
  this design uses metrics up to 500.
- **EVPN is partial.** E-LAN forms its control plane but does not forward
  between attachment circuits, and E-Line (VPWS) never forms an xconnect.
  Lab 8 and Lab 12 show this rather than hiding it.
- **gNMI serves only two YANG models** (`ipi-interface`, `ipi-platform`) while
  NETCONF serves 267. Any OpenConfig path outside interfaces fails.
- **gNMI subscriptions need a generous deadline.** A gRPC deadline shorter than
  the sample interval cancels the stream before samples arrive and looks
  exactly like an unimplemented feature.
- **Several obvious command names do not exist** — there is no
  `show isis neighbor`, no `show bgp vpnv4 unicast summary` and no
  `show evpn mac all`. The scripts use the ones that work.

## Known open item

Lab 12 ends with **8 of 12 service tests passing**. Two failures are the EVPN
limits above. The other two are a single real defect: the iBGP session
CSG-2 ↔ RSG-1 never establishes — it stays in `Connect` with zero connections
while ICMP between the same two loopbacks runs at 100%. Because that session is
down, CSG-2 never learns RSG-1's OM and SYNC routes, so the NMS cannot reach
gNB-2's OAM address and gNB-2 cannot reach the PTP grandmaster.

It is left unresolved and documented rather than edited out. An acceptance test
that only ever shows green has not been run.

---

## Licence and use

Free to use for learning. If you build on it, a link back to the channel is
appreciated.
