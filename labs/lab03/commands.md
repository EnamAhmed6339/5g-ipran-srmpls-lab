# Lab 3 Command Pack - SR-MPLS on OcNOS

Series: 5G IPRAN SR-MPLS Lab Build, lab 3 of 12. Channel: The Packet Path With Partha.
Scripts for each router are also in `build-steps/step03-srmpls/<NODE>.txt`. Lines starting with `!` are comments and are not typed in the video.

## Prerequisite

- Lab 1 and Lab 2 are complete: every core link and loopback is addressed (10.255.0.1 to 10.255.0.6 on CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2).
- IS-IS instance `router isis 1` (level-2-only, wide metrics, net 49.0001.0000.0000.000N.00) is running with full adjacencies, so every loopback is reachable by IP. You can see it in the CSG-1 running config at the start of the video.
- No segment routing, LDP or `label-switching` is configured yet.
- Design numbers are in the introduction video: SRGB 16000-23999, SRLB 24000-24999, label = 16000 + prefix-SID index.

## Final state of this lab

- SRGB 16000-23999 and SRLB 24000-24999 on all six routers.
- Prefix-SID index 1 to 6 on the loopbacks (labels 16001 to 16006), carried in IS-IS.
- `label-switching` on all nine core links (both ends, 18 interfaces in total).
- Configuration saved with `write memory` on every router.

## Order of work

Configure the routers in this order: CSG-1, CSG-2, ASG-1, ASG-2, RSG-1, RSG-2. The configuration is the same on every router. Only the values in this table change.

| Node | Loopback / router-id | Prefix-SID index | Label | label-switching on (neighbour) |
|---|---|---|---|---|
| CSG-1 | 10.255.0.1 | 1 | 16001 | eth2 (ASG-1), eth3 (CSG-2) |
| CSG-2 | 10.255.0.2 | 2 | 16002 | eth2 (ASG-2), eth3 (CSG-1) |
| ASG-1 | 10.255.0.3 | 3 | 16003 | eth1 (CSG-1), eth2 (ASG-2), eth3 (RSG-1), eth4 (RSG-2) |
| ASG-2 | 10.255.0.4 | 4 | 16004 | eth1 (CSG-2), eth2 (ASG-1), eth3 (RSG-1), eth4 (RSG-2) |
| RSG-1 | 10.255.0.5 | 5 | 16005 | eth1 (ASG-1), eth2 (ASG-2), eth3 (RSG-2) |
| RSG-2 | 10.255.0.6 | 6 | 16006 | eth1 (ASG-1), eth2 (ASG-2), eth3 (RSG-1) |

## All six routers: configuration

Replace `<ROUTER-ID>` with the loopback address and `<N>` with the index from the table. Add one `interface ethX` block with `label-switching` for every link listed for that node. The commands are shown here for CSG-1 as the worked example (index 1, router-id 10.255.0.1, eth2 and eth3).

Enter privileged mode and the candidate configuration. Nothing is live until commit.

```
enable
configure terminal
```

Commit 1 of 2, the label blocks. This commit must stand alone: on this image the IS-IS SR check cannot see a segment-routing block created in the same commit, so one combined commit fails.

```
segment-routing
 global block 16000 23999
 local block 24000 24999
 mpls sr-prefer
 exit
commit
```

Commit 2 of 2, segment routing inside IS-IS. `mpls traffic-eng level-2` must come first or `segment-routing mpls` is refused. The router-id is the loopback so the TE identity survives a link failure. The prefix-SID goes on `interface lo` and is an index, not a label.

```
router isis 1
 mpls traffic-eng level-2
 mpls traffic-eng router-id <ROUTER-ID>
 segment-routing mpls
 exit
interface lo
 prefix-sid index <N>
 exit
interface eth2
 label-switching
 exit
interface eth3
 label-switching
 exit
commit
```

Leave configuration mode and persist. `commit` alone does not survive a reload.

```
end
write memory
```

Expected result: `Building configuration...` followed by `[OK]`. Both `commit` commands return to the prompt with no error message on all six routers in the recording.

### Per-node interface lines

Use these in place of the `eth2` / `eth3` blocks above.

- CSG-1 and CSG-2: `eth2` and `eth3`.
- ASG-1 and ASG-2: `eth1`, `eth2`, `eth3` and `eth4`.
- RSG-1 and RSG-2: `eth1`, `eth2` and `eth3`.

### Worked values for each router

CSG-2:

```
router isis 1
 mpls traffic-eng level-2
 mpls traffic-eng router-id 10.255.0.2
 segment-routing mpls
 exit
interface lo
 prefix-sid index 2
 exit
```

ASG-1 (four links):

```
router isis 1
 mpls traffic-eng level-2
 mpls traffic-eng router-id 10.255.0.3
 segment-routing mpls
 exit
interface lo
 prefix-sid index 3
 exit
interface eth1
 label-switching
 exit
interface eth2
 label-switching
 exit
interface eth3
 label-switching
 exit
interface eth4
 label-switching
 exit
```

ASG-2, RSG-1 and RSG-2 follow the same shape with the router-id and index from the table (10.255.0.4 index 4, 10.255.0.5 index 5, 10.255.0.6 index 6).

