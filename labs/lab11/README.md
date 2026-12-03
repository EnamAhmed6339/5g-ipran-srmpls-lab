# Lab 11 - gNMI telemetry and NETCONF

Not published yet. The series playlist is [here](https://www.youtube.com/playlist?list=PLZtTp5hBoQfQ).

Device configurations: [`build-steps/step11-telemetry/`](../../build-steps/step11-telemetry/)

Command pack: [`commands.md`](commands.md)

## What this lab does

We turn on gNMI streaming telemetry on all six OcNOS routers of our 5G IPRAN lab, then prove it from the NMS with gnmic, an exporter, Prometheus and a NETCONF test. Six routers go from silent to ipran_up = 1, and the numbers are on screen.

## Chapters

- 00:00 Introduction and outcomes
- 00:56 Where the lab stands
- 01:42 Concepts you need
- 02:45 What you will see on screen
- 03:31 How to follow along
- 04:09 CSG-1: Pre-check and telemetry limits
- 05:56 CSG-2: Config: limits, gNMI server, commit, save
- 07:14 ASG-1: Config: limits, gNMI server, commit, save
- 08:37 ASG-2: Config: limits, gNMI server, commit, save
- 09:57 RSG-1: Config: limits, gNMI server, commit, save
- 11:17 RSG-2: Config: limits, gNMI server, commit, save
- 12:40 NMS: Toolchain notes and variables G, R1, R2, P
- 22:36 Proof: what good looks like
- 23:42 Recap and check

