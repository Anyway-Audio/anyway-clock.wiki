# Hardware

The software has two profiles.

| Profile | Hardware | Where its time comes from | State |
|---|---|---|---|
| `plain-pi` | A Raspberry Pi 5, CM4 or CM5. Their network port has a PTP clock | The board's own crystal | Tested without hardware. See below |
| `timehat` | A Raspberry Pi 5 with a [TimeHAT](https://github.com/Time-Appliances-Project/TimeHAT): an Intel i226 port, a GPS receiver and a better oscillator (TCXO) | GPS | **Not yet run on a TimeHAT** |

A Raspberry Pi 4 Model B will not do: its port has no PTP clock.

**Check a board:**

```
ethtool -T eth0
```

It must list `hardware-transmit`, `hardware-receive` and a PTP Hardware Clock.

## Which one?

- **`plain-pi`** gives a network one steady clock when nothing better is there. It is not tied to the true time, and says so. A grandmaster or a Dante device ranks ahead of it.
- **`timehat`** gives true time from GPS, and holds on for a while when GPS is lost.

## Also needed

- A wired gigabit port on the audio switch.
- For GPS: an antenna with a clear view of the sky. Prefer a roof, away from places where a stranger could stand with a transmitter. Mind lightning protection.
- A patched network driver for the TimeHAT, matched to your kernel. The TimeHAT project publishes it. [Provisioning](https://github.com/Anyway-Audio/anyway-clock/blob/main/docs/provisioning.md) builds it for you.
