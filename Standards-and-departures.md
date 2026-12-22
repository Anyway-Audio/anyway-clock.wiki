# Standards and departures

linuxptp speaks PTP here, and chrony speaks NTP. Anyway Clock chooses their settings and the quality they announce. **Nobody has certified it, and nothing has been measured on a TimeHAT yet.**

| Standard | In short |
|---|---|
| IEEE 1588-2019 | linuxptp implements it. Anyway Clock sets the quality fields from what it can show |
| AES67-2023 | The `media` and `aes67` timings fit its PTP values |
| SMPTE ST 2059-2:2021 | The `media` and `st2059-2` timings fit its PTP values, with the gap below |
| NTP (RFC 5905) | chrony implements it |

## Departures and gaps

| Point | Anyway Clock |
|---|---|
| ST 2059-2 synchronization metadata (6.12) | Off by default, because every linuxptp follower answers each one with an error message. `[st2059] sm_tlv = true` turns it on |
| Holdover, class 7 (AES67 A.2.2) | Claimed only with a stated drift, and only inside the standard's limit |
| After holdover | Class 187. `gnss.degraded_class = "aes67"` gives 150, 158 or 166, by our reading of AES67 Table A.2 |
| priority1 | 128 with a good oscillator, 250 with a plain crystal |
| Free-running accuracy | Not measured |
| Secure NTP (NTS) | Not built |

For the audio side: [Anyway Stream](https://github.com/Anyway-Audio/anyway-stream/wiki/Standards-and-departures).
