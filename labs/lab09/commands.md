# Lab 9 Command Pack - IP core handoff, Option A

Series: 5G IPRAN SR-MPLS Lab Build, day 9 of 12. Step files: D:\5G_IPRAN_SR_MPLS_Lab\build-steps\step09-coreiface\ (one file per node: RSG-1, RSG-2, CORE-1, CORE-2).

## Prerequisite

Lab Day 8 complete. VRF INET-N6 exists on RSG-1 and RSG-2 with `redistribute connected` under `address-family ipv4 vrf INET-N6` in `router bgp 65000`. The iBGP mesh (loopbacks 10.255.0.1, .2, .5, .6) is Established. The RSG handoff ports (eth4 and eth5 on RSG-1, eth4 on RSG-2) have no configuration. CORE-1 and CORE-2 are factory Huawei NE40E routers at the `<HUAWEI>` prompt. On the RSGs it helps to run once per node:

```
terminal length 0
terminal width 511
```

On the cores the recording used `screen-length 0 temporary` before the display commands.

## Final state

- RSG-1: eth4 (10.0.57.1/30) and eth5 (10.0.58.1/30) in VRF INET-N6, eBGP to 10.0.57.2 and 10.0.58.2 (AS 65100).
- RSG-2: eth4 (10.0.68.1/30) in VRF INET-N6, eBGP to 10.0.68.2 (AS 65100).
- CORE-1 (AS 65100, 10.255.0.7): eBGP to RSG-1, iBGP to CORE-2.
- CORE-2 (AS 65100, 10.255.0.8): eBGP to RSG-1 and RSG-2, iBGP to CORE-1.
- 0.0.0.0/0 learned by BGP in VRF INET-N6 on both RSGs.

## Handoff links

| IPRAN side | Address | Core side | Address | Session |
|---|---|---|---|---|
| RSG-1 eth4 | 10.0.57.1/30 | CORE-1 Ethernet1/0/0 | 10.0.57.2/30 | eBGP 65000 to 65100 |
| RSG-1 eth5 | 10.0.58.1/30 | CORE-2 Ethernet1/0/2 | 10.0.58.2/30 | eBGP 65000 to 65100 |
| RSG-2 eth4 | 10.0.68.1/30 | CORE-2 Ethernet1/0/0 | 10.0.68.2/30 | eBGP 65000 to 65100 |
| CORE-1 Ethernet1/0/1 | 10.0.78.1/30 | CORE-2 Ethernet1/0/1 | 10.0.78.2/30 | iBGP 65100 |

| Core | LoopBack0 (router-id) | LoopBack1 (simulated internet) |
|---|---|---|
| CORE-1 | 10.255.0.7/32 | 203.0.113.1/32 |
| CORE-2 | 10.255.0.8/32 | 203.0.113.2/32 |

## RSG-1 (OcNOS)

Pre-state checks shown at the start of the recording (not part of the step file):

```
show evpn mpls
show evpn mpls tunnel
show evpn mpls xconnect
show bgp l2vpn evpn summary
show running-config
```

Expected: `show evpn mpls` shows 3 entries; `show bgp l2vpn evpn summary` shows 10.255.0.1, 10.255.0.2 and 10.255.0.6 Established (3 sessions). The running-config has the INET-N6 address family but no eth4 or eth5 configuration.

Handoff ports. The VRF is bound before the address, because `ip vrf forwarding` wipes any address on the port.

```
enable
configure terminal
interface eth4
 description eBGP handoff to CORE-1 (VRF INET-N6)
 mtu 8950
 ip vrf forwarding INET-N6
 ip address 10.0.57.1/30
 no shutdown
 exit
interface eth5
 description eBGP handoff to CORE-2 (VRF INET-N6)
 mtu 8950
 ip vrf forwarding INET-N6
 ip address 10.0.58.1/30
 no shutdown
 exit
```

eBGP from inside the VRF. Commit applies the candidate; write memory saves it.

```
router bgp 65000
 address-family ipv4 vrf INET-N6
  neighbor 10.0.57.2 remote-as 65100
  neighbor 10.0.57.2 description eBGP to CORE-1
  neighbor 10.0.57.2 activate
  neighbor 10.0.58.2 remote-as 65100
  neighbor 10.0.58.2 description eBGP to CORE-2
  neighbor 10.0.58.2 activate
  exit-address-family
 exit
commit
end
write memory
```

## RSG-2 (OcNOS)

Pre-state check shown in the recording: `show evpn mpls` answers `% Evpn mpls is not Enabled !` on this router.

```
enable
configure terminal
interface eth4
 description eBGP handoff to CORE-2 (VRF INET-N6)
 mtu 8950
 ip vrf forwarding INET-N6
 ip address 10.0.68.1/30
 no shutdown
 exit
```

