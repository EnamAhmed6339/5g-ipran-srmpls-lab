# Lab 10 Command Pack - CE routing: the UPF

Series: 5G IPRAN SR-MPLS Lab Build, day 10 of 12. Step files: D:\5G_IPRAN_SR_MPLS_Lab\build-steps\step10-ce\ (RSG-1.txt, RSG-2.txt, UPF-5GC.txt).

## Prerequisite

Lab Day 9 complete. On RSG-1 and RSG-2, iBGP in AS 65000 is up, VRFs 5G-N3 and INET-N6 exist with `redistribute connected`, and INET-N6 already has eBGP to the cores in AS 65100. The Day 7 attachment circuits are addressed and up: RSG-1 eth6 10.30.1.1/30 (5G-N3) and eth9 10.60.1.1/30 (INET-N6); RSG-2 eth6 10.30.2.1/30 and eth9 10.60.2.1/30. On UPF-5GC (Ubuntu with FRRouting 8.4.4) the far ends 10.30.1.2/30 (eth0), 10.30.2.2/30 (eth1), 10.60.1.2/30 (eth4) and 10.60.2.2/30 (eth5) are up, and no `router bgp` is configured. On the RSGs we ran this once per console:

```
terminal length 0
terminal width 511
```

## Final state

- RSG-1 and RSG-2: one eBGP neighbour to the UPF in VRF 5G-N3 and one in VRF INET-N6, all remote-as 65200.
- UPF-5GC: `router bgp 65200`, router-id 10.30.255.1, four eBGP neighbours (remote-as 65000), three `network` statements, route-maps N3-OUT and N6-OUT applied outbound, saved to /etc/frr/frr.conf.
- The N3 anchors 10.30.255.1/32 and 10.5.5.5/32 appear only in VRF 5G-N3; the N6 anchor 10.60.255.1/32 only in VRF INET-N6.

## Per-node values (RSG-1 and RSG-2)

The two RSGs take identical commands except for the UPF neighbour addresses.

| Node | VRF 5G-N3 neighbour (eth6) | VRF INET-N6 neighbour (eth9) |
|---|---|---|
| RSG-1 | 10.30.1.2 | 10.60.1.2 |
| RSG-2 | 10.30.2.2 | 10.60.2.2 |

## RSG-1 and RSG-2: pre-check

Before changing anything we looked at the existing state. On both RSGs the INET-N6 table has no UPF prefixes yet, and there is no UPF neighbour under `router bgp 65000`.

```
show ip bgp vpnv4 all summary
show ip route vrf INET-N6
```

Expected: iBGP sessions to CSG-1, CSG-2 and the other RSG are up, INET-N6 shows its core eBGP session or sessions, and 10.60.255.1/32 is not in the table. On RSG-1 both CORE-1 (10.0.57.2) and CORE-2 (10.0.58.2) were up; on RSG-2 only CORE-2 (10.0.68.2) was up at that moment.

## RSG-1 (OcNOS)

Remark: one neighbour per VRF, inside the matching address family, so the two sessions cannot see each other's routes. Shown for RSG-1; on RSG-2 use 10.30.2.2 and 10.60.2.2.

```
enable
configure terminal
router bgp 65000
 address-family ipv4 vrf 5G-N3
  neighbor 10.30.1.2 remote-as 65200
  neighbor 10.30.1.2 description UPF-5GC N3 plane
  neighbor 10.30.1.2 activate
  exit-address-family
 address-family ipv4 vrf INET-N6
  neighbor 10.60.1.2 remote-as 65200
  neighbor 10.60.1.2 description UPF-5GC N6 plane
  neighbor 10.60.1.2 activate
  exit-address-family
 exit
```

Remark: OcNOS only applies the change on commit; write memory then saves it. On screen the commit printed no error and write memory ended with "Building configuration..." and "[OK]".

```
commit
end
write memory
```

## RSG-2 (OcNOS)

Same block as RSG-1 with the RSG-2 values from the table.

