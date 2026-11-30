# Lab 7 - L3VPN across four VRFs

Device configurations: [`build-steps/step07-l3vpn/`](../../build-steps/step07-l3vpn/)

Command pack: [`commands.md`](commands.md)

## What this lab does

Four separate VPNs now go onto the PEs of our 5G IPRAN lab: user plane, gNodeB OAM, clock and internet breakout. We configure every VRF on OcNOS, then prove that the VPNv4 table is no longer empty.

## Chapters

- 00:00 Introduction and outcomes
- 00:52 Where the lab stands
- 01:38 Concepts you need
- 02:48 What you will see on screen
- 03:30 How to follow along
- 04:04 CSG-1: Terminal setup and baseline running-config
- 07:38 CSG-2: Config: three VRFs, commit 1
- 10:58 ASG-1: P router: no VRFs configured
- 11:19 ASG-2: P router: no VRFs configured
- 11:39 RSG-1: Config: four VRFs incl. INET-N6, commit 1
- 15:56 RSG-2: Config: 5G-N3 and INET-N6, commit 1
- 18:46 CSG-1: Verify: VRFs, VPNv4, 5G-N3 routes
- 19:20 CSG-2: Verify: VRFs, VPNv4, 5G-N3 routes
- 19:53 ASG-1: Verify: only the management VRF
- 20:11 ASG-2: Verify: only the management VRF
- 20:29 RSG-1: Verify: VRFs, VPNv4, 5G-N3 routes
- 21:02 RSG-2: Verify: VRFs, VPNv4, 5G-N3 routes
- 21:38 Proof: what good looks like
- 22:33 Recap and check

