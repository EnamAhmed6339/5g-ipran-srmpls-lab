# Lab 11 - gNMI telemetry and NETCONF

Device configurations: [`build-steps/step11-telemetry/`](../../build-steps/step11-telemetry/)

Command pack: [`commands.md`](commands.md)

## What this lab does

We turn on gNMI streaming telemetry on all six OcNOS routers of our 5G IPRAN lab, then prove it from the NMS with gnmic, an exporter, Prometheus and a NETCONF test. Six routers go from silent to ipran_up = 1, and the numbers are on screen.

## Chapters

- 00:00 Introduction and outcomes
- 00:51 Where the lab stands
- 01:34 Concepts you need
- 02:36 What you will see on screen
- 03:22 How to follow along
- 04:01 CSG-1: Pre-check and telemetry limits
- 05:48 CSG-2: Config: limits, gNMI server, commit, save
- 07:06 ASG-1: Config: limits, gNMI server, commit, save
- 08:29 ASG-2: Config: limits, gNMI server, commit, save
- 09:49 RSG-1: Config: limits, gNMI server, commit, save
- 11:09 RSG-2: Config: limits, gNMI server, commit, save
- 12:32 NMS: Toolchain notes and variables G, R1, R2, P
- 22:28 Proof: what good looks like
- 23:30 Recap and check

