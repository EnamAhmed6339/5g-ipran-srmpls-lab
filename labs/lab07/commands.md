# Lab 7 Command Pack - L3VPN services

Series: 5G IPRAN SR-MPLS Lab Build, day 7 of 12. Step files: D:\5G_IPRAN_SR_MPLS_Lab\build-steps\step07-l3vpn\ (one file per node).

## Prerequisite

Lab Day 6 complete: iBGP with the vpnv4 and L2VPN EVPN address families is Established between CSG-1, CSG-2, RSG-1 and RSG-2 (loopbacks 10.255.0.1, .2, .5, .6), all with 0 prefixes received. The IS-IS SR-MPLS underlay with 8950 MTU is up. On the console it helps to run these once per node:

```
terminal length 0
terminal width 511
```

## Final state

- CSG-1 and CSG-2: three VRFs (5G-N3, 5G-OM, 5G-SYNC), three circuits each.
- RSG-1: four VRFs (5G-N3, 5G-OM, 5G-SYNC, INET-N6), two service loopbacks, three circuits.
- RSG-2: two VRFs (5G-N3, INET-N6), two circuits.
- ASG-1 and ASG-2: no service VRF, nothing configured.
- VPNv4 prefix counts above zero on all four PEs.

## Per-node values

Every VRF uses `rd <PE loopback>:<service>` and `route-target both 65000:<service>`. Services: 5G-N3 = 31, 5G-OM = 32, 5G-SYNC = 33, INET-N6 = 34.

| Node | Loopback | VRFs and RDs |
|---|---|---|
| CSG-1 | 10.255.0.1 | 5G-N3 10.255.0.1:31, 5G-OM 10.255.0.1:32, 5G-SYNC 10.255.0.1:33 |
| CSG-2 | 10.255.0.2 | 5G-N3 10.255.0.2:31, 5G-OM 10.255.0.2:32, 5G-SYNC 10.255.0.2:33 |
| RSG-1 | 10.255.0.5 | 5G-N3 :31, 5G-OM :32, 5G-SYNC :33, INET-N6 :34 (all 10.255.0.5) |
| RSG-2 | 10.255.0.6 | 5G-N3 10.255.0.6:31, INET-N6 10.255.0.6:34 |

| Node | Port | VRF | Address | Faces |
|---|---|---|---|---|
| CSG-1 | eth1 | 5G-N3 | 10.20.1.1/29 | gNB-1 N3 (production VLAN 10) |
| CSG-1 | eth9 | 5G-OM | 10.21.1.1/29 | gNB-1 OAM (VLAN 20) |
| CSG-1 | eth10 | 5G-SYNC | 10.23.1.1/29 | gNB-1 PTP (VLAN 40) |
| CSG-2 | eth1 | 5G-N3 | 10.20.2.1/29 | gNB-2 N3 |
| CSG-2 | eth9 | 5G-OM | 10.21.2.1/29 | gNB-2 OAM |
| CSG-2 | eth10 | 5G-SYNC | 10.23.2.1/29 | gNB-2 PTP |
| RSG-1 | eth6 | 5G-N3 | 10.30.1.1/30 | UPF N3 plane A (VLAN 30) |
| RSG-1 | eth9 | INET-N6 | 10.60.1.1/30 | UPF N6 plane A (VLAN 60) |
| RSG-1 | eth7 | 5G-OM | 10.50.0.1/29 | NMS in-band (VLAN 50) |
| RSG-1 | loopback1 | 5G-SYNC | 10.23.255.1/32 | PTP grandmaster anchor |
| RSG-1 | loopback2 | 5G-OM | 10.21.255.1/32 | OAM collector anchor |
| RSG-2 | eth6 | 5G-N3 | 10.30.2.1/30 | UPF N3 plane B |
| RSG-2 | eth9 | INET-N6 | 10.60.2.1/30 | UPF N6 plane B |

## CSG-1 and CSG-2 (same commands, per-node values above)

Commit 1 of 2: the VRF definitions. This commit must succeed on its own, because interfaces and BGP name these VRFs. Shown for CSG-1; on CSG-2 use rd 10.255.0.2:31, :32, :33.

```
enable
configure terminal
ip vrf 5G-N3
 description 5G user plane (N3 GTP-U, gNB<->UPF)
 rd 10.255.0.1:31
 route-target both 65000:31
 exit
ip vrf 5G-OM
 description gNodeB OAM / element management
 rd 10.255.0.1:32
 route-target both 65000:32
 exit
ip vrf 5G-SYNC
 description PTP-1588 / clock distribution
 rd 10.255.0.1:33
 route-target both 65000:33
 exit
commit
```

