# What the clock tells the network

PTP picks its leader from what each clock says of itself. A clock that boasts can take a network over and give it the wrong time. So Anyway Clock has one rule:

**Tell the truth about the quality. Change the rank only with priority1.**

New to these words? [PTP clocks, simply](https://github.com/Anyway-Audio/anyway-stream/wiki/PTP-basics-and-domains).

## The states

| State | It means | clockClass | clockAccuracy |
|---|---|---|---|
| Locked | GPS is good | 6 | What the parts can show, or unknown |
| Holdover | GPS is lost; the crystal is still good enough | 7 | The same, plus the drift |
| Degraded | GPS has been lost for too long | 187 | The same |
| Doubted | The GPS signal looks wrong | 187, or 248 if never locked | Unknown |
| Free running | Never had GPS. A `plain-pi` is always here | 248 | Unknown |

These are applied while `anyway-clock serve --apply-quality` runs. The service does that.

## Unknown is a good answer

The clock claims a figure only if you gave it one from a data sheet or a measurement:

| Leave this out of the settings | And the clock |
|---|---|
| `gnss.receiver_accuracy_ns` | Says "accuracy unknown", even when locked |
| `oscillator.holdover_drift_ppb` | Never claims holdover. It goes from 6 to 187 |
| `oscillator.adev` | Says "variance not computed" |

Do not guess these to look better.

## When is GPS doubted?

- The time from GPS and from NTP servers differ by more than 100 ms.
- The position moved away from the surveyed one.
- Many satellites vanished at once.

On the TimeHAT only the first check can run today. A doubted clock steps back, so a healthy one can lead.

## The rank

| Clock | priority1 |
|---|---|
| Pinned primary | 1 |
| Pinned backup | 2 |
| A TimeHAT | 128 |
| A plain Pi | 250 |

The reasons: [docs/design.md](https://github.com/Anyway-Audio/anyway-clock/blob/main/docs/design.md).