## Verification on every router

Run these after `write memory`. Run them again on each router as the others are finished: the capability and label tables grow as more routers advertise.

```
show isis segment-routing state
show isis segment-routing capability
show isis segment-routing label detail
show mpls ftn-table
```

Expected results seen on screen:

| Command | Expected result |
|---|---|
| `show isis segment-routing state` | `SR State: SR_ENABLED`, `SRGB Start: 16000, SRGB Range: 8000`, `Operational state: enabled`. The range prints as start plus size, which is the same 16000-23999. |
| `show isis segment-routing capability` | One block per advertising router (for example 10.255.0.1 and 10.255.0.2 on CSG-2) with `Total SID'S Supported :8000`, `SID's Range :16000 - 23999`, `SID's Range (SRLB) :24000 - 24999`, `Algorithm0`. The list reaches 10.255.0.6 once all routers are done. |
| `show isis segment-routing label detail` | Loopback prefixes with In-Label 16000 plus index (10.255.0.1/32 is 16001, 10.255.0.2/32 is 16002, 10.255.0.3/32 is 16003 on ASG-1). Adjacency entries show Out-Label 3 and the interface. |
| `show mpls ftn-table` | `Primary FTN entry with FEC: 10.255.0.x/32`, `State: Installed`, `Owner: ISIS-SR, distance: 115`, with a nexthop address (for example 10.0.13.2 on ASG-1, 10.0.46.1 and 10.0.56.1 on RSG-2). |

Two things to know when you read these outputs:

- Adjacency labels are allocated dynamically. In the recording they are 26240 to 26243 on ASG-1, 26240 and 26241 on CSG-2 and 27520 and 27521 on CSG-1. They sit outside the configured SRLB 24000-24999. This is how this image behaves and it does not affect prefix-SID forwarding.
- The FTN and label detail lines are wider than the terminal in the recording, so the right-hand columns (including the out label) are cut off. Use a wider window to read them. The manual describes a non-adjacent destination as a Push with out label 16000 plus index (CSG-1 reaching ASG-2 is out interface eth2, label 16004) and a directly connected neighbour as an empty out label because of penultimate hop popping. That out-label column could not be read on screen in this video.

## Loopback pings

Run these after all six routers are configured and the tables have had a little time to fill. The pings in the video are from a separate, re-recorded take.

```
ping ip 10.255.0.4 source 10.255.0.1
```

| Run on | Command | Result seen |
|---|---|---|
| CSG-1 | `ping ip 10.255.0.4 source 10.255.0.1` | 8 transmitted, 8 received, 0% packet loss, rtt min/avg/max 2.129/4.694/7.570 ms |
| CSG-2 | `ping ip 10.255.0.3 source 10.255.0.2` | 8 of 8, 0% loss, rtt 2.361/6.045/17.983 ms |
| ASG-1 | `ping ip 10.255.0.2 source 10.255.0.3` | 8 of 8, 0% loss, rtt 2.854/4.300/6.988 ms |
| ASG-2 | `ping ip 10.255.0.1 source 10.255.0.4` | 8 of 8, 0% loss, rtt 2.987/4.470/6.819 ms |
| RSG-1 | `ping ip 10.255.0.1 source 10.255.0.5` | 8 of 8, 0% loss, rtt 4.142/6.923/19.183 ms |
| RSG-2 | `ping ip 10.255.0.1 source 10.255.0.6` | 8 of 8, 0% loss, rtt 1.965/4.639/7.100 ms |

The replies show `ttl=63`. The video does not show a label stack on the ping (no MPLS traceroute), so the pings prove reachability and the FTN entries show that labels are programmed.

## Troubleshooting from this build

- Rejected `end` at the start of a session: the recording types `end` first on each tab after CSG-1 and OcNOS prints `% Invalid input detected at '^' marker.` Ignore it, then use `enable` and `configure terminal`.
- Do not merge the two commits. Commit the `segment-routing` block first and on its own, then do the IS-IS and interface changes.
- `segment-routing mpls` is refused unless `mpls traffic-eng level-2` and `mpls traffic-eng router-id` are already set under `router isis 1`.
- Put `prefix-sid index` under `interface lo`. The map-based approach (connected-prefix-sid-map) accepts no prefixes on this build.
- A missing `label-switching` is invisible in the control plane: IS-IS stays up and IP forwards, but labelled packets are dropped on that link. If a ping fails while IP works, check every link in the table first.
- Never reuse an index. Two routers with the same index would claim one label.
- Give the network time before testing. The manual measured 4 of 12 non-adjacent pings failing about two minutes after the last commit and all passing a few minutes later with no change. A failure right after the last commit is likely convergence, so test again before debugging.
- `show isis segment-routing prefix-sid` does not exist on this image. The sub-commands are bypass-tunnel, capability, label, mapping-table, state and tunnel, and `label` needs `detail`.
- After a long idle period the CSG-1 session in the recording showed `Vty connection is timed out.` Log in again and re-run the command.
- Save with `write memory` on every router. Without it the configuration does not survive a reload.
