# Lab 12 - End-to-end validation and report

Device configurations: [`build-steps/step12-validate/`](../../build-steps/step12-validate/)

Command pack: [`commands.md`](commands.md)

## What this lab does

We finish the 5G IPRAN lab by configuring nothing. We read six OcNOS routers bottom-up, then run twelve ping tests from the endpoints. Eight pass, four fail, and one iBGP session stuck in Connect explains two of the failures.

## Chapters

- 00:00 Introduction and outcomes
- 00:51 Where the lab stands
- 01:26 Concepts you need
- 02:23 What you will see on screen
- 03:10 How to follow along
- 03:56 CSG-1: Login and full running-config view
- 05:43 CSG-2: Login; IS-IS, SR state, MPLS table
- 07:19 ASG-1: Login; IS-IS, SR, MPLS table; no BGP; telemetry
- 08:25 ASG-2: Login; IS-IS, SR, MPLS table; no BGP; telemetry
- 09:31 RSG-1: IS-IS topology, SR state, MPLS table
- 10:52 RSG-2: IS-IS topology, SR state, MPLS table
- 12:14 UPF-5GC: Banner and eBGP summary (first pass)
- 13:57 gNB-1: Comments and TTL hop sweep (first pass)
- 16:51 gNB-2: Comments, route get, hop loop (first pass)
- 19:23 NMS: ipran_up, Prometheus, NETCONF (first pass)
- 22:14 UPF-5GC: Service tests: N6 pings and N3 ping to gNB-1
- 23:13 gNB-1: N3 and SYNC pass; E-LAN and E-Line fail
- 25:25 NMS: OAM pings: gNB-1 passes, gNB-2 fails
- 26:08 Proof: what good looks like
- 27:10 Recap and check

