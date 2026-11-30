# Lab 2 command pack - IS-IS Level-2 on the Core

Prerequisite: Lab Day 1 is complete. Every router has its core /30 links addressed (MTU 8950), the loopback 10.255.0.x/32 set as a secondary address on lo, and no routing protocol.

Final state: IS-IS instance 1, Level-2 only, area 49.0001, wide metrics and dynamic hostname on all six routers. Every core link and the loopback run IS-IS, links are point-to-point with the metrics below, and the configuration is committed and saved.

Scripts: `D:\5G_IPRAN_SR_MPLS_Lab\build-steps\step02-isis\<NODE>.txt`. Configure in this order: CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2. An adjacency forms only when both ends are configured, so counts grow down the list.

## Per-node values

| Node | Loopback | NET | Interface = wide metric | Ping target |
|---|---|---|---|---|
| CSG-1 | 10.255.0.1 | 49.0001.0000.0000.0001.00 | eth2=100, eth3=500 | 10.255.0.4 (script; not visible in the capture) |
| CSG-2 | 10.255.0.2 | 49.0001.0000.0000.0002.00 | eth2=100, eth3=500 | 10.255.0.3 (script; not visible in the capture) |
| ASG-1 | 10.255.0.3 | 49.0001.0000.0000.0003.00 | eth1=100, eth2=100, eth3=100, eth4=200 | 10.255.0.2 |
| ASG-2 | 10.255.0.4 | 49.0001.0000.0000.0004.00 | eth1=100, eth2=100, eth3=200, eth4=100 | 10.255.0.1 |
| RSG-1 | 10.255.0.5 | 49.0001.0000.0000.0005.00 | eth1=100, eth2=200, eth3=100 | 10.255.0.1 |
| RSG-2 | 10.255.0.6 | 49.0001.0000.0000.0006.00 | eth1=200, eth2=100, eth3=100 | 10.255.0.1 |

Link map used by the metrics: ASG-1 eth1 to CSG-1 eth2 (100), CSG-1 eth3 to CSG-2 eth3 (500), ASG-2 eth1 to CSG-2 eth2 (100), ASG-1 eth2 to ASG-2 eth2 (100), ASG-1 eth3 to RSG-1 eth1 (100), ASG-1 eth4 to RSG-2 eth1 (200), ASG-2 eth3 to RSG-1 eth2 (200), ASG-2 eth4 to RSG-2 eth2 (100), RSG-1 eth3 to RSG-2 eth3 (100).

## All nodes: configuration (same shape, per-node values from the table)

On the capture, `terminal length 0` is typed after `enable` on CSG-2, ASG-1, ASG-2, RSG-1 and RSG-2. It is not in the script files. It only turns off paging and is optional.

Enter privileged mode and the candidate configuration:

```
enable
terminal length 0
configure terminal
```

Create the IS-IS instance. Level-2 only gives one flat SPF area, wide metrics allow 100 to 500, dynamic-hostname shows names in the topology:

```
router isis 1
 is-type level-2-only
 net 49.0001.0000.0000.000<n>.00
 metric-style wide
 dynamic-hostname
 exit
```

Advertise the loopback. Without this line no other router can reach this router's loopback:

```
interface lo
 ip router isis 1
 exit
```

Repeat this block for every core interface of the node, using the metric from the table:

```
interface eth<x>
 ip router isis 1
 isis network point-to-point
 isis wide-metric <metric>
 exit
```

Commit applies the whole candidate configuration at once, then leave configuration mode and save so it survives a reload:

```
commit
end
write memory
```

On the capture the commit, end and write memory lines scroll below the bottom edge of the window, so their output is not visible.

### Worked example: CSG-1

```
enable
configure terminal
router isis 1
 is-type level-2-only
 net 49.0001.0000.0000.0001.00
 metric-style wide
 dynamic-hostname
 exit
interface lo
 ip router isis 1
 exit
interface eth2
 ip router isis 1
 isis network point-to-point
 isis wide-metric 100
 exit
interface eth3
 ip router isis 1
 isis network point-to-point
 isis wide-metric 500
 exit
commit
end
write memory
```

