# Serve NTP

Computers, cameras and recorders often want NTP, not PTP. The clock can serve that too, through chrony. It is off by default.

In `clock.toml`:

```toml
[ntp]
serve = true
allow = ["192.0.2.0/24"]
```

Then run `sudo ./provision/provision.sh`. It opens UDP 123 to the networks in `allow` and to nobody else. Host names, and "everyone", are refused.

Point clients at the address of the port they can reach.

## What clients see

| The clock | Stratum |
|---|---|
| Locked to GPS | 1 |
| Not locked, or a `plain-pi` | One more than its best NTP server |
| No source at all | "Not synchronised" |

It never claims stratum 1 without GPS.

`sudo anyway-clock status` has an `NTP` line with the stratum and the number of clients. There is no NTS (secure NTP).
