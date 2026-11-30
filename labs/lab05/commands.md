# Lab 5 Command Pack - Flexible Algorithm

Series: 5G IPRAN SR-MPLS Lab Build, lab 5 of 12. Platform: OcNOS on CSG-1, CSG-2, ASG-1, ASG-2, RSG-1 and RSG-2.

## Prerequisite

Labs 1 to 4 are complete on all six routers: IS-IS level-2 adjacencies are up, Segment Routing is enabled with SRGB 16000-23999 and prefix-SID index 1 to 6 on the loopbacks (10.255.0.1 to 10.255.0.6), and TI-LFA is configured under IS-IS. No admin-group, flex-algo or link delay configuration exists yet. On CSG-1 the baseline `show running-config` shows `global block 16000 23999`, `prefix-sid index 1`, `fast-reroute ti-lfa level-2 proto ipv4`, `isis wide-metric 100` on eth2 and `isis wide-metric 500` on eth3.

## Order of work

CSG-1, then CSG-2, ASG-1, ASG-2, RSG-1, RSG-2. On each router send the configuration in two commits, then verify. The per-node script files are `build-steps/step05-flexalgo/<NODE>.txt`.

## What changes from router to router

| Node | Loopback | algo 128 index | algo 129 index | Link attributes (delay in microseconds, colour) |
|---|---|---|---|---|
| CSG-1 | 10.255.0.1 | 101 | 201 | eth2 1000 GREEN, eth3 5000 BLUE |
| CSG-2 | 10.255.0.2 | 102 | 202 | eth2 1000 GREEN, eth3 5000 BLUE |
| ASG-1 | 10.255.0.3 | 103 | 203 | eth1 1000 GREEN, eth2 2000 GREEN, eth3 1000 GREEN, eth4 8000 BLUE |
| ASG-2 | 10.255.0.4 | 104 | 204 | eth1 1000 GREEN, eth2 2000 GREEN, eth3 8000 BLUE, eth4 1000 GREEN |
| RSG-1 | 10.255.0.5 | 105 | 205 | eth1 1000 GREEN, eth2 8000 BLUE, eth3 2000 GREEN |
| RSG-2 | 10.255.0.6 | 106 | 206 | eth1 8000 BLUE, eth2 1000 GREEN, eth3 2000 GREEN |

Which neighbour each interface faces:

| Node | eth1 | eth2 | eth3 | eth4 |
|---|---|---|---|---|
| CSG-1 | not used | ASG-1 | CSG-2 | not used |
| CSG-2 | not used | ASG-2 | CSG-1 | not used |
| ASG-1 | CSG-1 | ASG-2 | RSG-1 | RSG-2 |
| ASG-2 | CSG-2 | ASG-1 | RSG-1 | RSG-2 |
| RSG-1 | ASG-1 | ASG-2 | RSG-2 | not used |
| RSG-2 | ASG-1 | ASG-2 | RSG-1 | not used |

## All six routers: common configuration

Typed identically on every router. Optional first step seen on the recording: `terminal length 0`, so long output does not page.

```
terminal length 0
enable
configure terminal
```

Commit 1 of 2. The admin-groups must exist in the running configuration before the flex-algo block and the interfaces refer to them by name, so this commit goes alone. The bit numbers must be identical on every router.

```
admin-group GREEN 1
admin-group BLUE 2
commit
```

Commit 2 of 2, first part. Advertise flex-algo capability, send link attributes per application (ASLA), and define the two algorithms. Each algorithm has its own `ti-lfa`.

```
router isis 1
 capability flex-algo routing
 asla all-apps advertise
 flex-algo 128
  calculation-type spf
  metric-type link-delay
  priority 128
  ti-lfa
  exit
 flex-algo 129
  calculation-type spf
  metric-type igp-metric
  affinity-ag-exclude-any BLUE
  priority 129
  ti-lfa
  exit
 exit
```

Algorithm 128 runs SPF over link delay. Algorithm 129 keeps the IGP metric and removes every link coloured BLUE from its topology.

## Per-node values (second part of commit 2, then commit, save)

Each block below adds the two extra prefix-SIDs on the loopback, then the delay and colour of every core link. `<idx128>` and `<idx129>` come from the table above; the full blocks follow. Sent as the end of commit 2, followed by `commit`, `end` and `write memory`.

### CSG-1

```
interface lo
 prefix-sid algorithm-num 128 index 101
 prefix-sid algorithm-num 129 index 201
 exit
! eth2 -> ASG-1  delay 1000us GREEN
interface eth2
 isis te-minimum-delay 1000
 isis te-maximum-delay 1000
 isis admin-group flex-algo GREEN
 exit
! eth3 -> CSG-2  delay 5000us BLUE
interface eth3
 isis te-minimum-delay 5000
 isis te-maximum-delay 5000
 isis admin-group flex-algo BLUE
 exit
```

