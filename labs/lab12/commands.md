# Lab 12 Command Pack - End-to-end validation

Series: 5G IPRAN SR-MPLS Lab Build, day 12 of 12. Step files: D:\5G_IPRAN_SR_MPLS_Lab\build-steps\step12-validate\ (six router files, four endpoint files). Nothing is configured today: every command is a read or a ping, so there is no commit and no write memory in this pack.

## Prerequisite

Lab Day 11 complete. All twelve nodes are booted and have console tabs. The six OcNOS routers (CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2) have IS-IS, SR-MPLS, iBGP VPNv4 and EVPN, VRFs, the Option-A handoff, the UPF eBGP sessions and telemetry from the earlier labs. The NMS runs the exporter, Prometheus and the NETCONF test script.

## Final state

- Routers: unchanged. The reads show five of six iBGP sessions up; the CSG-2 to RSG-1 session is in Connect.
- Service tests: eight PASS, four FAIL (E-LAN, E-Line, gNB-2 SYNC, gNB-2 OAM).
- Management plane: ipran_up is 1 for six routers, sum(ipran_up) is 6, NETCONF OK for six routers with ipi-models=267.

## Router preparation (every router)

The video types these first on each router. They are not in the step files. They stop the output from paging and wrapping.

```
enable
terminal length 0
terminal width 511
```

CSG-1 also shows a full `show running-config` scroll at the start of the capture. It is not in the step file and is optional.

## CSG-1 and CSG-2 (same reads)

Bottom-up order, so a fault low in the stack explains what is above it. IS-IS first: every other router should be listed.

```
show isis topology
show isis segment-routing state
show mpls forwarding-table
```

Expected: five routers listed; `SRGB Start: 16000, SRGB Range: 8000` and `Operational state: enabled`; node labels such as 16102, 16202, 16002 for 10.255.0.2/32, backup entries (b) with labels such as 2201 and 2202, and Algo-Num 128, 129 and 0 entries (seen on CSG-1).

The overlay. Four PEs in a full mesh should each show three Established sessions.

```
show ip bgp vpnv4 all summary
```

CSG-1 expected: neighbors 10.255.0.2 (2 prefixes), 10.255.0.5 (6) and 10.255.0.6 (3), "Total number of Established sessions 3". CSG-2 expected on this build: 10.255.0.1 up with 3 prefixes, 10.255.0.5 in Connect with Up/Down never and no messages, 10.255.0.6 up with 3, "Total number of Established sessions 2".

The services, per VRF. A VRF holding only its own connected routes has heard from nobody.

```
show ip route vrf 5G-N3
show ip route vrf 5G-OM
show ip route vrf 5G-SYNC
```

CSG-1 expected: 5G-N3 has 10.5.5.5/32 and 10.30.255.1/32 via 10.255.0.5; 5G-OM has 10.21.255.1/32 and 10.50.0.0/29 via 10.255.0.5; 5G-SYNC has 10.23.2.0/29 via 10.255.0.2 and 10.23.255.1/32 via 10.255.0.5. CSG-2 expected: 5G-OM has only 10.21.1.0/29 via 10.255.0.1; 5G-SYNC has 10.23.1.0/29 via 10.255.0.1 and the connected 10.23.2.0/29 on eth10, with no 10.23.255.1/32.

EVPN. The command name matters: `show evpn mac all` does not exist on this image.

```
show evpn mpls
```

Expected: CSG-1 lists VPN-ID 100 DC-5GC with "Total number of entries are 3"; CSG-2 shows "Total number of entries are 2".

The management plane from lab 11. The filter has two terms because the port line does not contain the word telemetry.

```
show running-config | include telemetry|port 9339
```

Expected five lines: feature streaming-telemetry, port 9339, telemetry maximum-subscribe-paths 100, telemetry minimum-sample-interval 10, telemetry cpu-monitor enable.

## ASG-1 and ASG-2 (transit routers)

The ASGs are pure P routers: no BGP, no VRFs.

```
show isis topology
show isis segment-routing state
show mpls forwarding-table
show running-config | include router bgp
show running-config | include telemetry|port 9339
```