Commit, then save.

```
router bgp 65000
 address-family ipv4 vrf INET-N6
  neighbor 10.0.68.2 remote-as 65100
  neighbor 10.0.68.2 description eBGP to CORE-2
  neighbor 10.0.68.2 activate
  exit-address-family
 exit
commit
end
write memory
```

Expected: `Building configuration...` then `[OK]`.

## CORE-1 and CORE-2 (Huawei VRP)

The two cores follow the same pattern. This is VRP, not OcNOS: `system-view` instead of `configure terminal`, `quit` instead of `exit`, `display` instead of `show`, `undo` instead of `no`, dotted masks, and ports administratively down by default. The CORE-1 tab opened on old scrollback from an earlier session; it is not part of this build.

Per-node values:

| Value | CORE-1 | CORE-2 |
|---|---|---|
| sysname | CORE-1 | CORE-2 |
| LoopBack0 | 10.255.0.7 | 10.255.0.8 |
| LoopBack1 | 203.0.113.1 | 203.0.113.2 |
| Port to RSG-1 | Ethernet1/0/0, 10.0.57.2 | Ethernet1/0/2, 10.0.58.2 |
| Port to RSG-2 | none | Ethernet1/0/0, 10.0.68.2 |
| Port to other core | Ethernet1/0/1, 10.0.78.1 | Ethernet1/0/1, 10.0.78.2 |
| iBGP peer | 10.0.78.2 | 10.0.78.1 |
| eBGP peers (AS 65000) | 10.0.57.1 | 10.0.58.1 and 10.0.68.1 |

### CORE-1 base configuration

Names, loopbacks and ports. LoopBack1 must be a /32. `undo dcn` prompts `[Y/N]`; answer Y. `undo shutdown` is needed because VRP ports are down by default.

```
system-view
sysname CORE-1
interface LoopBack0
 description CORE-1 router-id
 ip address 10.255.0.7 255.255.255.255
 quit
interface LoopBack1
 description Simulated Internet / N6-SGi destination
 ip address 203.0.113.1 255.255.255.255
 quit
interface Ethernet1/0/0
 description eBGP handoff to RSG-1 (its VRF INET-N6)
 undo dcn
 undo shutdown
 ip address 10.0.57.2 255.255.255.252
 quit
interface Ethernet1/0/1
 description core-core link to CORE-2
 undo dcn
 undo shutdown
 ip address 10.0.78.1 255.255.255.252
 quit
```

Routes to NULL0 give the core something to originate. The two "next hop is not configured" warnings are expected.

```
ip route-static 0.0.0.0 0.0.0.0 NULL0
ip route-static 203.0.113.0 255.255.255.0 NULL0
```

### CORE-1 BGP

`next-hop-local` goes on the iBGP peer only. `default-route-advertise` hands the RSG its default. Commit applies the configuration; `return` leaves system view.

```
bgp 65100
 router-id 10.255.0.7
 peer 10.0.78.2 as-number 65100
 peer 10.0.78.2 description iBGP to CORE-2
 peer 10.0.57.1 as-number 65000
 peer 10.0.57.1 description eBGP to RSG-1
 ipv4-family unicast
  network 203.0.113.1 255.255.255.255
  network 203.0.113.0 255.255.255.0
  network 10.255.0.7 255.255.255.255
  peer 10.0.78.2 enable
  peer 10.0.78.2 next-hop-local
  peer 10.0.57.1 enable
  peer 10.0.57.1 default-route-advertise
  quit
 quit
commit
return
```

### CORE-2 base configuration

```
system-view
sysname CORE-2
interface LoopBack0
 description CORE-2 router-id
 ip address 10.255.0.8 255.255.255.255
 quit
interface LoopBack1
 description Simulated Internet / N6-SGi destination
 ip address 203.0.113.2 255.255.255.255
 quit
interface Ethernet1/0/2
 description eBGP handoff to RSG-1 (its VRF INET-N6)
 undo dcn
 undo shutdown
 ip address 10.0.58.2 255.255.255.252
 quit
interface Ethernet1/0/0
 description eBGP handoff to RSG-2 (its VRF INET-N6)
 undo dcn
 undo shutdown
 ip address 10.0.68.2 255.255.255.252
 quit
interface Ethernet1/0/1
 description core-core link to CORE-1
 undo dcn
 undo shutdown
 ip address 10.0.78.2 255.255.255.252
 quit
ip route-static 0.0.0.0 0.0.0.0 NULL0
ip route-static 203.0.113.0 255.255.255.0 NULL0
```

In the recording the `undo dcn` prompt (`Warning: This operation will disable the DCN function. Continue? [Y/N]:Y`) was visible and answered Y on Ethernet1/0/0 and Ethernet1/0/1.

### CORE-2 BGP

