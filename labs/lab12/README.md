# Lab 12 - End-to-end validation and report

Not published yet. The series playlist is [here](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ).

Device configurations: [`build-steps/step12-validate/`](../../build-steps/step12-validate/)

Command pack: [`commands.md`](commands.md)

## What this lab does

We finish the 5G IPRAN lab by configuring nothing. We read six OcNOS routers bottom-up, then run twelve ping tests from the endpoints. Eight pass, four fail, and one iBGP session stuck in Connect explains two of the failures.

## Chapters

- 00:00 Introduction and outcomes
- 00:54 Where the lab stands
- 01:31 Concepts you need
- 02:35 What you will see on screen
- 03:27 How to follow along
- 04:21 CSG-1: Login and full running-config view
- 06:08 CSG-2: Login; IS-IS, SR state, MPLS table
- 07:44 ASG-1: Login; IS-IS, SR, MPLS table; no BGP; telemetry
- 08:50 ASG-2: Login; IS-IS, SR, MPLS table; no BGP; telemetry
- 09:56 RSG-1: IS-IS topology, SR state, MPLS table
- 11:17 RSG-2: IS-IS topology, SR state, MPLS table
- 12:39 UPF-5GC: Banner and eBGP summary (first pass)
- 14:22 gNB-1: Comments and TTL hop sweep (first pass)
- 17:16 gNB-2: Comments, route get, hop loop (first pass)
- 19:48 NMS: ipran_up, Prometheus, NETCONF (first pass)
- 22:39 UPF-5GC: Service tests: N6 pings and N3 ping to gNB-1
- 23:38 gNB-1: N3 and SYNC pass; E-LAN and E-Line fail
- 25:50 NMS: OAM pings: gNB-1 passes, gNB-2 fails
- 26:33 Proof: what good looks like
- 27:42 Recap and check

