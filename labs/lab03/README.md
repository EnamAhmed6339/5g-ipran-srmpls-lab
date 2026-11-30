# Lab 3 - SR-MPLS: SRGB, SRLB and prefix-SIDs

Device configurations: [`build-steps/step03-srmpls/`](../../build-steps/step03-srmpls/)

Command pack: [`commands.md`](commands.md)

## What this lab does

In this lab we turn on SR-MPLS on all six OcNOS routers of the 5G IPRAN lab, using two commits per router, and then prove it with segment routing state, labels, the FTN table and loopback pings. Every step is typed on screen with real output, so you can repeat it in your own EVE-NG lab.

## Chapters

- 00:00 Introduction and outcomes
- 00:51 Where the lab stands
- 01:39 Concepts you need
- 02:52 What you will see on screen
- 03:40 How to follow along
- 04:24 CSG-1: Config: label blocks, IS-IS SR, prefix-SID 1
- 06:58 CSG-2: Config: label blocks, IS-IS SR, prefix-SID 2
- 09:58 ASG-1: Config: label blocks, IS-IS SR, prefix-SID 3
- 13:31 ASG-2: Config: label blocks, IS-IS SR, prefix-SID 4
- 16:54 RSG-1: Config: label blocks, IS-IS SR, prefix-SID 5
- 20:10 RSG-2: Config: label blocks, IS-IS SR, prefix-SID 6
- 23:52 CSG-1: Ping ASG-2 loopback 10.255.0.4
- 24:12 CSG-2: Ping ASG-1 loopback 10.255.0.3
- 24:32 ASG-1: Ping CSG-2 loopback 10.255.0.2
- 24:52 ASG-2: Ping CSG-1 loopback 10.255.0.1
- 25:12 RSG-1: Ping CSG-1 loopback 10.255.0.1
- 25:32 RSG-2: Ping CSG-1 loopback 10.255.0.1
- 25:51 Proof: what good looks like
- 26:59 Recap and check

