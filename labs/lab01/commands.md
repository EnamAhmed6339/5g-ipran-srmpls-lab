# Lab 1 Command Pack - Interfaces and Addressing

Series: 5G IPRAN SR-MPLS Lab Build, Day 1 of 12. Source files: `build-steps/step01-interfaces/<NODE>.txt`. Video: Day01_Interfaces_final.mp4.

## Prerequisite and final state

- Prerequisite: none. The EVE-NG lab is running with six OcNOS routers (CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2) powered on and reachable by console. Each is blank: hostname `OcNOS`, interfaces eth0 to eth11 without addresses, `lo` holding only 127.0.0.1/8 (this is what `show running-config` showed on CSG-1 at the start of the video).
- Final state: every router has its hostname, an OOB address on eth0, a /32 loopback added as `secondary`, and its core links addressed as /30 with MTU 8950. All configured ports show Admin up and Link up in `show ip interface brief`. The configuration is committed and saved with `write memory`. No routing protocol exists yet.

## Addressing plan

| Node | Loopback (secondary) | OOB eth0 | Core links |
|---|---|---|---|
| CSG-1 | 10.255.0.1/32 | 192.168.146.11/24 | eth2 10.0.13.2/30 (ASG-1), eth3 10.0.12.1/30 (CSG-2) |
| CSG-2 | 10.255.0.2/32 | 192.168.146.12/24 | eth2 10.0.24.2/30 (ASG-2), eth3 10.0.12.2/30 (CSG-1) |
| ASG-1 | 10.255.0.3/32 | 192.168.146.13/24 | eth1 10.0.13.1/30 (CSG-1), eth2 10.0.34.1/30 (ASG-2), eth3 10.0.35.1/30 (RSG-1), eth4 10.0.36.1/30 (RSG-2) |
| ASG-2 | 10.255.0.4/32 | 192.168.146.14/24 | eth1 10.0.24.1/30 (CSG-2), eth2 10.0.34.2/30 (ASG-1), eth3 10.0.45.1/30 (RSG-1), eth4 10.0.46.1/30 (RSG-2) |
| RSG-1 | 10.255.0.5/32 | 192.168.146.15/24 | eth1 10.0.35.2/30 (ASG-1), eth2 10.0.45.2/30 (ASG-2), eth3 10.0.56.1/30 (RSG-2) |
| RSG-2 | 10.255.0.6/32 | 192.168.146.16/24 | eth1 10.0.36.2/30 (ASG-1), eth2 10.0.46.2/30 (ASG-2), eth3 10.0.56.2/30 (RSG-1) |

All core links use MTU 8950. The nine links are 10.0.13, 10.0.12, 10.0.24, 10.0.34, 10.0.35, 10.0.36, 10.0.45, 10.0.46 and 10.0.56 (all /30).

How to run: open the node's console tab in MobaXterm, press Enter, and type the configuration below down to `commit`. Then `end` and `write memory`. In the step files, lines starting with `!` are remarks only; the video does not type them. The video also types `terminal length 0` after `enable` on each node so output does not pause; it is optional.

## CSG-1

Role CSG. Identity, OOB, loopback and core links go in one transaction. Nothing is active until `commit`.

```
enable
configure terminal
hostname CSG-1
interface eth0
 description OOB-DCN to Management Cloud (NETCONF/gNMI/SSH)
 ip address 192.168.146.11/24
 exit
interface lo
 ip address 10.255.0.1/32 secondary
 exit
interface eth2
 description SR core link to ASG-1 (eth1)
 ip address 10.0.13.2/30
 mtu 8950
 no shutdown
 exit
interface eth3
 description SR core link to CSG-2 (eth3)
 ip address 10.0.12.1/30
 mtu 8950
 no shutdown
 exit
```

Commit applies the transaction to the running configuration. `end` leaves configuration mode. `write memory` saves it so it survives a restart.

```
commit
end
write memory
```

Verify:

```
show ip interface brief
ping ip 10.0.13.1 source 10.0.13.2
ping ip 10.0.12.2 source 10.0.12.1
```

Expected `show ip interface brief`: eth0 192.168.146.11, eth2 10.0.13.2, eth3 10.0.12.1, lo 127.0.0.1, all Admin up and Link up; other ports unassigned.

Expected pings (seen on screen): each shows 7 packets transmitted, 7 received, 0% packet loss, replies with ttl=64:

- ping to 10.0.13.1 from 10.0.13.2 (rtt min/avg/max 1.229/2.770/6.046 ms)
- ping to 10.0.12.2 from 10.0.12.1 (rtt 1.975/4.088/7.996 ms)

Before configuring, the video runs `enable`, `terminal length 0` and `show running-config` to show the blank baseline: software version DEMO_VM-OcNOS-SP-PLUS-x86-7.0.0.262-GA, `hostname OcNOS`, bare interfaces, `lo` with 127.0.0.1/8.

## CSG-2

Role CSG. Identity, OOB, loopback and core links go in one transaction. Nothing is active until `commit`.

