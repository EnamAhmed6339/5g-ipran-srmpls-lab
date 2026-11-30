# Lab 8 - EVPN E-LAN and E-Line

Device configurations: [`build-steps/step08-evpn/`](../../build-steps/step08-evpn/)

Command pack: [`commands.md`](commands.md)

## What this lab does

Day 7 put IP prefixes into VPNs. Today the same BGP sessions carry Ethernet services: an E-LAN across three routers and an E-Line between the two cell site routers, configured on OcNOS and checked from all six routers.

## Chapters

- 00:00 Introduction and outcomes
- 00:48 Where the lab stands
- 01:30 Concepts you need
- 02:42 What you will see on screen
- 03:18 How to follow along
- 03:52 CSG-1: Terminal setup and baseline running-config
- 07:05 CSG-2: Config: VTEP source, two MAC-VRFs, commit 1
- 10:06 ASG-1: P router: no EVPN configuration
- 10:18 ASG-2: P router: no EVPN configuration
- 10:33 RSG-1: Pre-check, then E-LAN MAC-VRF, commit 1
- 12:26 RSG-2: Not a member of either service: nothing configured
- 12:51 CSG-1: Verify: EVPN entries, tunnels, xconnect, BGP
- 13:31 CSG-2: Verify: EVPN entries, tunnels, xconnect, BGP
- 14:12 ASG-1: Verify: EVPN is not enabled
- 14:30 ASG-2: Verify: EVPN is not enabled
- 14:48 RSG-1: Verify: E-LAN tunnels, empty xconnect, BGP
- 15:28 RSG-2: Verify: EVPN is not enabled
- 15:49 Proof: what good looks like
- 16:51 Recap and check

