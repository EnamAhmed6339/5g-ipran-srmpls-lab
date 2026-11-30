# Lab 6 Command Pack - BGP Overlay: VPNv4 and EVPN

Series: 5G IPRAN SR-MPLS Lab Build, Lab 6 of 12. Platform: OcNOS on CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2 (EVE-NG).

## Prerequisite

- Labs 2 to 5 complete on all six OcNOS routers: IS-IS Level-2, SR-MPLS, TI-LFA and flex-algo, MTU 8950 core links.
- Loopbacks 10.255.0.1 to 10.255.0.6 reachable from every node.
- No BGP configured on any router.
- Console or SSH session open to each of the six routers, at the privileged prompt (enable).

## Design for this lab

- AS 65000, iBGP only, full mesh between the four PEs: 6 sessions (n(n-1)/2 with n = 4), no route reflector.
- Sessions loopback to loopback; update-source is the node's own loopback ADDRESS, never "lo".
- Address families on every session: vpnv4 unicast and l2vpn evpn, each neighbour activated in each family.
- ASG-1 and ASG-2 get no BGP.

## CSG-1, CSG-2, RSG-1, RSG-2 (same block, per-node values)

| Node | router-id and own loopback | Peer 1 | Peer 2 | Peer 3 |
|---|---|---|---|---|
| CSG-1 | 10.255.0.1 | 10.255.0.2 (CSG-2) | 10.255.0.5 (RSG-1) | 10.255.0.6 (RSG-2) |
| CSG-2 | 10.255.0.2 | 10.255.0.1 (CSG-1) | 10.255.0.5 (RSG-1) | 10.255.0.6 (RSG-2) |
| RSG-1 | 10.255.0.5 | 10.255.0.1 (CSG-1) | 10.255.0.2 (CSG-2) | 10.255.0.6 (RSG-2) |
| RSG-2 | 10.255.0.6 | 10.255.0.1 (CSG-1) | 10.255.0.2 (CSG-2) | 10.255.0.5 (RSG-1) |

Below is the exact block for CSG-1. For the other three, replace the router-id and every update-source with that node's own loopback, and use the peers from the table (the description text names the peer).

Open configuration mode and create the BGP process. The router-id is pinned to the loopback so it does not change if an interface goes away.

```
enable
configure terminal
router bgp 65000
 bgp router-id 10.255.0.1
```

The three iBGP peers, addressed by loopback. update-source uses the node's own address (10.255.0.1 here); "update-source lo" would source from 127.0.0.1 on this platform and the session would sit in Idle.

```
 neighbor 10.255.0.2 remote-as 65000
 neighbor 10.255.0.2 description iBGP to CSG-2
 neighbor 10.255.0.2 update-source 10.255.0.1
 neighbor 10.255.0.5 remote-as 65000
 neighbor 10.255.0.5 description iBGP to RSG-1
 neighbor 10.255.0.5 update-source 10.255.0.1
 neighbor 10.255.0.6 remote-as 65000
 neighbor 10.255.0.6 description iBGP to RSG-2
 neighbor 10.255.0.6 update-source 10.255.0.1
```

Activate each peer in each address family. A neighbour that is not activated in a family exchanges nothing of that type.

```
 address-family vpnv4 unicast
  neighbor 10.255.0.2 activate
  neighbor 10.255.0.5 activate
  neighbor 10.255.0.6 activate
  exit-address-family
 address-family l2vpn evpn
  neighbor 10.255.0.2 activate
  neighbor 10.255.0.5 activate
  neighbor 10.255.0.6 activate
  exit-address-family
 exit
```

Commit the whole block as one transaction, leave configuration mode, then save to startup-config. On OcNOS, commit is not write memory.

```
commit
end
write memory
```

Expected: "Building configuration..." then "[OK]".

### Per-node commands that differ

CSG-2 (router-id 10.255.0.2):

```
 bgp router-id 10.255.0.2
 neighbor 10.255.0.1 remote-as 65000
 neighbor 10.255.0.1 description iBGP to CSG-1
 neighbor 10.255.0.1 update-source 10.255.0.2
 neighbor 10.255.0.5 remote-as 65000
 neighbor 10.255.0.5 description iBGP to RSG-1
 neighbor 10.255.0.5 update-source 10.255.0.2
 neighbor 10.255.0.6 remote-as 65000
 neighbor 10.255.0.6 description iBGP to RSG-2
 neighbor 10.255.0.6 update-source 10.255.0.2
```