### Worked example: ASG-1 (four links)

Only the NET and the interface blocks differ:

```
router isis 1
 is-type level-2-only
 net 49.0001.0000.0000.0003.00
 metric-style wide
 dynamic-hostname
 exit
interface lo
 ip router isis 1
 exit
interface eth1
 ip router isis 1
 isis network point-to-point
 isis wide-metric 100
 exit
interface eth2
 ip router isis 1
 isis network point-to-point
 isis wide-metric 100
 exit
interface eth3
 ip router isis 1
 isis network point-to-point
 isis wide-metric 100
 exit
interface eth4
 ip router isis 1
 isis network point-to-point
 isis wide-metric 200
 exit
commit
end
write memory
```

## All nodes: verification

Run these on each router after commit. There is no `show isis neighbor` on this build; adjacencies are read from the first two commands.

```
show isis interface
show isis topology
show ip route isis
ping ip <far loopback> source <own loopback>
```

Expected results, taken from the capture. The circuit lines read `Circuit Type: level-1-2` with only `Level-2 Metric: 10/<metric>` lines; that is how this build displays them.

## CSG-1 verification (first router, no neighbour yet)

Remark: nothing else is configured, so there is nothing to learn.

```
show isis interface
show isis topology
show ip route isis
```

- eth2 `Level-2 Metric: 10/100`, eth3 `10/500`, lo `10.255.0.1/32` `10/10`. All show 0 adjacencies.
- Topology lists only `CSG-1 --`.
- The ping is in the script but its output is not visible in the capture.

## CSG-2 verification

```
show isis interface
show isis topology
show ip route isis
```

- eth3 (10.0.12.2/30) `10/500`, `Number of active level-2 adjacencies: 1`. This is the first adjacency in the lab. eth2 `10/100`, 0 adjacencies.
- Topology: `CSG-1 500 CSG-1 eth3`, `CSG-2 --`.
- Route: `i L2 10.0.13.0/30 [115/600] via 10.0.12.1, eth3`.
- The ping is in the script but its output is not visible in the capture.

## ASG-1 verification

```
show isis interface
show isis topology
show ip route isis
ping ip 10.255.0.2 source 10.255.0.3
```

- eth4 (10.0.36.1/30) `10/200`, 0 adjacencies (RSG-2 not yet configured).
- Topology: `CSG-1 100 CSG-1 eth1`, `CSG-2 600 CSG-1 eth1`, `ASG-1 --`.
- Routes: `10.0.12.0/30 [115/600] via 10.0.13.2, eth1`; `10.0.24.0/30 [115/700]`; `10.255.0.1/32 [115/110]`; `10.255.0.2/32 [115/610] via 10.0.13.2, eth1`.
- Ping: replies from 10.255.0.2, `ttl=63`, 14.0 ms, 5.25 ms, 7.15 ms (first three replies visible; the capture stops showing them before the ping ends).

## ASG-2 verification

```
show isis interface
show isis topology
show ip route isis
ping ip 10.255.0.1 source 10.255.0.4
```

- Topology: `CSG-1 200` via ASG-1 eth2, `CSG-2 100` via CSG-2 eth1, `ASG-1 100` via eth2, `ASG-2 --`.
- Routes: `10.0.12.0/30 [115/600] via 10.0.24.2, eth1`; `10.0.13.0/30 [115/200] via 10.0.34.1, eth2`; `10.255.0.1/32 [115/210] via 10.0.34.1`; `10.255.0.2/32 [115/110] via 10.0.24.2, eth1`; `10.255.0.3/32 [115/110] via 10.0.34.1, eth2`.
- Ping: replies from 10.255.0.1, `ttl=63`, 8.38 ms, 6.72 ms, 5.45 ms.