Commit 2 of 2: circuits and BGP. Bind the VRF before the address, because ip vrf forwarding wipes any address already on the port. On CSG-2 use gNB-2 in the descriptions and the CSG-2 addresses from the table.

```
interface eth1
 description gNB-1 N3 user plane [service VLAN 10 in the production design]
 mtu 8950
 ip vrf forwarding 5G-N3
 ip address 10.20.1.1/29
 no shutdown
 exit
interface eth9
 description gNB-1 OAM [service VLAN 20 in the production design]
 mtu 8950
 ip vrf forwarding 5G-OM
 ip address 10.21.1.1/29
 no shutdown
 exit
interface eth10
 description gNB-1 PTP [service VLAN 40 in the production design]
 mtu 8950
 ip vrf forwarding 5G-SYNC
 ip address 10.23.1.1/29
 no shutdown
 exit
router bgp 65000
 address-family ipv4 vrf 5G-N3
  redistribute connected
  exit-address-family
 address-family ipv4 vrf 5G-OM
  redistribute connected
  exit-address-family
 address-family ipv4 vrf 5G-SYNC
  redistribute connected
  exit-address-family
 exit
commit
```

Save the configuration, then verify.

```
end
write memory
show ip vrf
show ip bgp vpnv4 all summary
show ip route vrf 5G-N3
```

Expected on CSG-1 (seen on screen): the three VRFs with eth1, eth9, eth10 and RDs 10.255.0.1:31, :32, :33; three Established VPNv4 sessions with PfxRcd 2 (10.255.0.2), 3 (10.255.0.5) and 1 (10.255.0.6); in the 5G-N3 table C 10.20.1.0/29 on eth1 and B routes for 10.20.2.0/29 via 10.255.0.2, 10.30.1.0/30 via 10.255.0.5 and 10.30.2.0/30 via 10.255.0.6.

Expected on CSG-2: the three VRFs with RDs 10.255.0.2:31, :32, :33, and three Established sessions with PfxRcd 3 (10.255.0.1), 3 (10.255.0.5) and 1 (10.255.0.6). The route table was on screen too briefly in the recording to read, so it is not quoted.

## ASG-1 and ASG-2 (no configuration)

Checks only. The P routers carry the VPN traffic and hold none of its state.

```
enable
show ip vrf
show running-config | include ip vrf
```

Expected on screen: only the management VRF is listed, with "Total Number of configured IP VRF's: 1". The step files and manual say the output should be empty; the real output includes the built-in management VRF.

## RSG-1

Commit 1 of 2: four VRFs, including INET-N6. VRFs first, for the same reason as above.

```
enable
configure terminal
ip vrf 5G-N3
 description 5G user plane (N3 GTP-U, gNB<->UPF)
 rd 10.255.0.5:31
 route-target both 65000:31
 exit
ip vrf 5G-OM
 description gNodeB OAM / element management
 rd 10.255.0.5:32
 route-target both 65000:32
 exit
ip vrf 5G-SYNC
 description PTP-1588 / clock distribution
 rd 10.255.0.5:33
 route-target both 65000:33
 exit
ip vrf INET-N6
 description N6 / SGi internet breakout to IP core
 rd 10.255.0.5:34
 route-target both 65000:34
 exit
commit
```

Commit 2 of 2: service loopbacks, circuits and BGP. Use the form loopbackN; the manual notes that interface lo.N fails at commit and lo1 is rejected.

```
interface loopback1
 ip vrf forwarding 5G-SYNC
 ip address 10.23.255.1/32
 exit
interface loopback2
 ip vrf forwarding 5G-OM
 ip address 10.21.255.1/32
 exit
interface eth6
 description UPF N3 (plane A) [service VLAN 30 in the production design]
 mtu 8950
 ip vrf forwarding 5G-N3
 ip address 10.30.1.1/30
 no shutdown
 exit
interface eth9
 description UPF N6 (plane A) [service VLAN 60 in the production design]
 mtu 8950
 ip vrf forwarding INET-N6
 ip address 10.60.1.1/30
 no shutdown
 exit
interface eth7
 description NMS in-band (OAM) [service VLAN 50 in the production design]
 mtu 8950
 ip vrf forwarding 5G-OM
 ip address 10.50.0.1/29
 no shutdown
 exit
router bgp 65000
 address-family ipv4 vrf 5G-N3
  redistribute connected
  exit-address-family
 address-family ipv4 vrf 5G-OM
  redistribute connected
  exit-address-family
 address-family ipv4 vrf 5G-SYNC
  redistribute connected
  exit-address-family
 address-family ipv4 vrf INET-N6
  redistribute connected
  exit-address-family
 exit
commit
```

