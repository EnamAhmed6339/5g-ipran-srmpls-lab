# Lab 10 - CE routing on the UPF

Not published yet. The series playlist is [here](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ).

Device configurations: [`build-steps/step10-ce/`](../../build-steps/step10-ce/)

Command pack: [`commands.md`](commands.md)

## What this lab does

In this lab we bring up four eBGP sessions between a Linux and FRR UPF and the two RSGs of a 5G IPRAN SR-MPLS network, one session per VRF. Then we prove, route by route, that the N3 user plane and the N6 internet breakout stay separate.

## Chapters

- 00:00 Introduction and outcomes
- 00:57 Where the lab stands
- 01:41 Concepts you need
- 02:56 What you will see on screen
- 03:42 How to follow along
- 04:22 RSG-1: Pre-check and running config: no UPF neighbour yet
- 06:14 RSG-2: Pre-check: vpnv4 summary and INET-N6 routes
- 07:49 UPF-5GC: Loopback anchors and circuit address check
- 11:24 RSG-1: Verify: VRF 5G-N3 and INET-N6 routes
- 11:54 RSG-2: Verify: VRF 5G-N3 and INET-N6 routes
- 12:24 UPF-5GC: Verify: BGP summary and BGP routes
- 12:43 Proof: what good looks like
- 13:39 Recap and check