## RSG-1 verification

```
show isis interface
show isis topology
show ip route isis
ping ip 10.255.0.1 source 10.255.0.5
```

- eth2 (10.0.45.2/30) `10/200`, 1 adjacency. eth3 (10.0.56.1/30) `10/100`, 0 adjacencies (RSG-2 not yet configured).
- Topology: `CSG-1 200` via ASG-1 eth1; `CSG-2 300` via ASG-2 eth2 and ASG-1 eth1; `ASG-1 100` via eth1; `ASG-2 200` via ASG-2 eth2 and ASG-1 eth1; `RSG-1 --`.
- Routes: `10.255.0.1/32 [115/210] via 10.0.35.1, eth1`; `10.255.0.2/32 [115/310]` via 10.0.35.1 eth1 and 10.0.45.1 eth2; `10.255.0.3/32 [115/110]`; `10.255.0.4/32 [115/210]` with two next hops.
- Ping: replies from 10.255.0.1, `ttl=63`, 7.19 ms, 4.13 ms, 5.84 ms.

## RSG-2 login and verification

Remark: on the capture the RSG-2 session printed "Vty connection is timed out." Log in again as `ocnos`, then continue with `enable` and the configuration block above.

```
show isis interface
show isis topology
show ip route isis
ping ip 10.255.0.1 source 10.255.0.6
```

- eth2 (10.0.46.2/30) `10/100`, 1 adjacency. eth3 (10.0.56.2/30) `10/100`, 1 adjacency.
- Topology: `CSG-1 300` via ASG-1 eth1, ASG-2 eth2 and RSG-1 eth3 (three next hops); `CSG-2 200` via ASG-2 eth2; `ASG-1 200` via ASG-1 eth1. The remaining rows are cut off at the bottom of the capture.
- Routes: `10.0.12.0/30 [115/700] via 10.0.46.1, eth2`; `10.0.13.0/30 [115/300]` with three next hops; `10.255.0.1/32 [115/310]` with three next hops; `10.255.0.2/32 [115/210] via 10.0.46.1`; `10.255.0.3/32 [115/210]` with three next hops; `10.255.0.4/32 [115/110] via 10.0.46.1, eth2`; `10.255.0.5/32 [115/110] via 10.0.56.1, eth3`.
- Ping: replies from 10.255.0.1, `ttl=62`, 21.0 ms, 4.32 ms, 16.8 ms, 3.29 ms, 6.43 ms. The capture ends while the ping is still running, so no packet-loss summary is shown.

## What this capture does not show

- Five adjacencies on every router and a full set of loopback pings with 0% loss are not visible in the capture. Check them on your own lab: after all six routers are configured, ping a non-adjacent loopback from each router.
- The pings from CSG-1 and CSG-2 are in the scripts but their output is not visible.

## Troubleshooting from this build

- There is no `show isis neighbor` on this build. The word is parsed as a routing-area tag and the command reports `% Incomplete command`. Read adjacencies from `show isis interface` and `show isis topology`.
- Use `isis wide-metric`, not `isis metric`. The narrow form is accepted and then caps at 63, so 500 does not apply. It must be paired with `metric-style wide` on the instance.
- `ip router isis 1` on `lo` is required. Without it, adjacencies still form and remote loopbacks are still learned, but this router's loopback is missing, so pings fail in one direction.
- Leave the core MTU at 8950 from Day 1. The EVE-NG bridges are 9000 and IS-IS pads its hellos to the interface MTU, so a larger value breaks every adjacency without an error message.
- `commit` is not `write memory`. Commit makes the configuration live; only `write memory` keeps it after a reload.
- An adjacency comes up only when both ends are configured. Seeing 0 adjacencies on the first routers is expected.
- Configuration commands are rejected from the exec prompt. Type `enable` first.
- Each system ID must be unique. A duplicate NET breaks adjacency in an odd way.
- If a console session times out, as RSG-2 did in the capture, log in again before typing.
