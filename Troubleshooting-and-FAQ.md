# Troubleshooting and FAQ

## Troubleshooting

| Symptom | What to look at |
|---|---|
| `status` does not judge the quality | Run it with `sudo` |
| "Announces" and "Honest" differ | Is the `anyway-clock` service running? `systemctl status anyway-clock` |
| Followers do not see it | Same domain? UDP 319 and 320 open? Same VLAN? |
| It does not lead | Another clock ranks better. `status` names it. That may be right |
| `pin primary` does nothing yet | It waits for a lock |
| Accuracy stays unknown | You have not given `gnss.receiver_accuracy_ns`. That is honest |
| GPS lost, and the class goes to 187 at once | No `oscillator.holdover_drift_ppb` given. Also honest |
| No pulse from GPS | The antenna's view, the driver for this kernel, `gnss.pps_pin`. See [docs/proving.md](https://github.com/Anyway-Audio/anyway-clock/blob/main/docs/proving.md), step 1 |
| Garbage from the receiver | `gnss.baud` |
| It broke after a kernel update | The TimeHAT's driver must match the kernel. Run `provision.sh` again |
| An alarm: position, satellites or ntp | GPS looks wrong. Look at the antenna, and at the NTP servers |

What PTP's own messages mean: [PTP clocks, simply](https://github.com/Anyway-Audio/anyway-stream/wiki/PTP-basics-and-domains#alarms-and-what-to-do).

## FAQ

**Do I need GPS?**
No. Audio needs one shared time, not the true time. GPS matters when several sites, or video, must agree.

**Does a plain Pi give the right time of day over PTP?**
No. It serves its card's own idea of time, and marks it so. Audio does not mind.

**Is it finished?**
No. It is an alpha with no release, and the GPS path has not run on hardware.

**Does it replace linuxptp and chrony?**
Not today. They keep the time. Anyway Clock sets them up and watches them.

**Can it lead Dante devices?**
By PTP's rules it should, in AES67 mode, as its priority1 is lower. We have not tried it.

**Did its clock identity change with Anyway Stream 0.1.0-beta.9?**
No. linuxptp gives it, from the network card. A list that names this clock stays right. Computers that run the `anyway` command [did change](https://github.com/Anyway-Audio/anyway-stream/wiki/PTP-basics-and-domains#new-clock-identities-from-010-beta9).

**Will it work without anything else from Anyway?**
Yes.

**What does it cost?**
Nothing. It is free software under AGPL-3.0-or-later.

## Help wanted

If you own a TimeHAT, or another PTP follower, a report helps: [issues](https://github.com/Anyway-Audio/anyway-clock/issues). Remove addresses, positions and clock identities first. Outside code contributions are on hold until the contributor agreement is final. Report security problems privately: [SECURITY.md](https://github.com/Anyway-Audio/anyway-clock/blob/main/SECURITY.md).
