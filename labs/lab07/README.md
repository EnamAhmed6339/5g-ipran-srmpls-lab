# Lab 7 - L3VPN across four VRFs

Not published yet. The series playlist is [here](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ).

Device configurations: [`build-steps/step07-l3vpn/`](../../build-steps/step07-l3vpn/)

Command pack: [`commands.md`](commands.md)

## What this lab does

Four separate VPNs now go onto the PEs of our 5G IPRAN lab: user plane, gNodeB OAM, clock and internet breakout. We configure every VRF on OcNOS, then prove that the VPNv4 table is no longer empty.

## Chapters

- 00:00 Introduction and outcomes
- 00:57 Where the lab stands
- 01:44 Concepts you need
- 02:58 What you will see on screen
- 03:44 How to follow along
- 04:18 CSG-1: Terminal setup and baseline running-config
- 07:53 CSG-2: Config: three VRFs, commit 1
- 11:12 ASG-1: P router: no VRFs configured
- 11:33 ASG-2: P router: no VRFs configured
- 11:54 RSG-1: Config: four VRFs incl. INET-N6, commit 1
- 16:10 RSG-2: Config: 5G-N3 and INET-N6, commit 1
- 19:01 CSG-1: Verify: VRFs, VPNv4, 5G-N3 routes
- 19:34 CSG-2: Verify: VRFs, VPNv4, 5G-N3 routes
- 20:07 ASG-1: Verify: only the management VRF
- 20:25 ASG-2: Verify: only the management VRF
- 20:43 RSG-1: Verify: VRFs, VPNv4, 5G-N3 routes
- 21:17 RSG-2: Verify: VRFs, VPNv4, 5G-N3 routes
- 21:53 Proof: what good looks like
- 22:49 Recap and check

