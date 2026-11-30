# Lab 8 Command Pack - EVPN services

Series: 5G IPRAN SR-MPLS Lab Build, day 8 of 12. Step files: D:\5G_IPRAN_SR_MPLS_Lab\build-steps\step08-evpn\ (one file per node).

## Prerequisite

Lab Day 7 complete: the IS-IS SR-MPLS underlay is up, iBGP AS 65000 runs between CSG-1, CSG-2, RSG-1 and RSG-2 (loopbacks 10.255.0.1, .2, .5, .6) with address-family vpnv4 unicast and address-family l2vpn evpn activated, and the L3VPNs from Day 7 are in place. The l2vpn evpn family carries no prefixes before this lab. On the console it helps to run these once per node:

```
terminal length 0
terminal width 511
```

## Final state

- CSG-1 and CSG-2: evpn mpls enabled, MAC-VRFs MV-ELAN-100 and MV-ELINE-200, EVI 100 (DC-5GC) and the E-Line EVI (XN-ELINE), access circuits eth8.100 and eth11.200.
- RSG-1: evpn mpls enabled, MV-ELAN-100, EVI 100 (DC-5GC), access circuit eth8.100. No E-Line.
- ASG-1, ASG-2 and RSG-2: nothing configured, `show evpn mpls` answers `% Evpn mpls is not Enabled !`.
- The E-LAN has two Resolved network tunnels on each of its three members.

## Services and per-node values

| Service | MAC-VRF | Route target | VLAN | EVI | Members |
|---|---|---|---|---|---|
| E-LAN (DC-5GC) | MV-ELAN-100 | 65000:100 | 100 | 100 | CSG-1, CSG-2, RSG-1 |
| E-Line (XN-ELINE) | MV-ELINE-200 | 65000:200 | 200 | 201 on CSG-1, 202 on CSG-2 | CSG-1, CSG-2 |

| Node | VTEP source (loopback) | RD E-LAN | RD E-Line | E-Line EVI | Access ports |
|---|---|---|---|---|---|
| CSG-1 | 10.255.0.1 | 10.255.0.1:100 | 10.255.0.1:200 | `evpn mpls id 201 xconnect target-mpls-id 202` | eth8.100 (vpn-id 100), eth11.200 (vpn-id 201) |
| CSG-2 | 10.255.0.2 | 10.255.0.2:100 | 10.255.0.2:200 | `evpn mpls id 202 xconnect target-mpls-id 201` | eth8.100 (vpn-id 100), eth11.200 (vpn-id 202) |
| RSG-1 | 10.255.0.5 | 10.255.0.5:100 | none | none | eth8.100 (vpn-id 100) |

The E-Line IDs are mirrored: each side's local ID is the other side's target.

## CSG-1 and CSG-2

Values below are for CSG-1. For CSG-2 use the table above (VTEP 10.255.0.2, RDs on 10.255.0.2, E-Line local ID 202 and target 201, eth11.200 mapped to vpn-id 202).

Commit 1 comes first because the EVIs in commit 2 name these MAC-VRFs, so they must exist.

```
enable
configure terminal
evpn mpls enable
evpn mpls vtep-ip-global 10.255.0.1
mac vrf MV-ELAN-100
 description EVPN E-LAN MAC-VRF (DC-5GC)
 rd 10.255.0.1:100
 route-target both 65000:100
 evpn-vlan-service vlan-based
 exit
mac vrf MV-ELINE-200
 description EVPN E-Line MAC-VRF (Xn)
 rd 10.255.0.1:200
 route-target both 65000:200
 evpn-vlan-service vlan-based
 exit
commit
```

Commit 2 creates the EVIs and binds each to its MAC-VRF; the access circuits in commit 3 name the EVIs by vpn-id. The binding with host-reachability-protocol is what lets an EVI originate EVPN routes.

```
evpn mpls id 100
 evi-name DC-5GC
 host-reachability-protocol evpn-bgp MV-ELAN-100
 exit
evpn mpls id 201 xconnect target-mpls-id 202
 evi-name XN-ELINE
 host-reachability-protocol evpn-bgp MV-ELINE-200
 exit
commit
```

Commit 3 adds the access circuits: single-tag sub-interfaces, with the parent ports left in router mode.

```
interface eth8
 description EVPN E-LAN access port (5GC broadcast domain)
 no shutdown
 exit
interface eth8.100 switchport
 encapsulation dot1q 100
 access-if-evpn
  map vpn-id 100
  exit
 exit
interface eth11
 description EVPN E-Line access port (Xn/X2)
 no shutdown
 exit
interface eth11.200 switchport
 encapsulation dot1q 200
 access-if-evpn
  map vpn-id 201
  exit
 exit
commit
```

Save the configuration. On the screen this is seen on CSG-2 (Building configuration, then `[OK]`). On CSG-1 the end of that visit shows the buffer scrolled back, so `end` and `write memory` are not visible there, but they are in the step file.

```
end
write memory
```

Verification, run on each of the two CSGs:

```
show evpn mpls
show evpn mpls tunnel
show evpn mpls xconnect
show bgp l2vpn evpn summary
```

Expected on CSG-1 (seen on screen):

