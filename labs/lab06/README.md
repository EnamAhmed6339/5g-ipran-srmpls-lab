# Lab 6 - BGP overlay: VPNv4 and EVPN

Device configurations: [`build-steps/step06-bgp/`](../../build-steps/step06-bgp/)

Command pack: [`commands.md`](commands.md)

## What this lab does

```
In this lab we build the BGP overlay for the 5G IPRAN SR-MPLS network: an iBGP full mesh between the four PE routers, carrying both vpnv4 unicast and l2vpn evpn. The two transit routers stay free of BGP, and we prove it.

## Chapters

- 00:00 Introduction and outcomes
- 00:59 Where the lab stands
- 01:43 Concepts you need
- 02:47 What you will see on screen
- 03:29 How to follow along
- 04:06 CSG-1: Config: iBGP peers, vpnv4, evpn, commit
- 06:24 CSG-2: Config: same BGP block, router-id 10.255.0.2
- 08:30 ASG-1: Check: no BGP on the P router
- 08:48 ASG-2: Check: no BGP on the P router
- 09:06 RSG-1: Config: same BGP block, router-id 10.255.0.5
- 11:10 RSG-2: Config: same BGP block, router-id 10.255.0.6
- 13:24 CSG-1: Verify: vpnv4 and evpn summaries
- 13:44 CSG-2: Verify: vpnv4 and evpn summaries
- 14:05 RSG-1: Verify: vpnv4 and evpn summaries
- 14:25 RSG-2: Verify: vpnv4 and evpn summaries
- 14:45 Proof: what good looks like
- 15:45 Recap and check