Activate 10.255.0.1, 10.255.0.5 and 10.255.0.6 in both address families.

RSG-1 (router-id 10.255.0.5):

```
 bgp router-id 10.255.0.5
 neighbor 10.255.0.1 remote-as 65000
 neighbor 10.255.0.1 description iBGP to CSG-1
 neighbor 10.255.0.1 update-source 10.255.0.5
 neighbor 10.255.0.2 remote-as 65000
 neighbor 10.255.0.2 description iBGP to CSG-2
 neighbor 10.255.0.2 update-source 10.255.0.5
 neighbor 10.255.0.6 remote-as 65000
 neighbor 10.255.0.6 description iBGP to RSG-2
 neighbor 10.255.0.6 update-source 10.255.0.5
```

Activate 10.255.0.1, 10.255.0.2 and 10.255.0.6 in both address families.

RSG-2 (router-id 10.255.0.6):

```
 bgp router-id 10.255.0.6
 neighbor 10.255.0.1 remote-as 65000
 neighbor 10.255.0.1 description iBGP to CSG-1
 neighbor 10.255.0.1 update-source 10.255.0.6
 neighbor 10.255.0.2 remote-as 65000
 neighbor 10.255.0.2 description iBGP to CSG-2
 neighbor 10.255.0.2 update-source 10.255.0.6
 neighbor 10.255.0.5 remote-as 65000
 neighbor 10.255.0.5 description iBGP to RSG-1
 neighbor 10.255.0.5 update-source 10.255.0.6
```

Activate 10.255.0.1, 10.255.0.2 and 10.255.0.5 in both address families.

### Verification on each PE (after all four are configured)

Both ends must be configured before a session can establish, so run these last.

```
show ip bgp vpnv4 all summary
show bgp l2vpn evpn summary
```

Expected on the screen of this build, on all four PEs:

- Three neighbours, each in AS 65000, with the description "iBGP to <peer>".
- "Total number of neighbors 3" and "Total number of Established sessions 3" (seen in the vpnv4 summary).
- PfxRcd 0 on every neighbour; in the evpn summary all route-type columns (AD, MACIP, MCAST, ESI, PREFIX-ROUTE) are 0.
- Router identifier equals the node's loopback (10.255.0.1, .2, .5, .6).

## ASG-1 and ASG-2 (nothing to configure)

Confirm the transit routers carry no BGP. The command must return nothing, and the prompt returns at once.

```
enable
show running-config | include router bgp
```

## Final state

- Four PEs hold six iBGP sessions (each seen from both ends), each carrying vpnv4 unicast and l2vpn evpn, all Established, zero prefixes.
- ASG-1 and ASG-2 have no BGP configuration.
- Configuration saved on the PEs with write memory.

## Troubleshooting from this build

- Never use "update-source lo". On OcNOS the loopback's primary address is 127.0.0.1 (the SR address is secondary), so the peer sees an unknown source and the session stays in Idle with no explanatory log. Use the loopback address.
- Activate every neighbour in each address family. Without it the session can come up and still carry nothing of that type. If a peer is Established in one family but not the other, look for a missing activate.
- Sessions need both ends. While the mesh is being built, earlier PEs show peers that are not Established; check only after all four PEs are saved.
- iBGP does not re-advertise between iBGP peers, so a missing pairing leaves two PEs that never exchange routes. Compare your peer list with the table above.
- Zero prefixes is correct today. No VRFs or EVPN instances exist until Labs 7 and 8.
- No BGP on ASG-1 or ASG-2 is the design. If a route ever appears there, something was configured on the wrong router.
- The vpnv4 summary on this image is "show ip bgp vpnv4 all summary". The form "show bgp vpnv4 unicast summary" does not exist here (per the manual, checked on the live node). EVPN uses "show bgp l2vpn evpn summary".
- Always "commit" before "end", then "write memory"; commit does not save to startup-config.