```
enable
configure terminal
hostname CSG-2
interface eth0
 description OOB-DCN to Management Cloud (NETCONF/gNMI/SSH)
 ip address 192.168.146.12/24
 exit
interface lo
 ip address 10.255.0.2/32 secondary
 exit
interface eth2
 description SR core link to ASG-2 (eth1)
 ip address 10.0.24.2/30
 mtu 8950
 no shutdown
 exit
interface eth3
 description SR core link to CSG-1 (eth3)
 ip address 10.0.12.2/30
 mtu 8950
 no shutdown
 exit
```

Commit applies the transaction to the running configuration. `end` leaves configuration mode. `write memory` saves it so it survives a restart.

```
commit
end
write memory
```

Verify:

```
show ip interface brief
ping ip 10.0.24.1 source 10.0.24.2
ping ip 10.0.12.1 source 10.0.12.2
```

Expected `show ip interface brief`: eth0 192.168.146.12, eth2 10.0.24.2, eth3 10.0.12.2, lo 127.0.0.1, all up and up.

The pings above are in the step file but are not shown in the video for this node. Expect replies once both ends of each link are configured.

On screen, `write memory` printed `Building configuration...` and `[OK]`.

## ASG-1

Role ASG. Identity, OOB, loopback and core links go in one transaction. Nothing is active until `commit`.

```
enable
configure terminal
hostname ASG-1
interface eth0
 description OOB-DCN to Management Cloud (NETCONF/gNMI/SSH)
 ip address 192.168.146.13/24
 exit
interface lo
 ip address 10.255.0.3/32 secondary
 exit
interface eth1
 description SR core link to CSG-1 (eth2)
 ip address 10.0.13.1/30
 mtu 8950
 no shutdown
 exit
interface eth2
 description SR core link to ASG-2 (eth2)
 ip address 10.0.34.1/30
 mtu 8950
 no shutdown
 exit
interface eth3
 description SR core link to RSG-1 (eth1)
 ip address 10.0.35.1/30
 mtu 8950
 no shutdown
 exit
interface eth4
 description SR core link to RSG-2 (eth1)
 ip address 10.0.36.1/30
 mtu 8950
 no shutdown
 exit
```

Commit applies the transaction to the running configuration. `end` leaves configuration mode. `write memory` saves it so it survives a restart.

```
commit
end
write memory
```

Verify:

```
show ip interface brief
ping ip 10.0.13.2 source 10.0.13.1
ping ip 10.0.34.2 source 10.0.34.1
ping ip 10.0.35.2 source 10.0.35.1
ping ip 10.0.36.2 source 10.0.36.1
```

Expected `show ip interface brief`: eth0 192.168.146.13, eth1 10.0.13.1, eth2 10.0.34.1, eth3 10.0.35.1, eth4 10.0.36.1, all up and up.

Expected pings (seen on screen): each shows 7 packets transmitted, 7 received, 0% packet loss, replies with ttl=64:

- ping to 10.0.34.2 from 10.0.34.1 (rtt 2.029/3.176/6.426 ms)
- ping to 10.0.35.2 from 10.0.35.1 (rtt 1.467/3.856/6.841 ms)
- ping to 10.0.36.2 from 10.0.36.1 (rtt 1.165/2.691/5.230 ms)

## ASG-2

Role ASG. Identity, OOB, loopback and core links go in one transaction. Nothing is active until `commit`.

```
enable
configure terminal
hostname ASG-2
interface eth0
 description OOB-DCN to Management Cloud (NETCONF/gNMI/SSH)
 ip address 192.168.146.14/24
 exit
interface lo
 ip address 10.255.0.4/32 secondary
 exit
interface eth1
 description SR core link to CSG-2 (eth2)
 ip address 10.0.24.1/30
 mtu 8950
 no shutdown
 exit
interface eth2
 description SR core link to ASG-1 (eth2)
 ip address 10.0.34.2/30
 mtu 8950
 no shutdown
 exit
interface eth3
 description SR core link to RSG-1 (eth2)
 ip address 10.0.45.1/30
 mtu 8950
 no shutdown
 exit
interface eth4
 description SR core link to RSG-2 (eth2)
 ip address 10.0.46.1/30
 mtu 8950
 no shutdown
 exit
```

Commit applies the transaction to the running configuration. `end` leaves configuration mode. `write memory` saves it so it survives a restart.

```
commit
end
write memory
```

Verify:

```
show ip interface brief
ping ip 10.0.24.2 source 10.0.24.1
ping ip 10.0.34.1 source 10.0.34.2
ping ip 10.0.45.2 source 10.0.45.1
ping ip 10.0.46.2 source 10.0.46.1
```

Expected `show ip interface brief`: eth0 192.168.146.14, eth1 10.0.24.1, eth2 10.0.34.2, eth3 10.0.45.1, eth4 10.0.46.1, all up and up.

Expected pings (seen on screen): each shows 7 packets transmitted, 7 received, 0% packet loss, replies with ttl=64:

- ping to 10.0.24.2 from 10.0.24.1 (rtt 1.195/2.764/6.434 ms)
- ping to 10.0.45.2 from 10.0.45.1 (rtt 1.263/2.857/6.385 ms)
- ping to 10.0.46.2 from 10.0.46.1 (rtt 1.070/2.810/6.104 ms)

## RSG-1

Role RSG. Identity, OOB, loopback and core links go in one transaction. Nothing is active until `commit`.

```
enable
configure terminal
hostname RSG-1
interface eth0
 description OOB-DCN to Management Cloud (NETCONF/gNMI/SSH)
 ip address 192.168.146.15/24
 exit
interface lo
 ip address 10.255.0.5/32 secondary
 exit
interface eth1
 description SR core link to ASG-1 (eth3)
 ip address 10.0.35.2/30
 mtu 8950
 no shutdown
 exit
interface eth2
 description SR core link to ASG-2 (eth3)
 ip address 10.0.45.2/30
 mtu 8950
 no shutdown
 exit
interface eth3
 description SR core link to RSG-2 (eth3)
 ip address 10.0.56.1/30
 mtu 8950
 no shutdown
 exit
```

Commit applies the transaction to the running configuration. `end` leaves configuration mode. `write memory` saves it so it survives a restart.

```
commit
end
write memory
```

Verify:

```
show ip interface brief
ping ip 10.0.35.1 source 10.0.35.2
ping ip 10.0.45.1 source 10.0.45.2
ping ip 10.0.56.2 source 10.0.56.1
```

Expected `show ip interface brief`: eth0 192.168.146.15, eth1 10.0.35.2, eth2 10.0.45.2, eth3 10.0.56.1, all up and up.

The pings above are in the step file but are not shown in the video for this node. Expect replies once both ends of each link are configured.

## RSG-2

Role RSG. Identity, OOB, loopback and core links go in one transaction. Nothing is active until `commit`.

```
enable
configure terminal
hostname RSG-2
interface eth0
 description OOB-DCN to Management Cloud (NETCONF/gNMI/SSH)
 ip address 192.168.146.16/24
 exit
interface lo
 ip address 10.255.0.6/32 secondary
 exit
interface eth1
 description SR core link to ASG-1 (eth4)
 ip address 10.0.36.2/30
 mtu 8950
 no shutdown
 exit
interface eth2
 description SR core link to ASG-2 (eth4)
 ip address 10.0.46.2/30
 mtu 8950
 no shutdown
 exit
interface eth3
 description SR core link to RSG-1 (eth3)
 ip address 10.0.56.2/30
 mtu 8950
 no shutdown
 exit
```

Commit applies the transaction to the running configuration. `end` leaves configuration mode. `write memory` saves it so it survives a restart.

```
commit
end
write memory
```

Verify:

```
show ip interface brief
ping ip 10.0.36.1 source 10.0.36.2
ping ip 10.0.46.1 source 10.0.46.2
ping ip 10.0.56.1 source 10.0.56.2
```

Expected `show ip interface brief`: eth0 192.168.146.16, eth1 10.0.36.2, eth2 10.0.46.2, eth3 10.0.56.2, all up and up.

The pings above are in the step file but are not shown in the video for this node. Expect replies once both ends of each link are configured.

On screen, the console timed out before this node (`Vty connection is timed out.`). Log in again as `ocnos`, then type `enable` and `terminal length 0`. At commit, a kernel line `e1000 0000:00:05.0 eth2: Reset adapter` appeared; the following commands worked normally.

## Checks in the step files that are not shown in the video

The step files also list `show interface ethN` for each core port (expect `mtu 8950` and the flag RUNNING). The video does not type these; run them yourself to confirm the MTU. Pings from CSG-2, RSG-1 and RSG-2 are also not in the video, and the RSG-1 to RSG-2 link (10.0.56.0/30) is not pinged anywhere in it.

## Troubleshooting from this build

- MTU must be 8950, not 9000 or 9100. The EVE-NG bridge is 9000 and IS-IS pads hellos to the interface MTU, so a larger value makes IS-IS adjacencies fail silently in Lab 2.
- The loopback address needs `secondary`. `lo` already holds 127.0.0.1/8 as its primary address; without the keyword the address is rejected.
- `commit` is not `write memory`. Commit updates the running configuration only. Without `write memory` the node returns after a restart without this work.
- If you make a mistake before `commit`, use `abort transaction` to discard it. If `commit` reports an error, the whole transaction is rejected: fix the line and commit again.
- An interface can be Admin up and Link up yet have no carrier (no RUNNING flag in `show interface`, no connected route). The manual's fix is `shutdown`, `commit`, `no shutdown`, `commit` on that interface. This did not occur in the video.
- Ping only after both ends of a link are configured, otherwise it fails. Use `ping ip <far end> source <own end>`.
- A ping to another router's loopback fails at this stage because no routing protocol exists. That is the expected result; IS-IS in Lab 2 changes it.
- A console tab can time out (`Vty connection is timed out.`). Log in again as `ocnos`, then `enable` and `terminal length 0`.
- Do not configure a routed dot1q sub-interface on this OcNOS image; it does not demultiplex tagged frames. It does not arise in this lab.