```
enable
configure terminal
router bgp 65000
 address-family ipv4 vrf 5G-N3
  neighbor 10.30.2.2 remote-as 65200
  neighbor 10.30.2.2 description UPF-5GC N3 plane
  neighbor 10.30.2.2 activate
  exit-address-family
 address-family ipv4 vrf INET-N6
  neighbor 10.60.2.2 remote-as 65200
  neighbor 10.60.2.2 description UPF-5GC N6 plane
  neighbor 10.60.2.2 activate
  exit-address-family
 exit
```

Remark: commit, then save.

```
commit
end
write memory
```

## UPF-5GC: Linux shell

Remark: the three service anchors go on the loopback so the advertised prefixes really exist. 10.30.255.1/32 is the N3 user-plane anchor, 10.5.5.5/32 an N3 service address, 10.60.255.1/32 the N6 breakout anchor.

```
ip addr add 10.30.255.1/32 dev lo
ip addr add 10.5.5.5/32 dev lo
ip addr add 10.60.255.1/32 dev lo
ip -brief addr show
```

Expected from `ip -brief addr show`: eth0 10.30.1.2/30, eth1 10.30.2.2/30, eth4 10.60.1.2/30 and eth5 10.60.2.2/30 all UP, and lo listing 10.30.255.1/32, 10.5.5.5/32 and 10.60.255.1/32.

## UPF-5GC: FRR through vtysh

Remark: vtysh is FRR's router-style CLI. Its prompt also ends in a hash sign, so check which prompt you are at. It prints "Hello, this is FRRouting (version 8.4.4)".

```
vtysh
configure terminal
router bgp 65200
 bgp router-id 10.30.255.1
```

Remark: lab shortcut. FRR 8 will not advertise over eBGP without explicit policy; this turns that requirement off. The second line lets `network` advertise a prefix before it is in the RIB.

```
 no bgp ebgp-requires-policy
 no bgp network import-check
```

Remark: one neighbour per RSG per plane, four in total.

```
 neighbor 10.30.1.1 remote-as 65000
 neighbor 10.30.1.1 description RSG-1 N3 (VRF 5G-N3)
 neighbor 10.60.1.1 remote-as 65000
 neighbor 10.60.1.1 description RSG-1 N6 (VRF INET-N6)
 neighbor 10.30.2.1 remote-as 65000
 neighbor 10.30.2.1 description RSG-2 N3 (VRF 5G-N3)
 neighbor 10.60.2.1 remote-as 65000
 neighbor 10.60.2.1 description RSG-2 N6 (VRF INET-N6)
```

Remark: advertise the anchors, and apply the outbound route-maps that keep the planes apart (N3-OUT on the N3 neighbours, N6-OUT on the N6 neighbours).

```
 address-family ipv4 unicast
  network 10.30.255.1/32
  network 10.5.5.5/32
  network 10.60.255.1/32
  neighbor 10.30.1.1 route-map N3-OUT out
  neighbor 10.60.1.1 route-map N6-OUT out
  neighbor 10.30.2.1 route-map N3-OUT out
  neighbor 10.60.2.1 route-map N6-OUT out
  exit-address-family
 exit
```

Remark: the prefix lists and route-maps the neighbours refer to. N3 may announce only its two anchors; N6 only its one.

```
ip prefix-list PL-N3 seq 5 permit 10.30.255.1/32
ip prefix-list PL-N3 seq 10 permit 10.5.5.5/32
ip prefix-list PL-N6 seq 5 permit 10.60.255.1/32
route-map N3-OUT permit 10
 match ip address prefix-list PL-N3
 exit
route-map N6-OUT permit 10
 match ip address prefix-list PL-N6
 exit
```

Remark: FRR has no commit. write memory saves to /etc/frr/frr.conf; on screen it printed "Integrated configuration saved to /etc/frr/frr.conf" and "[OK]". Then exit returns to the root shell.

```
end
write memory
exit
```

In the recording we waited about 18 seconds after this step before the checks (the longer idle wait was cut). Allow a minute or so for the sessions to establish.

## Verification

