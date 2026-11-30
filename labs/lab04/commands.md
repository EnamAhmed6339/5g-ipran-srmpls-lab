# Lab 4 Command Pack - TI-LFA Fast Reroute

Series: 5G IPRAN SR-MPLS Lab Build, day 4 of 12. Platform: six OcNOS routers (CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2) in EVE-NG.
Source files: `build-steps/step04-tilfa/<NODE>.txt`. The video types the same commands, in the same order. The `!` comment lines in those files are not echoed on screen.

## Prerequisite

Lab Day 3 is complete and saved on all six routers:

- IS-IS level-2 adjacencies are up (`router isis 1`, wide metrics, point-to-point interfaces).
- Segment routing is enabled with SRGB 16000-23999 and SRLB 24000-24999, and each loopback carries its prefix-SID.
- `show isis segment-routing state` reports `SR_ENABLED`. TI-LFA builds its repair from the Day 3 SIDs, so check this first if anything looks wrong.
- `show mpls ftn-table` shows primary entries only, with no Backup Cross connect.

Open the node tabs in this order: CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2.

## All six routers: the configuration block

The block is identical on every router. Only the prompt changes, so there is one table of per-node values instead of six listings.

| Node | Role | Loopback | Core links | Neighbours |
|---|---|---|---|---|
| CSG-1 | CSG | 10.255.0.1 | 2 | ASG-1, CSG-2 |
| CSG-2 | CSG | 10.255.0.2 | 2 | ASG-2, CSG-1 |
| ASG-1 | ASG | 10.255.0.3 | 4 | CSG-1, ASG-2, RSG-1, RSG-2 |
| ASG-2 | ASG | 10.255.0.4 | 4 | CSG-2, ASG-1, RSG-1, RSG-2 |
| RSG-1 | RSG | 10.255.0.5 | 3 | ASG-1, ASG-2, RSG-2 |
| RSG-2 | RSG | 10.255.0.6 | 3 | ASG-1, ASG-2, RSG-1 |

Type on each router, in this order (CSG-1 first, RSG-2 last):

```
enable
configure terminal
router isis 1
 fast-reroute ti-lfa level-2 proto ipv4
 fast-reroute per-prefix level-2 proto ipv4 all
 microloop-avoidance segment-routing level-2 proto ipv4
 exit
```

What the three lines do:

- `fast-reroute ti-lfa level-2 proto ipv4` turns on TI-LFA for level-2 IPv4. The backup is a label stack along the post-convergence path, so it does not need a loop-free neighbour.
- `fast-reroute per-prefix level-2 proto ipv4 all` computes a backup for every prefix instead of a route-map subset, so no prefix is skipped.
- `microloop-avoidance segment-routing level-2 proto ipv4` is a separate feature. It covers the reconvergence window after a failure, not the instant of failure.

One commit is enough today. Everything sits inside the existing IS-IS instance and uses only configuration that Day 3 already committed.

```
commit
end
write memory
```

`commit` applies the candidate configuration. `end` returns to the exec prompt. `write memory` saves to the startup configuration; commit alone does not survive a reload. Expected on screen: `Building configuration...` and then `[OK]` (seen on CSG-1 and ASG-2; on CSG-2 and RSG-2 the capture shows the build in progress).

## Verification on every router

Run these three commands on each router after `write memory`:

```
show isis tilfa pq
show isis lfa-debug
show mpls ftn-table
```

What each one shows:

- `show isis tilfa pq` lists the P and Q nodes chosen per interface, with distances.
- `show isis lfa-debug` lists the SPF distances and route distances, then the reverse SPF (RSPF) per vertex.
- `show mpls ftn-table` is the real proof. Each remote loopback gains a `Backup Cross connect` beside its primary out-segment, plus an `LSP-type: Bypass` entry. The backup interface must differ from the primary interface.

### Expected results seen on screen

Not every output stays visible, because the screen scrolls; only values that were visible are listed.

