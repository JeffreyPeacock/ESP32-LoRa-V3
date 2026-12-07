# Ticket Quick View

The [LoRa Wide-Area Mesh board](https://github.com/users/JeffreyPeacock/projects/10) holds the
authoritative detail. This is the at-a-glance ordering the board does not give cleanly, plus a Note
column that is analysis rather than board data.

**Snapshot:** 2026-09-27 20:51 MST · 10 open · 8 Backlog · 2 In Progress

## New Issues

|  Pri   | #  |    Status   | Milestone | Title | Note |
|:------:|:--:|:-----------:|:---------:|-------|------|
| **p3** | 19 |   Backlog   |    Solo   | Epic: FTG1's direct messages reach the owner's phone from anywhere | New 2026-12-06 21:15 MST. Child of #16. Runs the existing listener on pi4 so a DM to FTG1 arrives as email and SMS anywhere. Two host-side prerequisites, mail and a dead-man check, are tracked by pi4's administrator outside this repo. |
| **p3** | 20 |   Backlog   |    Solo   | Deploy the message listener on pi4 under the ftg account | New 2026-12-06 21:15 MST. A user unit of `ftg` beside meshview, port by by-path, `dm_only = true`, dry run first. Removes the dead unit on mahtoh. |
| **p3** | 21 |   Backlog   |    Solo   | Prove a direct message to FTG1 reaches the phone, and correct the listener docs | New 2026-12-06 21:15 MST. Blocked by #20 and the host-side mail prerequisite. A broadcast is the control that must not reach the phone. |
| **p4** | 22 |   Backlog   |    Solo   | Listener: ping a dead-man check so a stopped listener is noticed | New 2026-12-06 21:15 MST. A quiet mesh and a dead listener look the same today. Needs the host-side check and its ping URL. |
| **p4** | 23 |   Backlog   |    Solo   | Reply to FTG1's messages from the phone while away, through a VPN to the LAN | New 2026-12-07 11:51 MST. Child of #19, optional. The app reaches FTG1 over port 4403, which has no password, so a VPN is the only acceptable path. A phone that stays connected uses one of the radio's few TCP slots. The VPN server needs a ticket in the host or network lane. |

|  Pri   | #  |    Status   | Milestone | Title | Note |
|:------:|:--:|:-----------:|:---------:|-------|------|
| **p2** | 8  | In Progress |    Solo   | Evaluate Reticulum / RNode on the same board | Paused, not abandoned. Both boards were RNode and are now Meshtastic; `etc/rnode/RESTORE.md` has everything needed to go back. |
| **p2** | 15 | In Progress |    Solo   | Epic: Reticulum — everything provable with one node | Paused with #8. A Pi is a better Reticulum host than a Meshtastic one — `rnsd` wants to run continuously. |
| **p3** | 9  |   Backlog   |   Multi   | Prepare the handoff packet for the SJC operator | #7 established that a remote link needs the far node on its own WiFi/Ethernet, not a phone proxy. Say so in the handoff. |
| **p3** | 10 |   Backlog   |   Multi   | Decide the production backbone and broker | #7 narrowed this: a broker on a private LAN address cannot serve another site. Needs a public host or a VPN. |
| **p3** | 16 |   Backlog   |     —     | Epic: Meshtastic — bring-up, survey, MQTT bridging and what is left | Where the current work belongs. The listener, the two-radio messaging path and the Pi move all sit under this and are not yet itemised as children. |
| **p3** | 17 |   Backlog   |    Solo   | Install Sideband desktop and connect it to FTG1 | Blocked while FTG1 runs Meshtastic; Sideband needs RNode. Reopen with #8. |
| **p5** | 11 |   Backlog   |    Solo   | Calibrate VBAT_DIVIDER against a meter | Blocked by #13 — cannot calibrate a divider that will not connect. Also needs a pack and a meter. |
| **p5** | 12 |   Backlog   |   Multi   | Bring SNA online | Deferred until FTG1-to-SJC works. The same handoff packet applies. |
| **p5** | 13 |   Backlog   |    Solo   | Flash the diagnostic and settle the ADC_CTRL polarity | Testable with no battery: the charger rail gives ~845 mV on the correct polarity and ~0 on the wrong one. Settles a documented-as-fact error. |
| **p5** | 14 |   Backlog   |    Solo   | LoRaWAN gateway to Meshtastic bridge for long-life field sensors | Independent of the multi-site link. LoRaWAN sensors sleep (years on a cell); Meshtastic nodes listen (a day). That asymmetry is the whole argument. |

## Tally

| Priority | p1 | p2 | p3 | p4 | p5 | — | Total |
|:--------:|:--:|:--:|:--:|:--:|:--:|:-:|:-----:|
|   Open   | 0  | 2  | 4  | 0  | 4  | 0 |   10  |

&nbsp;

**Legend** — what each priority means:

| Pri | Meaning |  | Pri | Meaning |
|:---:|---------|---|:---:|---------|
| **p1** | Blocks everything downstream, or the radio is unusable until it is done |  | **p4** | Minor, cosmetic, or a convenience |
| **p2** | Needed for the current milestone; no acceptable workaround |  | **p5** | Speculative, deferred, or waiting on something far off |
| **p3** | Real work, schedulable; a workaround or deferral exists |  |  |  |

&nbsp;

**Milestone** — `Solo` is completable *and verifiable* with only the FTG1 board. `Multi` needs an
operator at SJC or SNA. The test is verifiability, not subject matter.

## Refresh

```bash
gh project item-list 10 --owner JeffreyPeacock --format json \
  --jq '.items[]
        | select(.status != "Completed")
        | [(.priority // "zz"), (.content.number|tostring), .status,
           (if (.milestone.title // "") == "Solo bring-up" then "Solo"
            elif (.milestone.title // "") == "Multi-site link" then "Multi"
            else "—" end),
           .content.title]
        | @tsv' \
  | LC_ALL=C sort -t$'\t' -k1,1 -k2,2n
```

Use `/priority-review` — it preserves the Note column across rebuilds, which this raw query cannot.
Note `.content.title`, not `.title`: the item-level title is a stale snapshot from when the item was
created.
