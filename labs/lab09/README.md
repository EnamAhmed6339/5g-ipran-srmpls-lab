# Lab 9 - Option-A handoff to the Huawei core

Not published yet. The series playlist is [here](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ).

Device configurations: [`build-steps/step09-coreiface/`](../../build-steps/step09-coreiface/)

Command pack: [`commands.md`](commands.md)

## What this lab does

The 5G IPRAN lab now reaches outward. We bind the RSG handoff ports into the INET-N6 VRF, build two Huawei NE40E cores from scratch, and prove that a BGP default route lands in the VRF.

## Chapters

- 00:00 Introduction and outcomes
- 00:55 Where the lab stands
- 01:34 Concepts you need
- 02:43 What you will see on screen
- 03:19 How to follow along
- 03:54 RSG-1: Pre-check: EVPN state and running-config
- 06:35 RSG-2: Pre-check, then eth4 into VRF INET-N6
- 08:15 CORE-1: VRP: loopbacks, ports, NULL0 routes
- 11:39 CORE-2: VRP: loopbacks, three ports, NULL0 routes
- 16:45 RSG-1: Verify: VPNv4 summary and VRF route table
- 17:15 RSG-2: Verify: VPNv4 summary and VRF route table
- 17:46 CORE-1: Verify: routes, BGP peers, interfaces
- 18:11 CORE-2: Verify: routes, BGP peers, interfaces
- 18:40 Proof: what good looks like
- 19:44 Recap and check

