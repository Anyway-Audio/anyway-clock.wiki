# Commands

| Command | What it does |
|---|---|
| `anyway-clock status` | One summary of the clock. Exit code 0 good, 1 warning, 2 fault |
| `anyway-clock config` | Prints the settings for ptp4l, ts2phc and chrony, made from one small file |
| `anyway-clock config --out DIR` | Writes them to a folder |
| `anyway-clock pin primary` | Lead, ahead of every clock left automatic |
| `anyway-clock pin backup` | Lead when the primary is gone |
| `anyway-clock pin auto` | Go back to the normal rank |
| `anyway-clock serve --apply-quality` | Keep running: announce the honest quality, keep the rank. The service does this |
| `anyway-clock serve --metrics ADDRESS:9101` | Also serve [metrics](Monitoring) |
| `anyway-clock survey --seconds 3600` | Measure the antenna's position. Needs gpsd |

Run `status`, `pin` and `serve` with `sudo`: they talk to ptp4l and read its log.

`pin` does not jump. A higher rank is taken only once the clock is locked.

## The settings file

`/etc/anyway-clock/clock.toml`. The smallest one:

```toml
profile = "plain-pi"
interface = "eth0"
domain = 100
```

| Setting | Meaning |
|---|---|
| `profile` | `plain-pi` or `timehat` |
| `interface` | The port that serves PTP |
| `domain` | The PTP domain |
| `timing` | `media` (suits AES67 and ST 2059-2), `aes67` or `st2059-2` |
| `[oscillator]` | What you know of the crystal. Leave out what you do not know |
| `[gnss]` | The GPS receiver |
| `[chrony]` | The NTP servers it asks |
| `[ntp]` | See [Serve NTP](Serve-NTP) |

Each setting is explained in the examples: [plain-pi](https://github.com/Anyway-Audio/anyway-clock/blob/main/examples/plain-pi.toml), [timehat](https://github.com/Anyway-Audio/anyway-clock/blob/main/examples/timehat.toml). After a change, run `provision.sh` again.