### CSG-2

```
interface lo
 prefix-sid algorithm-num 128 index 102
 prefix-sid algorithm-num 129 index 202
 exit
! eth2 -> ASG-2  delay 1000us GREEN
interface eth2
 isis te-minimum-delay 1000
 isis te-maximum-delay 1000
 isis admin-group flex-algo GREEN
 exit
! eth3 -> CSG-1  delay 5000us BLUE
interface eth3
 isis te-minimum-delay 5000
 isis te-maximum-delay 5000
 isis admin-group flex-algo BLUE
 exit
```

### ASG-1

```
interface lo
 prefix-sid algorithm-num 128 index 103
 prefix-sid algorithm-num 129 index 203
 exit
! eth1 -> CSG-1  delay 1000us GREEN
interface eth1
 isis te-minimum-delay 1000
 isis te-maximum-delay 1000
 isis admin-group flex-algo GREEN
 exit
! eth2 -> ASG-2  delay 2000us GREEN
interface eth2
 isis te-minimum-delay 2000
 isis te-maximum-delay 2000
 isis admin-group flex-algo GREEN
 exit
! eth3 -> RSG-1  delay 1000us GREEN
interface eth3
 isis te-minimum-delay 1000
 isis te-maximum-delay 1000
 isis admin-group flex-algo GREEN
 exit
! eth4 -> RSG-2  delay 8000us BLUE
interface eth4
 isis te-minimum-delay 8000
 isis te-maximum-delay 8000
 isis admin-group flex-algo BLUE
 exit
```

### ASG-2

```
interface lo
 prefix-sid algorithm-num 128 index 104
 prefix-sid algorithm-num 129 index 204
 exit
! eth1 -> CSG-2  delay 1000us GREEN
interface eth1
 isis te-minimum-delay 1000
 isis te-maximum-delay 1000
 isis admin-group flex-algo GREEN
 exit
! eth2 -> ASG-1  delay 2000us GREEN
interface eth2
 isis te-minimum-delay 2000
 isis te-maximum-delay 2000
 isis admin-group flex-algo GREEN
 exit
! eth3 -> RSG-1  delay 8000us BLUE
interface eth3
 isis te-minimum-delay 8000
 isis te-maximum-delay 8000
 isis admin-group flex-algo BLUE
 exit
! eth4 -> RSG-2  delay 1000us GREEN
interface eth4
 isis te-minimum-delay 1000
 isis te-maximum-delay 1000
 isis admin-group flex-algo GREEN
 exit
```

### RSG-1

```
interface lo
 prefix-sid algorithm-num 128 index 105
 prefix-sid algorithm-num 129 index 205
 exit
! eth1 -> ASG-1  delay 1000us GREEN
interface eth1
 isis te-minimum-delay 1000
 isis te-maximum-delay 1000
 isis admin-group flex-algo GREEN
 exit
! eth2 -> ASG-2  delay 8000us BLUE
interface eth2
 isis te-minimum-delay 8000
 isis te-maximum-delay 8000
 isis admin-group flex-algo BLUE
 exit
! eth3 -> RSG-2  delay 2000us GREEN
interface eth3
 isis te-minimum-delay 2000
 isis te-maximum-delay 2000
 isis admin-group flex-algo GREEN
 exit
```

### RSG-2

```
interface lo
 prefix-sid algorithm-num 128 index 106
 prefix-sid algorithm-num 129 index 206
 exit
! eth1 -> ASG-1  delay 8000us BLUE
interface eth1
 isis te-minimum-delay 8000
 isis te-maximum-delay 8000
 isis admin-group flex-algo BLUE
 exit
! eth2 -> ASG-2  delay 1000us GREEN
interface eth2
 isis te-minimum-delay 1000
 isis te-maximum-delay 1000
 isis admin-group flex-algo GREEN
 exit
! eth3 -> RSG-1  delay 2000us GREEN
interface eth3
 isis te-minimum-delay 2000
 isis te-maximum-delay 2000
 isis admin-group flex-algo GREEN
 exit
```

### Close and save (all six routers)

Commit 2 applies the algorithms, the SIDs and the link attributes together. `write memory` then saves to startup-config.

```
commit
end
write memory
```

Expected on every router: `Building configuration...` then `[OK]`.

## Verification (all six routers)

```
show isis flex-algo control
show isis segment-routing label detail
show mpls ftn-table
```

Expected, as seen on screen:

