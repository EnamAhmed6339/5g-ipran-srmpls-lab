# Lab 10 - CE routing on the UPF

Device configurations: [`build-steps/step10-ce/`](../../build-steps/step10-ce/)

Command pack: [`commands.md`](commands.md)

## What this lab does

In this lab we bring up four eBGP sessions between a Linux and FRR UPF and the two RSGs of a 5G IPRAN SR-MPLS network, one session per VRF. Then we prove, route by route, that the N3 user plane and the N6 internet breakout stay separate.

## Chapters

- 00:00 Introduction and outcomes
- 00:53 Where the lab stands
- 01:32 Concepts you need
- 02:41 What you will see on screen
- 03:24 How to follow along
- 04:01 RSG-1: Pre-check and running config: no UPF neighbour yet
- 05:53 RSG-2: Pre-check: vpnv4 summary and INET-N6 routes
- 07:28 UPF-5GC: Loopback anchors and circuit address check
- 11:03 RSG-1: Verify: VRF 5G-N3 and INET-N6 routes
- 11:33 RSG-2: Verify: VRF 5G-N3 and INET-N6 routes
- 12:03 UPF-5GC: Verify: BGP summary and BGP routes
- 12:22 Proof: what good looks like
- 13:18 Recap and check

