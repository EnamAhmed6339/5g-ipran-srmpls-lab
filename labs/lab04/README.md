# Lab 4 - TI-LFA fast reroute

Device configurations: [`build-steps/step04-tilfa/`](../../build-steps/step04-tilfa/)

Command pack: [`commands.md`](commands.md)

## What this lab does

```
TI-LFA fast reroute on six OcNOS routers: every prefix gets a backup path computed before a link fails. We type three IS-IS lines on each router and prove the result in the FTN table.

## Chapters

- 00:00 Introduction and outcomes
- 00:46 Where the lab stands
- 01:24 Concepts you need
- 02:34 What you will see on screen
- 03:15 How to follow along
- 03:49 CSG-1: Day 3 baseline: SR enabled, primary-only FTN
- 05:09 CSG-2: Config: same three lines; commit; write memory
- 06:18 ASG-1: Config: same block on a four-link router
- 07:28 ASG-2: Config: same block; write memory OK
- 08:36 RSG-1: Config: same block on a three-link router
- 09:46 RSG-2: Config: last router; commit; write memory
- 11:00 Proof: what good looks like
- 12:06 Recap and check

