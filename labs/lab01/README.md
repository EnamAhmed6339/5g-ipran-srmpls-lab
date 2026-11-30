# Lab 1 - Interfaces and addressing

Device configurations: [`build-steps/step01-interfaces/`](../../build-steps/step01-interfaces/)

Command pack: [`commands.md`](commands.md)

## What this lab does

OcNOS interface configuration from a blank router: hostname, out-of-band management, loopback and nine /30 core links at MTU 8950. This is Day 1 of the 5G IPRAN SR-MPLS Lab Build, and we check every link with ping before any routing protocol exists.

## Chapters

- 00:00 Introduction and outcomes
- 00:46 Where the lab stands
- 01:25 Concepts you need
- 02:34 What you will see on screen
- 03:15 How to follow along
- 03:51 CSG-1: Blank baseline: show running-config
- 05:29 CSG-2: Config: hostname, OOB, loopback, eth2, eth3
- 06:58 ASG-1: Config: loopback and four core links
- 08:58 ASG-2: Config: loopback and four core links
- 10:58 RSG-1: Config: loopback and three core links
- 12:41 RSG-2: Console timeout and login again
- 14:30 CSG-1: Verify: ping ASG-1 and CSG-2
- 15:01 ASG-1: Verify: ping ASG-2, RSG-1, RSG-2
- 15:47 ASG-2: Verify: ping CSG-2, RSG-1, RSG-2
- 16:32 RSG-1: Final screen: show ip interface brief
- 17:31 Recap and check