| Node | Command | Result |
|---|---|---|
| CSG-1 | `show isis tilfa pq` | Level-2 link state database. Interface eth2: PQ Node CSG-2.00-00 backup dist:500. Interface eth2 P nodes at distances 500, 700, 600, 800, 700; interface eth3 P nodes at 300, 100, 200, 200, 300. One entry reads "No PQ Node found on backup path (Node Protection)" |
| CSG-1 | `show mpls ftn-table` | 10.255.0.3/32 primary eth2 label 3 via 10.0.13.1, Backup Cross connect eth3 label 16003 via 10.0.12.2. 10.255.0.4/32, .5 and .6: primary eth2, backup eth3, labels 16004, 16005, 16006. An LSP-type Bypass entry (tunnel id 2202) for 10.255.0.3/32 |
| CSG-2 | `show isis lfa-debug` | SPF distances and routes, for example 10.255.0.4/32 distance 10 and 10.255.0.1/32 distance 210; RSPF vertices with r_distance 0 to 300 |
| CSG-2 | `show mpls ftn-table` | 10.255.0.3/32 primary eth2 label 16003 via 10.0.24.1, backup eth3 label 16003 via 10.0.12.1. 10.255.0.4/32 primary eth2 label 3, backup eth3 label 16004. .5 and .6 backup on eth3. Bypass entry (tunnel id 2202) |
| ASG-1 | `show isis tilfa pq` | Interfaces eth1 to eth4, each with P nodes, node-protecting neighbours and Q nodes; "PQ Node: RSG-2.00-00 backup dist:200" near the top of the screen |
| ASG-1 | `show isis lfa-debug` | Neighbour 0000.0000.0006 level-2 route information: 10.255.0.6/32 distance 10, 10.255.0.1/32 distance 310; RSPF for all six vertices |
| ASG-1 | `show mpls ftn-table` | 10.255.0.6/32 primary eth4 label 3 via 10.0.36.2, backups label 16006 out eth2 (10.0.34.2) and eth3 (10.0.35.2). 10.255.0.5/32 primary eth3 label 3 via 10.0.35.2, backup eth2 label 16005 via 10.0.34.2. Bypass entries for 10.255.0.6/32 (tunnel ids 2203, 2204) |
| ASG-2 | `show mpls ftn-table` | 10.255.0.5/32 primary eth3 label 3 via 10.0.45.2, backups eth2 label 16005 (10.0.34.1) and eth4 label 3 (10.0.46.2). 10.255.0.6/32 primary eth4 label 3 via 10.0.46.2, backup eth2 label 16006 via 10.0.34.1. Bypass entries (tunnel ids 2203, 2205) |
| RSG-1 | `show isis tilfa pq` | Red "No PQ Node found on backup path (Node Protection)" lines for some entries; other entries "PQ Node: ASG-2.00-00 backup dist:200"; interfaces eth1 to eth3 with P and Q lists, distances 100 to 400 |
| RSG-1 | `show mpls ftn-table` | 10.255.0.3/32 primary eth1 label 3 via 10.0.35.1, backup eth3 label 16003 via 10.0.56.2. 10.255.0.4/32 primary eth2 label 3 via 10.0.45.1, backups eth1 label 16004 (10.0.35.1) and eth3 label 16004 (10.0.56.2). Bypass entries (tunnel ids 2202, 2201) |
| RSG-2 | `show mpls ftn-table` | 10.255.0.4/32 primary eth2 label 3 via 10.0.46.1, backup eth3 label 16004 via 10.0.56.1. 10.255.0.5/32 primary eth3 label 3 via 10.0.56.1, backup eth2 label 16005 via 10.0.46.1. Bypass entries for 10.255.0.3/32 (tunnel ids 2202, 2203). Entries show State Active and Oper Status Up |

The outputs for `show isis tilfa pq` on CSG-2, ASG-2 and RSG-2, and for `show isis lfa-debug` on ASG-2, RSG-1 and RSG-2, were not read in full from the capture. Run them yourself and compare with the pattern above. In every FTN entry that was read, the primary and the backup leave by different interfaces.

## Final state

- All six routers have `fast-reroute ti-lfa`, `fast-reroute per-prefix ... all` and `microloop-avoidance segment-routing` under `router isis 1` for level-2 IPv4, committed and saved.
- Every remote loopback in `show mpls ftn-table` has a Backup Cross connect leaving by a different interface from its primary.
- Microloop avoidance is armed. It shows no activity on a stable network, which is expected.
- No link is broken in this video. Proving the switchover time needs a real link failure, which belongs to the validation lab (day 12).

## Troubleshooting from this build

- There is no `show isis fast-reroute` on this OcNOS image. `show isis ip route` and `show isis microloop-avoidance` return nothing on a stable network. Use `show mpls ftn-table` for the backup evidence.
- If the FTN table shows no backups, check that `show isis segment-routing state` still reports `SR_ENABLED`. TI-LFA needs the Day 3 SIDs.
- A backup on the same interface as the primary is not protection. Read the interface column, not only the presence of a backup.
- Old Day 3 output stays in the scrollback of each tab. Today's result is recognised by the words `Backup Cross connect`.
- Red "No PQ Node found on backup path (Node Protection)" lines appear in `show isis tilfa pq` on CSG-1 and RSG-1. In this build the P and Q lists were still shown and the FTN backups installed.
- `write memory` stays on `Building configuration...` for several seconds before `[OK]`. Wait for it before running the show commands.
- Do not add the `ti-lfa` lines that belong inside Flexible Algorithm blocks. Those arrive in the next lab.
