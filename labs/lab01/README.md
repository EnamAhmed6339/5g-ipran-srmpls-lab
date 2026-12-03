# Lab 1 - Interfaces and addressing

▶ **[Watch Lab 1](https://www.youtube.com/watch?v=X0VXHlVqiZ8)**  ·  [Full playlist](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ)

Device configurations: [`build-steps/step01-interfaces/`](../../build-steps/step01-interfaces/)

Command pack: [`commands.md`](commands.md)

## What this lab does

OcNOS interface configuration from a blank router: hostname, out-of-band management, loopback and nine /30 core links at MTU 8950. This is Day 1 of the 5G IPRAN SR-MPLS Lab Build, and we check every link with ping before any routing protocol exists.

## Chapters

- 00:00 Introduction and outcomes
- 00:50 Where the lab stands
- 01:33 Concepts you need
- 02:48 What you will see on screen
- 03:34 How to follow along
- 04:11 CSG-1: Blank baseline: show running-config
- 05:50 CSG-2: Config: hostname, OOB, loopback, eth2, eth3
- 07:19 ASG-1: Config: loopback and four core links
- 09:19 ASG-2: Config: loopback and four core links
- 11:19 RSG-1: Config: loopback and three core links
- 13:01 RSG-2: Console timeout and login again
- 14:50 CSG-1: Verify: ping ASG-1 and CSG-2
- 15:22 ASG-1: Verify: ping ASG-2, RSG-1, RSG-2
- 16:07 ASG-2: Verify: ping CSG-2, RSG-1, RSG-2
- 16:53 RSG-1: Final screen: show ip interface brief
- 17:54 Recap and check