Expected: ASG-1 IS-IS metrics CSG-1 100, CSG-2 200, ASG-2 100, RSG-1 100, RSG-2 200. ASG-2: CSG-1 200, CSG-2 100, ASG-1 100, RSG-1 200, RSG-2 100. SR enabled on both. The `router bgp` filter prints nothing. The telemetry filter prints the five lines.

## RSG-1 and RSG-2 (same reads as the CSGs)

Same commands as CSG-1 and CSG-2: the three underlay reads, `show ip bgp vpnv4 all summary`, the three VRF reads, `show evpn mpls`, and the telemetry filter.

RSG-1 expected: 10.255.0.1 up with 3 prefixes, 10.255.0.2 in Connect with 0 messages, 10.255.0.6 up with 12; "Established sessions 2". Per-VRF sections: 5G-N3 neighbor 10.30.1.2 (AS 65200, 2 prefixes); INET-N6 neighbors 10.0.57.2 (CORE-1, 6), 10.0.58.2 (CORE-2, 6), 10.60.1.2 (UPF-5GC, 1). VRFs: 5G-OM has 10.21.1.0/29 via 10.255.0.1, 10.21.255.1/32 on loopback2 and 10.50.0.0/29 on eth7; 5G-SYNC has 10.23.1.0/29 via 10.255.0.1 and 10.23.255.1/32 on loopback1. EVPN: 2 entries.

RSG-2 expected: 10.255.0.1 (1 prefix), 10.255.0.2 (1), 10.255.0.5 (13); 3 Established. 5G-N3 present. `% IP routing table 5G-OM does not exist`, `% IP routing table 5G-SYNC does not exist` and `% Evpn mpls is not Enabled !`.

On the video, RSG-1 and RSG-2 show telemetry configuration commands (commit, write memory) in the scrollback for a few seconds after the tab switch. They are not part of this step.

## UPF-5GC (Linux)

All four eBGP sessions, then the N6 and N3 pings. Each ping line prints PASS or FAIL from its echo.

```
vtysh -c 'show bgp summary' | head -14
ping -c3 -W2 203.0.113.1 && echo N6-CORE1-PASS || echo N6-CORE1-FAIL
ping -c3 -W2 203.0.113.2 && echo N6-CORE2-PASS || echo N6-CORE2-FAIL
ping -c3 -W2 10.20.1.2 && echo N3-TO-GNB1-PASS || echo N3-TO-GNB1-FAIL
```

Expected: local AS 65200, four neighbors 10.30.1.1 (3 prefixes), 10.30.2.1 (4), 10.60.1.1 (11), 10.60.2.1 (11) in AS 65000, all up about 6h50. Pings: N6-CORE1-PASS (3 of 3, avg 15.495 ms), N6-CORE2-PASS (3 of 3, avg 13.909 ms), N3-TO-GNB1-PASS (3 of 3, avg 11.297 ms).

## gNB-1 (Linux)

```
ping -c3 -W2 10.30.255.1 && echo N3-ANCHOR-PASS || echo N3-ANCHOR-FAIL
ping -c3 -W2 10.5.5.5 && echo N3-5GC-PASS || echo N3-5GC-FAIL
ping -c3 -W2 10.23.255.1 && echo SYNC-PASS || echo SYNC-FAIL
```

There is no traceroute on these images, so this loop walks the TTL by hand. Each probe is capped one hop further than the last.

```
for h in 1 2 3 4; do printf 'hop %s  ' $h; ping -c1 -W2 -t $h 10.30.255.1 2>&1 | grep -oE 'rom [0-9.]+' | grep -oE '[0-9][0-9.]+' | head -1; done
```

The EVPN services, run so the limit is seen and not just described.

```
ping -c2 -W2 10.100.0.12 && echo ELAN-PASS || echo ELAN-FAIL
ping -c2 -W2 10.200.0.2 && echo ELINE-PASS || echo ELINE-FAIL
```

Expected: N3-ANCHOR-PASS (avg 12.537 ms), N3-5GC-PASS (avg 14.937 ms), SYNC-PASS (avg 11.571 ms), ELAN-FAIL and ELINE-FAIL (2 packets sent, 100% loss). The hop sweep prints hop 1 blank and 10.30.255.1 for hops 2, 3 and 4 (first pass of the video).

## gNB-2 (Linux)

