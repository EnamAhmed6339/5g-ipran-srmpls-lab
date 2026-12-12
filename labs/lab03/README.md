# Lab 3 - SR-MPLS: SRGB, SRLB and prefix-SIDs

▶ **[Watch Lab 3](https://www.youtube.com/watch?v=-Pctyv7gvCc)**  ·  [Full playlist](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ)

Device configurations: [`build-steps/step03-srmpls/`](../../build-steps/step03-srmpls/)

Command pack: [`commands.md`](commands.md)

## What this lab does

In this lab we turn on SR-MPLS on all six OcNOS routers of the 5G IPRAN lab, using two commits per router, and then prove it with segment routing state, labels, the FTN table and loopback pings. Every step is typed on screen with real output, so you can repeat it in your own EVE-NG lab.

## Chapters

- 00:00 Introduction and outcomes
- 00:55 Where the lab stands
- 01:46 Concepts you need
- 03:05 What you will see on screen
- 03:58 How to follow along
- 04:45 CSG-1: Config: label blocks, IS-IS SR, prefix-SID 1
- 07:19 CSG-2: Config: label blocks, IS-IS SR, prefix-SID 2
- 10:19 ASG-1: Config: label blocks, IS-IS SR, prefix-SID 3
- 13:52 ASG-2: Config: label blocks, IS-IS SR, prefix-SID 4
- 17:15 RSG-1: Config: label blocks, IS-IS SR, prefix-SID 5
- 20:31 RSG-2: Config: label blocks, IS-IS SR, prefix-SID 6
- 24:13 CSG-1: Ping ASG-2 loopback 10.255.0.4
- 24:33 CSG-2: Ping ASG-1 loopback 10.255.0.3
- 24:53 ASG-1: Ping CSG-2 loopback 10.255.0.2
- 25:13 ASG-2: Ping CSG-1 loopback 10.255.0.1
- 25:33 RSG-1: Ping CSG-1 loopback 10.255.0.1
- 25:53 RSG-2: Ping CSG-1 loopback 10.255.0.1
- 26:12 Proof: what good looks like
- 27:25 Recap and check

