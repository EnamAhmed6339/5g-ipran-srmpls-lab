# Lab 8 - EVPN E-LAN and E-Line

Not published yet. The series playlist is [here](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ).

Device configurations: [`build-steps/step08-evpn/`](../../build-steps/step08-evpn/)

Command pack: [`commands.md`](commands.md)

## What this lab does

Day 7 put IP prefixes into VPNs. Today the same BGP sessions carry Ethernet services: an E-LAN across three routers and an E-Line between the two cell site routers, configured on OcNOS and checked from all six routers.

## Chapters

- 00:00 Introduction and outcomes
- 00:54 Where the lab stands
- 01:37 Concepts you need
- 02:47 What you will see on screen
- 03:24 How to follow along
- 03:58 CSG-1: Terminal setup and baseline running-config
- 07:11 CSG-2: Config: VTEP source, two MAC-VRFs, commit 1
- 10:12 ASG-1: P router: no EVPN configuration
- 10:24 ASG-2: P router: no EVPN configuration
- 10:38 RSG-1: Pre-check, then E-LAN MAC-VRF, commit 1
- 12:31 RSG-2: Not a member of either service: nothing configured
- 12:57 CSG-1: Verify: EVPN entries, tunnels, xconnect, BGP
- 13:37 CSG-2: Verify: EVPN entries, tunnels, xconnect, BGP
- 14:17 ASG-1: Verify: EVPN is not enabled
- 14:35 ASG-2: Verify: EVPN is not enabled
- 14:53 RSG-1: Verify: E-LAN tunnels, empty xconnect, BGP
- 15:34 RSG-2: Verify: EVPN is not enabled
- 15:54 Proof: what good looks like
- 16:59 Recap and check

