# Lab 11 Command Pack - Telemetry and NETCONF

Series: 5G IPRAN SR-MPLS Lab Build, day 11 of 12. Step files: D:\5G_IPRAN_SR_MPLS_Lab\build-steps\step11-telemetry\ (one file per router, plus NMS.txt).

## Prerequisite

Lab Day 10 complete. All six OcNOS routers (CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2) are reachable from the console and have no telemetry configuration. The NMS (192.168.146.30) is up with gnmic, gnmi-exporter, Prometheus and Grafana installed, and can reach the router management addresses on tcp/9339 and tcp/830. Nothing is installed on the NMS in this lab; every command there is a query.

## Final state

- All six routers: telemetry minimum-sample-interval 10, maximum-subscribe-paths 100, cpu-monitor enable, feature streaming-telemetry with port 9339, committed and saved.
- gNMI answers from the NMS with two models (ipi-interface, ipi-platform).
- ipran_up is 1 for all six routers, sum(ipran_up) is 6, NETCONF reports 267 models.

## Per-node values

The router block is identical on all six routers; there is no per-node value. Management addresses seen or used in this lab:

| Node | Loopback | Management address | Role in the NMS commands |
|---|---|---|---|
| CSG-1 | 10.255.0.1 | 192.168.146.11 | R1 |
| RSG-1 | 10.255.0.5 | 192.168.146.15 | R2 |
| NMS | - | 192.168.146.30 | gnmic client, exporter, Prometheus, Grafana |

## CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2 (same commands on each)

Pre-check, run before configuring. It prints nothing, which is the starting point. The filter has two terms because the port line does not contain the word telemetry.

```
show running-config | include telemetry|port 9339
configure terminal
```

The step files also type `enable` first; it was not visible on screen because the prompt was already privileged.

Guard rails, set before the server is opened.

```
telemetry minimum-sample-interval 10
telemetry maximum-subscribe-paths 100
telemetry cpu-monitor enable
```

The gNMI server. After the feature command the prompt changes to (feature-telemetry-config) and OcNOS prints "% Warning: Executing the CLI from higher config mode level". That is not an error. Commit goes before exit.

```
feature streaming-telemetry
 port 9339
commit
 exit
end
write memory
```

Commit makes the server live (it starts the listener). Write memory (Building configuration... [OK]) makes it survive a reload. The commit is followed by a pause of several seconds.

Verification on the router:

```
show running-config | include telemetry|port 9339
```

Expected on CSG-1 (seen on screen after write memory), five lines:

```
feature streaming-telemetry
 port 9339
telemetry maximum-subscribe-paths 100
telemetry minimum-sample-interval 10
telemetry cpu-monitor enable
```

The same verification is in the step file for the other five routers; its output was not confirmed on screen for them in this recording.

## NMS - set the variables

Typed once. The 40 second timeout must comfortably exceed the 10 second sample interval; a short deadline makes a subscription look broken.

```
G='gnmic -u ocnos -p ocnos --insecure --timeout 40s -e json_ietf'
R1=192.168.146.11:9339
R2=192.168.146.15:9339
P=/interfaces/interface/state/counters
```

## NMS - gNMI queries

Capabilities, the handshake. Expect gNMI version 0.8.0, models ipi-interface (IP Infusion Inc., 2022-09-27) and ipi-platform (2022-09-15), encodings JSON_IETF, JSON, PROTO.

```
$G -a $R1 capabilities
```

Get on CSG-1. Expect values with the full model path; source 192.168.146.11:9339; eth0 counters such as in-octets, in-pkts, in-errors, out-octets, out-pkts. Counter values change from run to run.

```
$G -a $R1 get --path $P --format event | head -30
```

Get on RSG-1 for the whole interface state. Expect source 192.168.146.15:9339, eth0 admin-status "UP" and its counters.

```
$G -a $R2 get --path /interfaces/interface/state --format event | head -20
```

STREAM subscription, one sample every 10 seconds. The timeout wrapper ends it, because a subscription never exits by itself. head -12 shows the first sample only: a subscription-name, a time, and path interfaces/interface[name="lo"]/state/counters.

```
timeout 35 $G -a $R1 subscribe --mode stream --stream-mode sample --sample-interval 10s --path $P | head -12
```

ONCE subscription. On this image the screen showed only the word "Terminated" and no data lines; the manual records the same gap. After the command is typed there is about 40 seconds with nothing on screen (cut in the video).

```
timeout 45 $G -a $R1 subscribe --mode once --path $P | head -6
```

## NMS - exporter, Prometheus, Grafana

Exporter status. Expect gnmi-exporter.service active (running).

```
systemctl status gnmi-exporter --no-pager | head -6
```

The payoff. Expect six lines, ipran_up{router="ASG-1"} 1 and the same for ASG-2, CSG-1, CSG-2, RSG-1, RSG-2.

```
curl -s localhost:9273/metrics | grep ipran_up
```

Interface counters as metrics. Expect CSG-1 lines for eth0, eth1, eth8, eth9, lo, eth10, eth11.

```
curl -s localhost:9273/metrics | grep ipran_if_in_octets | head -8
```

Prometheus. Expect six series, job "gnmic-ipran", instance 127.0.0.1:9273, value 1 each; then the single number 6.

```
curl -s 'localhost:9090/api/v1/query?query=ipran_up' | jq -c '.data.result[]'
curl -s 'localhost:9090/api/v1/query?query=sum(ipran_up)' | jq -r '.data.result[0].value[1]'
```

Grafana health. Expect "database": "ok".

```
curl -s localhost:3000/api/health
```

## NMS - NETCONF

NETCONF is already enabled by default; nothing is configured. Expect a table with one line per router, all NETCONF OK, caps=302, base=urn:ietf:params:netconf:base:1.0, ipi-models=267. In this recording the session-id was 8 on five routers and 9 on CSG-1.

```
python3 /opt/netconf_test.py
```

## Troubleshooting from this build

- Do not use show feature as the check. The manual states that streaming-telemetry is missing from this image's feature table. Use the running-config filter and the NMS queries.
- Type commit before exit in the feature sub-mode. Leaving the sub-mode first can drop the transaction.
- Commit is not write memory. Commit starts the listener; write memory is what survives a reload.
- If ipran_up is 0 for one router, check that router's running-config for the port 9339 line before suspecting the network. A missing commit looks like a routing problem from the NMS.
- Keep the gnmic --timeout well above the sample interval. The manual reports that a 15 second deadline against a 10 second interval cancels a stream and looks like a broken feature.
- Only ipi-interface and ipi-platform are served over gNMI. Paths outside them, such as BGP neighbours, are not available over gNMI here; use NETCONF or the CLI.
- The ONCE subscription printed only "Terminated" in this build. Treat STREAM as the working subscription mode.
- The manual also reports that a router's gNMI server can stop answering after long testing while the port stays open; disabling and re-enabling feature streaming-telemetry cleared it. This did not occur in this recording.
- The gNMI port here is the insecure one: no TLS, credentials in the clear. That is acceptable only in this closed lab.
- On the router consoles, the first seconds after a tab switch can show an earlier session. Wait for the screen to clear before judging a node.