Two eBGP peers, each receiving a default route. Commit, then return.

```
bgp 65100
 router-id 10.255.0.8
 peer 10.0.78.1 as-number 65100
 peer 10.0.78.1 description iBGP to CORE-1
 peer 10.0.58.1 as-number 65000
 peer 10.0.58.1 description eBGP to RSG-1
 peer 10.0.68.1 as-number 65000
 peer 10.0.68.1 description eBGP to RSG-2
 ipv4-family unicast
  network 203.0.113.2 255.255.255.255
  network 203.0.113.0 255.255.255.0
  network 10.255.0.8 255.255.255.255
  peer 10.0.78.1 enable
  peer 10.0.78.1 next-hop-local
  peer 10.0.58.1 enable
  peer 10.0.58.1 default-route-advertise
  peer 10.0.68.1 enable
  peer 10.0.68.1 default-route-advertise
  quit
 quit
commit
return
```

On VRP the `[*CORE-x]` prompt marks pending changes; after `commit` and `return` the prompt is `<CORE-x>`.

## Verification

### RSG-1 and RSG-2

```
show ip bgp vpnv4 all summary
show ip route vrf INET-N6
```

Expected on RSG-1: VRF INET-N6 (RD 10.255.0.5:34) neighbors 10.0.57.2 and 10.0.58.2, AS 65100, PfxRcd 6 each, "Total number of Established sessions 2" for the VRF. The route table shows `Gateway of last resort is 10.0.57.2 to network 0.0.0.0` and `B* 0.0.0.0/0 [20/0] via 10.0.57.2, eth4`; connected 10.0.57.0/30 (eth4) and 10.0.58.0/30 (eth5); BGP routes for 10.255.0.7/32, 10.255.0.8/32, 203.0.113.0/24, 203.0.113.1/32 and 203.0.113.2/32, all via 10.0.57.2 eth4; and 10.0.68.0/30 and 10.60.2.0/30 [200/0] via 10.255.0.6.

Expected on RSG-2: VRF INET-N6 (RD 10.255.0.6:34) neighbor 10.0.68.2, AS 65100, PfxRcd 6, one Established session. `Gateway of last resort is 10.0.68.2 to network 0.0.0.0`, `B* 0.0.0.0/0 [20/0] via 10.0.68.2, eth4`, the same core routes via 10.0.68.2 eth4, and 10.0.57.0/30 and 10.0.58.0/30 [200/0] via 10.255.0.5.

### CORE-1 and CORE-2

```
screen-length 0 temporary
display ip routing-table
display bgp peer
display ip interface brief
```

Expected on CORE-1: router ID 10.255.0.7, AS 65100, 2 peers, 2 Established: 10.0.57.1 (AS 65000, PrefRcv 5) and 10.0.78.2 (AS 65100, PrefRcv 8). Routing table: 20 destinations, with 0.0.0.0/0 and 203.0.113.0/24 as Static NULL0, and 10.255.0.8/32 and 203.0.113.2/32 learned by IBGP via 10.0.78.2. Interfaces: Ethernet1/0/0 10.0.57.2/30 and Ethernet1/0/1 10.0.78.1/30 up/up, LoopBack0 10.255.0.7/32, LoopBack1 203.0.113.1/32.

Expected on CORE-2: router ID 10.255.0.8, 3 peers, 3 Established: 10.0.58.1 (AS 65000, PrefRcv 5), 10.0.68.1 (AS 65000, PrefRcv 5), 10.0.78.1 (AS 65100, PrefRcv 7). Routing table: 22 destinations. Interfaces: Ethernet1/0/0 10.0.68.2/30, Ethernet1/0/1 10.0.78.2/30, Ethernet1/0/2 10.0.58.2/30, all up/up; LoopBack0 10.255.0.8/32, LoopBack1 203.0.113.2/32.

Note: on both cores `display ip interface brief` also listed EthernetX.4094 rows (128.1.138.137/16) in the recording, even after `undo dcn`. The handoff ports themselves had the right addresses and were up/up, so the handoff worked.

## Troubleshooting from this build

- `undo dcn` prompts `[Y/N]`. An unanswered prompt can take the next line as its answer, so answer Y before typing on.
- VRP ports are down by default. Without `undo shutdown` the symptom looks like a cabling fault.
- LoopBack1 must be a /32. A /24 on both cores makes each treat the other's internet address as connected.
- `next-hop-local` on the core-core iBGP peer, or the far core learns next hops it cannot reach.
- On the RSG ports, bind `ip vrf forwarding INET-N6` before `ip address`; binding wipes the address.
- VRP needs its own `commit`. A `[*` in the prompt means changes are still pending.
- A session counts only when both ends show Established. Check the RSG side and the core side.
- The handoff ports have no earlier configuration; do not expect to find addresses on eth4 or eth5.