After this commit the kernel prints "default qdisc (pfifo_fast) fail, fallback to noqueue" for loopback1 and loopback2. These messages are informational.

```
end
write memory
show ip vrf
show ip bgp vpnv4 all summary
show ip route vrf 5G-N3
```

Expected (seen on screen): five VRFs listed including management; 5G-N3 on eth6, 5G-OM on eth7 and loopback2, 5G-SYNC on loopback1, INET-N6 on eth9; RDs 10.255.0.5:31 to :34. Three Established VPNv4 sessions with PfxRcd 3 (10.255.0.1), 2 (10.255.0.2) and 2 (10.255.0.6). 5G-N3 table: B 10.20.1.0/29 via 10.255.0.1, B 10.20.2.0/29 via 10.255.0.2, C 10.30.1.0/30 on eth6, B 10.30.2.0/30 via 10.255.0.6.

## RSG-2

Commit 1 of 2: only the two VRFs this router needs.

```
enable
configure terminal
ip vrf 5G-N3
 description 5G user plane (N3 GTP-U, gNB<->UPF)
 rd 10.255.0.6:31
 route-target both 65000:31
 exit
ip vrf INET-N6
 description N6 / SGi internet breakout to IP core
 rd 10.255.0.6:34
 route-target both 65000:34
 exit
commit
```

Commit 2 of 2: circuits and BGP.

```
interface eth6
 description UPF N3 (plane B) [service VLAN 30 in the production design]
 mtu 8950
 ip vrf forwarding 5G-N3
 ip address 10.30.2.1/30
 no shutdown
 exit
interface eth9
 description UPF N6 (plane B) [service VLAN 60 in the production design]
 mtu 8950
 ip vrf forwarding INET-N6
 ip address 10.60.2.1/30
 no shutdown
 exit
router bgp 65000
 address-family ipv4 vrf 5G-N3
  redistribute connected
  exit-address-family
 address-family ipv4 vrf INET-N6
  redistribute connected
  exit-address-family
 exit
commit
```

```
end
write memory
show ip vrf
show ip bgp vpnv4 all summary
show ip route vrf 5G-N3
```

Expected (seen on screen): 5G-N3 on eth6 and INET-N6 on eth9, RDs 10.255.0.6:31 and :34, three configured VRFs counting management. VPNv4 sessions Established with PfxRcd 1 (10.255.0.1), 1 (10.255.0.2) and 2 (10.255.0.5). 5G-N3 table: B 10.20.1.0/29 via 10.255.0.1, B 10.20.2.0/29 via 10.255.0.2, B 10.30.1.0/30 via 10.255.0.5, C 10.30.2.0/30 on eth6. No 5G-OM or 5G-SYNC prefixes appear, because those carry different route targets.

## Troubleshooting from this build

- Keep commit 1 and commit 2 separate. The interfaces and the BGP address families name VRFs, which must exist in the running configuration first.
- ip vrf forwarding wipes the address on the interface. Always bind the VRF first and then set the address.
- If the VPN looks empty (VPNv4 prefix counts still 0), check that redistribute connected is present under each address family ipv4 vrf. Every other command succeeds without it.
- The RD does not control import. If routes do not arrive, check the route target on both PEs, not the RD.
- Use interface loopbackN for a VRF loopback. The manual reports that lo.N is accepted at the CLI but fails at commit, and lo1 is rejected.
- Kernel messages about loopback qdisc falling back to noqueue after the commit are informational.
- If routes still do not appear, check the underlay first. The manual notes that after a flex-algo change the forwarding state can go stale and BGP sessions can hang without a BGP error; an IGP reconvergence fixes it, a clear ip bgp does not. This was not needed in this build.
- The manual explains that tagged sub-interfaces and VRF-bound SVIs do not pass inbound traffic on this image, which is why the circuits are plain routed ports with the production VLAN kept in the description.
- No ping or traffic test is shown in this video. The proof is the control plane: the VRF list, the VPNv4 counts and the VRF route tables.