- `show evpn mpls`: Total number of entries are 3. VPN-ID 100, DC-5GC, L2, NW, source 10.255.0.1 to destination 10.255.0.5; the same to 10.255.0.2; and VPN-ID 100, DC-5GC, AC, eth8.100, Single Homed Port.
- `show evpn mpls tunnel`: 10.255.0.1 to 10.255.0.5 Resolved, evpn-id 100; 10.255.0.1 to 10.255.0.2 Resolved, evpn-id 100; Total number of entries are 2.
- `show evpn mpls xconnect`: one entry. Local VPN-ID 201, EVI-Name XN-ELINE, MTU 1500, remote VPN-ID 202, source eth11.200 (Single Homed Port), PE-IP 10.255.0.2, MTU 1500, Type AC-NW, NW-Status NW-SET. Total number of entries are 1.
- `show bgp l2vpn evpn summary`: router identifier 10.255.0.1, local AS 65000, table version 12. Neighbor 10.255.0.2: PfxRcd 2 (AD 1, MCAST 1). Neighbor 10.255.0.5: PfxRcd 1 (MCAST 1). Neighbor 10.255.0.6: 0. MACIP is 0 on all. Total number of Established sessions 3.

Expected on CSG-2 (seen on screen): `show evpn mpls` shows 3 entries (network ports from 10.255.0.2 to 10.255.0.5 and to 10.255.0.1, and AC eth8.100). Both tunnels are Resolved with evpn-id 100. The xconnect entry has local VPN-ID 202, XN-ELINE, remote 201, eth11.200, PE-IP 10.255.0.1, AC-NW, NW-SET, 1 entry. BGP: table version 12, neighbor 10.255.0.1 PfxRcd 2 (AD 1, MCAST 1), 10.255.0.5 PfxRcd 1 (MCAST 1), 10.255.0.6 PfxRcd 0.

## RSG-1 (E-LAN only)

RSG-1 is a member of the E-LAN only, so there is no MV-ELINE-200 and no E-Line EVI. On screen, RSG-1 first shows Day 7 checks (show ip vrf, show ip bgp vpnv4 all summary, show ip route vrf 5G-N3) from before this lab's typing; they are not part of this lab's commands.

Commit 1 comes first because the EVI in commit 2 names this MAC-VRF.

```
enable
configure terminal
evpn mpls enable
evpn mpls vtep-ip-global 10.255.0.5
mac vrf MV-ELAN-100
 description EVPN E-LAN MAC-VRF (DC-5GC)
 rd 10.255.0.5:100
 route-target both 65000:100
 evpn-vlan-service vlan-based
 exit
commit
```

Commit 2 creates EVI 100 and binds it to the MAC-VRF.

```
evpn mpls id 100
 evi-name DC-5GC
 host-reachability-protocol evpn-bgp MV-ELAN-100
 exit
commit
```

Commit 3 adds the single access circuit, then the configuration is saved (Building configuration, `[OK]` seen on screen).

```
interface eth8
 description EVPN E-LAN access port (5GC broadcast domain)
 no shutdown
 exit
interface eth8.100 switchport
 encapsulation dot1q 100
 access-if-evpn
  map vpn-id 100
  exit
 exit
commit
end
write memory
```

Verification:

```
show evpn mpls
show evpn mpls tunnel
show evpn mpls xconnect
show bgp l2vpn evpn summary
```

Expected (seen on screen): `show evpn mpls` shows 3 entries (network ports 10.255.0.5 to 10.255.0.2 and to 10.255.0.1, and AC eth8.100). Both tunnels Resolved, evpn-id 100, 2 entries. `show evpn mpls xconnect` shows only the legend and Total number of entries are 0. BGP: router identifier 10.255.0.5, table version 4, neighbor 10.255.0.1 PfxRcd 1 (MCAST 1), 10.255.0.2 PfxRcd 1 (MCAST 1), 10.255.0.6 PfxRcd 0, 3 Established sessions.

## ASG-1, ASG-2 and RSG-2 (nothing configured)

ASG-1 and ASG-2 are P routers: they forward on labels and hold no service state. RSG-2 is a PE with L3VPN services but is not a member of either Ethernet service. Type only the check:

```
enable
show evpn mpls
```

Expected (seen on screen on all three):

```
% Evpn mpls is not Enabled !
```

## Troubleshooting from this build

- Keep the three commits separate and in order. Each object names the one before it: the EVIs name the MAC-VRFs, and the access circuits name the EVIs by vpn-id.
- Do not leave out evpn mpls vtep-ip-global. The manual warns that without it nothing advertises and no error is reported.
- Do not leave out host-reachability-protocol evpn-bgp under each EVI. The manual says that without it the EVI originates no EVPN routes, again without an error.
- The E-Line IDs are mirrored, not identical. CSG-1 uses local 201 and target 202; CSG-2 uses local 202 and target 201.
- EVPN access circuits are tagged sub-interfaces (eth8.100, eth11.200). The manual says an untagged physical-port circuit is refused at commit on this platform, which is the opposite of the untagged routed ports used for the L3VPNs on Day 7.
- Leave the parent ports (eth8, eth11) in router mode. The manual says making the parent a switchport as well swallows the frames before the sub-interface sees them.
- On this build the E-Line does not appear in `show evpn mpls` or `show evpn mpls tunnel`, which list only the E-LAN. It does appear in `show evpn mpls xconnect` on both CSGs, with NW-SET. The manual states that the xconnect table stays empty on this image; the screen in this video shows one entry on each CSG, so the screen is the reference here.
- The manual states that forwarding does not work on this image (a documented limitation of the demo images) and that this lab is judged on the control plane. No ping or traffic test appears in this video.
- Non-members report `% Evpn mpls is not Enabled !`. That is the correct result, not a fault.