| Command | Expected result |
|---|---|
| show isis flex-algo control | ISIS Instance 1. Flex-Algo ASLA advertising: On. ASLA All-Applications advertising: On. Flex-Algo Routing Capability: Yes. Flex-Algo CSPF Capability: Yes. Admin Group mapping received is non-zero (7 on CSG-1, 3 on the other routers read in the capture), Extended Admin Group mapping received: 1. Readvertise Capability: No and the Adjacency-SID, QoS-Policy and BGP-LS lines reading No are normal output. |
| show isis segment-routing label detail on CSG-1 | 10.255.0.1/32 listed three times: Algo-Num 0 In-Label 16001, Algo-Num 128 In-Label 16101, Algo-Num 129 In-Label 16201. Other routers' 128 and 129 rows are not present yet. |
| show isis segment-routing label detail on CSG-2 | 10.255.0.2: Algo 128 16102, Algo 129 16202. 10.255.0.1 Algo 128 16101 is listed with out label 3 on eth3, next hop 10.0.12.1. |
| show isis segment-routing label detail on ASG-1 | 10.255.0.3: Algo 128 16103, Algo 129 16203. Algo 128 and 129 labels of CSG-1 (16101, 16201) and Algo 128 of CSG-2 (16102) via eth1. |
| show isis segment-routing label detail on ASG-2 | 10.255.0.4: Algo 128 16104, Algo 129 16204. Algo 128 rows 16102 via eth1, 16101 and 16103 via eth2, and matching Algo 129 rows. |
| show isis segment-routing label detail on RSG-1 | 10.255.0.5: Algo 128 16105, Algo 129 16205. Algo 128 rows for 16103, 16102, 16101 and 16104 via eth1, next hop 10.0.35.1. |
| show isis segment-routing label detail on RSG-2 | 10.255.0.6: Algo 128 16106, Algo 129 16206, plus Algo 128 and 129 rows for all five other nodes. Every node now advertises three labels. |
| show mpls ftn-table | Entries with Owner: ISIS-SR-FA are the flex-algo entries. The screen shows only the end of this long output. |

FTN entries visible on screen, for reference:

- RSG-1: FEC 10.255.0.4/32, Owner ISIS-SR-FA, Algorithm-Number 128, out interface eth2, out label 3, next hop 10.0.45.1. Algorithm-Number 0 entries via eth1 and eth3 are also shown.
- RSG-2: algorithm 129 FEC 10.255.0.3 out eth2 label 16203, next hop 10.0.46.1. Algorithm 128 and 129 FEC 10.255.0.4 both out eth2 with label 3. Algorithm 128 and 129 FEC 10.255.0.5 both out eth3 with label 3, next hop 10.0.56.1, with backups via eth2 label 16105.

Note on the comparison of paths: the manual expects algorithm 128 and 129 to leave by different interfaces for some destinations. In the visible output of this capture, the RSG-2 entries for 10.255.0.4 and 10.255.0.5 show both algorithms on the same interface, and no frame compares the paths from CSG-1 to RSG-2. Check the FTN entries on your own lab before treating this as proven.

## Final state

All six routers carry admin-groups GREEN (1) and BLUE (2), flex-algo 128 (link delay, priority 128, ti-lfa) and flex-algo 129 (IGP metric, exclude BLUE, priority 129, ti-lfa), prefix-SID indexes 101-106 and 201-206 on the loopbacks, and delay and colour on all nine core links. The configuration is saved with `write memory`.

## Troubleshooting from this build

- Send the admin-groups in their own commit first. `affinity-ag-exclude-any BLUE` and `isis admin-group flex-algo GREEN` refer to names that must already exist. Merging the two commits makes the second one fail.
- The bit numbers (GREEN 1, BLUE 2) must be the same on every router. The bit is what is flooded, the name is local, so a mismatch gives different topologies and no error.
- Do not skip `asla all-apps advertise`. Without it flex-algo may use the wrong link attributes and pick the same path as algorithm 0.
- Delay is in microseconds. Milliseconds give paths that look arbitrary.
- Give each algorithm its own `ti-lfa`, otherwise a failure falls back to the algorithm 0 path without any warning.
- A destination reachable only over BLUE links is unreachable on algorithm 129. That is the constraint working.
- On this OcNOS image use `show isis flex-algo control` and `show isis segment-routing label detail`. The manual reports that `show isis flex-algo`, `all status`, `128 status` and `129 status` are incomplete, and `show isis ip route algorithm 128` returns nothing.
- A kernel `clocksource` message may print in the middle of a typed line on a router console, as it did on ASG-2. The configuration was still accepted and the commit succeeded.
- Other routers' 128 and 129 labels appear only as their configuration is completed, so early routers show fewer rows. Only the last router, RSG-2, lists all six nodes.