```
ping -c3 -W2 10.30.255.1 && echo N3-ANCHOR-PASS || echo N3-ANCHOR-FAIL
ping -c3 -W2 10.23.255.1 && echo SYNC-PASS || echo SYNC-FAIL
ip route get 10.23.255.1
for h in 1 2 3 4; do printf 'hop %s  ' $h; ping -c1 -W2 -t $h 10.23.255.1 2>&1 | grep -oE 'rom [0-9.]+' | grep -oE '[0-9][0-9.]+' | head -1; done
```

`ip route get` rules the host out: the route exists. Expected: N3-ANCHOR-PASS (avg 12.116 ms); SYNC-FAIL with `From 10.23.2.1 icmp_seq=1..3 Destination Net Unreachable`, 3 transmitted, 0 received, +3 errors; `ip route get` prints `10.23.255.1 via 10.23.2.1 dev eth4 src 10.23.2.2`. The hop-sweep output for gNB-2 is typed but not displayed in the video.

## NMS (Linux)

OAM to both radio sites, then the lab 11 management checks.

```
ping -c3 -W2 10.21.1.2 && echo OAM-GNB1-PASS || echo OAM-GNB1-FAIL
ping -c3 -W2 10.21.2.2 && echo OAM-GNB2-PASS || echo OAM-GNB2-FAIL
curl -s localhost:9273/metrics | grep ipran_up
curl -s -G localhost:9090/api/v1/query --data-urlencode 'query=sum(ipran_up)' | jq -r '.data.result[0].value[1]'
python3 /opt/netconf_test.py
```

Expected: OAM-GNB1-PASS (avg 12.644 ms); OAM-GNB2-FAIL with `From 10.50.0.1 ... Destination Net Unreachable` and 100% loss; ipran_up 1 for ASG-1, ASG-2, CSG-1, CSG-2, RSG-1, RSG-2; sum prints 6; NETCONF OK for six routers with caps=302 and ipi-models=267.

## Result matrix (as seen on screen)

| From | To | Result |
|---|---|---|
| gNB-1 | 10.30.255.1 (N3 anchor) | PASS |
| gNB-1 | 10.5.5.5 (N3 5GC) | PASS |
| gNB-1 | 10.23.255.1 (SYNC) | PASS |
| gNB-1 | 10.100.0.12 (E-LAN) | FAIL |
| gNB-1 | 10.200.0.2 (E-Line) | FAIL |
| gNB-2 | 10.30.255.1 (N3 anchor) | PASS |
| gNB-2 | 10.23.255.1 (SYNC) | FAIL |
| UPF-5GC | 203.0.113.1 (CORE-1) | PASS |
| UPF-5GC | 203.0.113.2 (CORE-2) | PASS |
| UPF-5GC | 10.20.1.2 (gNB-1) | PASS |
| NMS | 10.21.1.2 (gNB-1 OAM) | PASS |
| NMS | 10.21.2.2 (gNB-2 OAM) | FAIL |

Eight PASS, four FAIL.

## Troubleshooting from this build

- A session in Connect with Up/Down never has not formed, whatever the interfaces say. Here the CSG-2 and RSG-1 loopbacks are both reachable in IS-IS; the build did not isolate why the session fails and this pack does not claim a cause.
- A VRF with only connected routes has heard from nobody. CSG-2's 5G-OM and 5G-SYNC lack the RSG-1 prefixes; RSG-1's 5G-OM lacks the gNB-2 side. This matches the two ping failures that end in Destination Net Unreachable.
- Read the router that sends the unreachable message. 10.23.2.1 is gNB-2's own gateway (CSG-2); 10.50.0.1 is RSG-1's 5G-OM interface.
- `show evpn mac all` does not exist on this image; use `show evpn mpls`. E-LAN and E-Line pings fail on this image, as recorded since lab 8.
- RSG-2 has no 5G-OM or 5G-SYNC VRF and EVPN is not enabled on it; the output says so, it is not a typing error.
- There is no traceroute; use the TTL loop above. Hop 1 prints blank on gNB-1.
- Per-day verification does not add up to end-to-end verification. Only a service test found these faults.
- The closing comment typed on the NMS in the first pass of the video says seven of twelve tests pass. The matrix above shows eight; trust the matrix.
