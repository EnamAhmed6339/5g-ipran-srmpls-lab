# Lab 6 - BGP overlay: VPNv4 and EVPN

▶ **[Watch Lab 6](https://www.youtube.com/watch?v=Cf7vUND09pE)**  ·  [Full playlist](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ)

Device configurations: [`build-steps/step06-bgp/`](../../build-steps/step06-bgp/)

Command pack: [`commands.md`](commands.md)

## What this lab does

In this lab we build the BGP overlay for the 5G IPRAN SR-MPLS network: an iBGP full mesh between the four PE routers, carrying both vpnv4 unicast and l2vpn evpn. The two transit routers stay free of BGP, and we prove it.

## Chapters

- 00:00 Introduction and outcomes
- 01:08 Where the lab stands
- 01:57 Concepts you need
- 03:04 What you will see on screen
- 03:50 How to follow along
- 04:30 CSG-1: Config: iBGP peers, vpnv4, evpn, commit
- 06:47 CSG-2: Config: same BGP block, router-id 10.255.0.2
- 08:54 ASG-1: Check: no BGP on the P router
- 09:12 ASG-2: Check: no BGP on the P router
- 09:29 RSG-1: Config: same BGP block, router-id 10.255.0.5
- 11:34 RSG-2: Config: same BGP block, router-id 10.255.0.6
- 13:48 CSG-1: Verify: vpnv4 and evpn summaries
- 14:08 CSG-2: Verify: vpnv4 and evpn summaries
- 14:28 RSG-1: Verify: vpnv4 and evpn summaries
- 14:48 RSG-2: Verify: vpnv4 and evpn summaries
- 15:08 Proof: what good looks like
- 16:10 Recap and check