### RSG-1 and RSG-2

```
show ip route vrf 5G-N3
show ip route vrf INET-N6
```

| Node | VRF | Expected UPF routes | Not expected |
|---|---|---|---|
| RSG-1 | 5G-N3 | B 10.5.5.5/32 [20/0] via 10.30.1.2, eth6; B 10.30.255.1/32 [20/0] via 10.30.1.2, eth6 | 10.60.255.1/32 |
| RSG-1 | INET-N6 | B 10.60.255.1/32 [20/0] via 10.60.1.2, eth9 | 10.30.255.1/32, 10.5.5.5/32 |
| RSG-2 | 5G-N3 | B 10.5.5.5/32 [20/0] via 10.30.2.2, eth6; B 10.30.255.1/32 [20/0] via 10.30.2.2, eth6 | 10.60.255.1/32 |
| RSG-2 | INET-N6 | B 10.60.255.1/32 [20/0] via 10.60.2.2, eth9 | 10.30.255.1/32, 10.5.5.5/32 |

Only the absence of the N3 anchors in INET-N6 was explicitly confirmed on screen; read the 5G-N3 tables yourself to confirm that 10.60.255.1/32 is not there. The INET-N6 tables also keep the default route via the cores (RSG-1 via 10.0.57.2, RSG-2 via 10.0.68.2).

### UPF-5GC

```
vtysh -c "show bgp summary"
vtysh -c "show ip route bgp"
```

Expected from `show bgp summary` (router id 10.30.255.1, local AS 65200, four peers):

| Neighbour | AS | PfxRcd | PfxSnt | Description |
|---|---|---|---|---|
| 10.30.1.1 | 65000 | 4 | 2 | RSG-1 N3 |
| 10.30.2.1 | 65000 | 4 | 2 | RSG-2 N3 |
| 10.60.1.1 | 65000 | 11 | 1 | RSG-1 N6 |
| 10.60.2.1 | 65000 | 11 | 1 | RSG-2 N6 |

PfxSnt of 2 on the N3 sessions and 1 on the N6 sessions is the outbound route-maps working. The description column is cut off in the recording because of the terminal width.

Expected from `show ip route bgp`: a default route `B 0.0.0.0/0 [20/0]` via 10.60.1.1 (eth4) and 10.60.2.1 (eth5); 203.0.113.0/24, 203.0.113.1/32 and 203.0.113.2/32, 10.0.57.0/30, 10.0.58.0/30, 10.0.68.0/30, 10.255.0.7/32 and 10.255.0.8/32 via both N6 next hops; 10.20.1.0/29 and 10.20.2.0/29 via 10.30.1.1 (eth0) and 10.30.2.1 (eth1). Some connected-subnet entries in 10.30.x and 10.60.x are shown as inactive.

## Troubleshooting from this build

- Sessions up but nothing advertised from the UPF: check `no bgp ebgp-requires-policy` is present. FRR 8 does not advertise over eBGP without policy and gives no error.
- Sessions down on one RSG: the neighbour is probably not committed. On OcNOS the change needs `commit`; check the end of `show running-config` for the neighbour under the right VRF address family.
- Neighbour placed in the wrong VRF: the N3 neighbour must be under `address-family ipv4 vrf 5G-N3` and the N6 neighbour under `address-family ipv4 vrf INET-N6`.
- An anchor with nothing behind it: `network` with `no bgp network import-check` advertises a prefix even if it is not on the box. Add the loopback addresses first and check them with `ip -brief addr show`.
- Planes joined through the UPF: if the outbound route-maps are missing, N3 prefixes can appear in INET-N6 and the reverse. Check each VRF's table, not only the session state.
- Prompt confusion: vtysh and bash both end in a hash sign. Type `exit` once to leave vtysh before using shell commands.
- No commit on FRR: use `write memory`. On OcNOS use `commit`, then `write memory`.
- Order: the recording configures RSG-1, RSG-2 and then the UPF, whereas the MANUAL.html text says the UPF first. On screen the sessions were up after the UPF was configured last.
